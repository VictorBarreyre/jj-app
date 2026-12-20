# Migration MongoDB (Atlas) → PostgreSQL (Heroku)

Objectif : passer le backend de Mongoose/MongoDB à Prisma/PostgreSQL, **d'abord sur staging**, sans changer le format JSON renvoyé par l'API (le frontend ne doit pas bouger).

Schéma cible : [`prisma/schema.prisma`](prisma/schema.prisma)

> Ne pas confondre avec [`scripts/README-MIGRATION.md`](scripts/README-MIGRATION.md), qui documente le renommage des jaquettes.

---

## 1. Périmètre

| Collection Mongo | Table Postgres | Remarque |
|---|---|---|
| `users` | `users` | Hash bcrypt copié tel quel |
| `rental_contracts` | `contracts` + `clients` + `contract_pieces` + `contract_stock_items` + `contract_participants` + `payments` | Le gros du travail |
| `stockitems` | `stock_items` | `quantiteDisponible` n'est plus stocké |
| `stockmovements` | `stock_movements` | `contractId` devient une vraie FK |
| `stockalerts` | `stock_alerts` | |
| `lists` | `lists` + `list_participants` | `contractIds` (legacy) fusionné dans `participants` |
| `contract_numbering`, `list_numbering` | `counters` | Incrément atomique |
| Mesures (`/api/measurements`) | **hors périmètre** | Stockées **en mémoire** dans le contrôleur, jamais en base. Perdues à chaque redémarrage, c'est un bug/chantier distinct. |

## 2. Décisions de modélisation

- **Clients** : nouvelle table. Dédoublonnage à la migration sur `(telephone, nom, prenom)` normalisés. Pas d'unicité en base sur le téléphone (une famille partage parfois un numéro).
- **Tenue** : les objets imbriqués `veste/gilet/pantalon/ceinture` deviennent des lignes `contract_pieces` (`kind`). Même table pour les tenues de participants de groupe (une pièce appartient soit à un contrat, soit à un participant : CHECK SQL à ajouter à la main, voir §4).
- **Paiements** : 3 champs `paiementX` → table `payments` avec `kind` (`arrhes`, `solde`, `depot_garantie`), unique par contrat.
- **Montants** : `Decimal(10,2)`. Attention : Prisma renvoie des objets `Decimal`, pas des `number`. Les convertir (`.toNumber()`) dans la couche de mapping pour garder le même JSON.
- **Snapshots** : `contract_stock_items` garde `reference/taille/couleur/prix` copiés au moment de la location, en plus de la FK. L'historique reste stable si un article est renommé (cf. le script de renommage des jaquettes).
- **Champs supprimés** : `quantiteDisponible` (= `quantiteStock - quantiteReservee`, à calculer), `isGroup` (= `type === 'groupe'`), `List.contractIds`. Les **réexposer dans l'API** pour que le frontend n'ait rien à changer.
- **`legacyId`** : ancien `_id` Mongo sur chaque table migrée. Sert au script et aux vérifications. À supprimer une fois la prod stabilisée.
- **Réservation par date** : la disponibilité à une date est aujourd'hui calculée en JS (`stockController.ts`, ~l.34). Dans un premier temps on **garde la même logique** (portage à l'identique). L'optimisation (plages de dates, contrainte d'exclusion) est un chantier après la bascule.

## 3. Préparer staging

L'app staging Heroku n'a pas encore de Postgres. Remplacer `<app-staging>` par le nom réel (`heroku apps` pour le voir).

```bash
# 1. Base Postgres sur staging uniquement
heroku addons:create heroku-postgresql:essential-0 --app <app-staging>
heroku config --app <app-staging> | grep DATABASE_URL   # vérifier

# 2. Prisma dans le backend
cd backend
npm install prisma @prisma/client
npm install -D tsx            # pour lancer le script de migration en TS

# 3. En local : base Postgres jetable pour développer
#    (docker run -e POSTGRES_PASSWORD=dev -p 5432:5432 postgres:16)
#    puis dans backend/.env :
#    DATABASE_URL="postgresql://postgres:dev@localhost:5432/jj_dev"
npx prisma migrate dev --name init
```

Heroku : ajouter dans `package.json` un script `"postinstall": "prisma generate"` et lancer `prisma migrate deploy` au release (ligne `release: npx prisma migrate deploy` dans le `Procfile`).

**Garder `MONGODB_URI` configurée sur staging pendant toute la phase de migration** : le script de migration lit Mongo et écrit Postgres.

## 4. SQL à ajouter à la main dans la migration `init`

Prisma ne sait pas exprimer ces contraintes. Après `prisma migrate dev --create-only --name init`, ajouter à la fin du fichier SQL généré :

```sql
-- Une pièce appartient à un contrat OU à un participant, jamais aux deux ni à aucun
ALTER TABLE contract_pieces
  ADD CONSTRAINT contract_pieces_owner_check
  CHECK ((("contractId" IS NOT NULL)::int + ("participantId" IS NOT NULL)::int) = 1);

-- Stock : jamais de réservation > stock, jamais de valeur négative
ALTER TABLE stock_items
  ADD CONSTRAINT stock_items_qty_check
  CHECK ("quantiteStock" >= 0 AND "quantiteReservee" >= 0 AND "quantiteReservee" <= "quantiteStock");

-- Sous-catégorie obligatoire pour veste et gilet
ALTER TABLE stock_items
  ADD CONSTRAINT stock_items_subcategory_check
  CHECK (category NOT IN ('veste','gilet') OR "subCategory" IS NOT NULL);
```

⚠️ La contrainte `quantiteReservee <= quantiteStock` peut **révéler des incohérences déjà présentes** dans vos données Mongo. C'est voulu, mais le script de migration doit les lister (voir §5) plutôt que planter.

## 5. Script de migration des données

À écrire dans `backend/scripts/migrate-mongo-to-postgres.ts`, lancé avec `npx tsx`. Principes :

- **Rejouable** : au début, `TRUNCATE ... CASCADE` de toutes les tables, puis réimport complet. On le relance autant de fois que nécessaire sur staging.
- **Ordre** : `users` → `stock_items` → `clients` → `contracts` (+ pièces, participants, paiements, articles) → `stock_movements` → `stock_alerts` → `lists` (+ participants) → `counters`.
- **Table de correspondance** `Map<legacyId, newId>` en mémoire pour résoudre les références (`stockItemId`, `contractId`, `contractIds`).
- **Références cassées** : si un `stockItemId`/`contractId` Mongo ne correspond à rien, mettre `NULL` (les FK sont nullables à cet endroit) et **logger** la ligne dans un rapport.
- **Rapport final** : nombre de lignes par table, liste des références cassées, des lignes ignorées et des violations de contraintes.

### Pièges connus dans vos données

1. **`paiement*.date` est un `String`** (pas un `Date`). Formats probablement mélangés (`2025-03-14`, `14/03/2025`, ISO complet). Parser avec tolérance, mettre `NULL` + logger si illisible.
2. **`contractIds` (legacy) vs `participants`** dans les listes : fusionner. Pour chaque `contractId` présent dans `contractIds` mais absent de `participants`, créer un `list_participants` avec `role = NULL` et `order` à la suite.
3. **`stockItemId` du contrat est un `String`** et `contractId` du mouvement aussi : rien ne garantissait qu'ils pointent vers du réel. Attendre des orphelins.
4. **`quantiteReservee` stocké** en Mongo peut avoir dérivé (mis à jour à la main dans `stockController.ts`). Le comparer à la somme réelle des mouvements/réservations et **logger les écarts** avant de décider laquelle des deux valeurs garder.
5. **Contrats sans `tenue`** (`tenue` est optionnel, `articlesStock` aussi) et contrats de groupe : gérer les `undefined`.
6. **Dédoublonnage clients** : normaliser (trim, minuscules, numéro sans espaces/points) avant de comparer. Garder `isExistingClient` / `clientId` Mongo uniquement pour diagnostic.
7. **Index texte** `client.nom` / `client.telephone` : la recherche textuelle Mongo disparaît. Remplacer par `ILIKE` (ou `pg_trgm` si la recherche devient lente).

## 6. Réécriture du code

Fichiers à adapter (nombre d'appels Mongoose repérés) :

| Fichier | À faire |
|---|---|
| `config/database.ts` | Remplacer la connexion Mongoose par un singleton `PrismaClient`. La logique « l'app continue sans MongoDB » n'a plus de sens : sans base, l'API ne peut rien servir. |
| `models/*.ts` | Garder les **types** (utilisés par le front et les PDF), supprimer les schémas Mongoose. |
| `controllers/rentalContractsController.ts` (677 l.) | `find`, `findById`, `findByIdAndUpdate`, `findByIdAndDelete`, `countDocuments`, génération du numéro. Écrire une fonction `toApiContract(row)` qui reconstruit exactement l'ancien JSON (client imbriqué, `tenue`, `paiementX`, `journeesSupplementaires`, `groupDetails`). |
| `controllers/stockController.ts` (801 l.) | 3 `aggregate` à réécrire en `groupBy`/SQL, calcul de disponibilité à date, mouvements. **Utiliser `prisma.$transaction`** pour réserver/libérer : c'est le gain principal de la migration. |
| `controllers/listsController.ts` | `find`, `findById`, numérotation. |
| `controllers/authController.ts` | `User`. Penser à normaliser l'email en minuscules (Mongoose le faisait via `lowercase: true`) et à hasher le mot de passe à la création (le hook `pre('save')` disparaît). |
| `services/pdfService.ts`, `emailService.ts` | Vérifier qu'ils consomment bien le JSON mappé, pas des objets Prisma bruts (`Decimal`, `Date`). |
| `scripts/*.ts` | `seedDatabase`, `createVendeurs`, `migrate-*` : à réécrire ou archiver (les `migrate-*` sont des migrations Mongo ponctuelles déjà jouées). |

Équivalence du compteur de numéros :

```ts
const year = new Date().getFullYear();
const c = await prisma.counter.upsert({
  where: { prefix_year: { prefix: 'JJ', year } },
  update: { lastNumber: { increment: 1 } },
  create: { prefix: 'JJ', year, lastNumber: 1 },
});
const numero = `JJ-${year}-${String(c.lastNumber).padStart(5, '0')}`;
```

À initialiser par le script de migration avec la valeur actuelle de `contract_numbering` / `list_numbering` (sinon doublons de numéros).

## 7. Validation sur staging

Exécuter après chaque rejeu du script, comparer Mongo vs Postgres :

- [ ] Nombre de lignes : users, contrats, articles de stock, mouvements, alertes, listes
- [ ] `SUM(tarifLocation)` par mois (doit être identique au centime)
- [ ] `SUM(quantiteStock)` et `SUM(quantiteReservee)` par catégorie
- [ ] Les numéros de contrat existants sont tous présents et uniques
- [ ] `counters.lastNumber` ≥ plus grand numéro existant de l'année
- [ ] Tirer 10 contrats au hasard (dont 2 groupes) : comparer le JSON de `GET /api/contracts/:id` avant/après, champ par champ
- [ ] Parcours manuels sur staging : connexion, créer un contrat, modifier, générer le PDF, envoi d'email, recette du jour, mouvement de stock, créer une liste

## 8. Bascule en production

1. `mongodump` complet d'Atlas (sauvegarde). Garder Atlas intact 2 à 4 semaines.
2. Créer Heroku Postgres sur l'app de prod, appliquer `prisma migrate deploy`.
3. Fenêtre de maintenance en soirée : `heroku maintenance:on --app <app-prod>`.
4. Relancer le script de migration sur les données fraîches de prod.
5. Déployer la version Postgres du backend, vérifier avec la checklist du §7.
6. `heroku maintenance:off`.

**Retour arrière** : redéployer la version précédente (Mongo) et remettre l'app en ligne. On perd uniquement ce qui a été saisi après la bascule.

## 9. Ordre de travail proposé

1. [ ] Branche `migration-postgres` depuis `staging`
2. [ ] Prisma + Postgres local + `migrate dev --create-only` + SQL du §4
3. [ ] Script de migration, rejoué en local sur un `mongodump` de staging
4. [ ] Couche d'accès + `toApiContract` : **contrats d'abord**, puis stock, listes, auth
5. [ ] Déploiement sur staging, validation §7
6. [ ] Quelques jours d'utilisation réelle sur staging
7. [ ] Bascule prod

## 10. Questions ouvertes

- Nom de l'app Heroku staging et prod, et plan Postgres souhaité (Essential suffit a priori).
- `vendeur` reste un texte libre dans les contrats et mouvements. Le lier à `users` (FK) serait plus propre, mais nécessite de faire correspondre noms et comptes existants. À trancher après la bascule.
- Les mesures en mémoire : les persister (nouvelle table) ou les abandonner ?
