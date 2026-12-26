# MultiServices — Dossier de présentation & de valorisation

> Plateforme mobile de **mise en relation entre clients et prestataires de services à domicile** (Tunisie).
> Application **Flutter** + backend **Strapi 5 / PostgreSQL**.
> Document rédigé le **2026-11-25**.

---

## 1. En bref (pitch)

**MultiServices** met en relation, en quelques gestes, un particulier qui a un besoin
(une fuite à réparer, un ménage à faire, un jardin à entretenir…) avec un **professionnel
de proximité vérifié**, puis suit toute la mission jusqu'au paiement et à l'évaluation.

Le projet est un **MVP complet et fonctionnel de bout en bout** : catalogue de services,
recherche géographique, demande d'intervention, devis, messagerie temps réel, paiement,
facture, avis, et **programme de fidélité**.

| | |
|---|---|
| **Type** | Application mobile (client + prestataire) + back-office d'administration |
| **Marché visé** | Tunisie — services à domicile |
| **Stack** | Flutter / Dart · Strapi 5 · PostgreSQL (+ PostGIS) · Socket.IO · Firebase Cloud Messaging |
| **État** | MVP fonctionnel — parcours complet opérationnel |

---

## 2. Le problème & la solution

**Le problème.** Trouver un professionnel fiable pour un service à domicile est aujourd'hui
difficile : bouche-à-oreille, prestataires non vérifiés, pas de suivi, pas de traçabilité
du travail ni du paiement.

**La solution MultiServices.**

| Enjeu | Réponse apportée |
|---|---|
| Confiance | Prestataires **vérifiés** par un back-office (validation des documents d'identité) |
| Proximité | **Recherche géographique** (rayon en km) autour de la position du client |
| Suivi | **Cycle de vie complet** de la demande, visible en temps réel |
| Communication | **Messagerie instantanée** client ↔ prestataire (Socket.IO) |
| Paiement | Paiement **mode test** avec **commission** de la plateforme par famille de service |
| Qualité | **Avis et notes** des prestataires |
| Fidélisation | **Programme de points** (Bronze / Argent / Or) avec récompenses |

---

## 3. Fonctionnalités clés

1. **Authentification** JWT — inscription / connexion, avec deux profils : *client* et *prestataire*.
2. **Catalogue** de 5 familles de services et de leurs prestations tarifées.
3. **Recherche géographique** des prestataires validés à proximité (rayon paramétrable, filtres par service/famille).
4. **Demande d'intervention** : description, adresse géolocalisée, urgence, photos.
5. **Cycle de vie de la demande** (machine à états) : `en_attente → acceptee → en_cours → terminee → cloturee` (+ `litige`, `rejetee`).
6. **Devis** proposés par le prestataire, acceptables par le client.
7. **Messagerie temps réel** avec historique paginé et pièces jointes.
8. **Paiement** (mode test) + **commission** plateforme + **facture PDF**.
9. **Avis / notation** 1–5 avec recalcul automatique de la note moyenne du prestataire.
10. **Programme de fidélité** : points cumulés, paliers, catalogue de récompenses échangeables.
11. **Notifications push** (Firebase Cloud Messaging).
12. **Back-office** Strapi : validation des prestataires, suivi des litiges.

---

## 4. Architecture technique

```
┌────────────────────────────┐         ┌──────────────────────────────────────────┐
│   App mobile Flutter       │  REST   │   Backend Strapi 5 (port 1337)           │
│   - Dio (HTTP + JWT)       ├────────►│   - Content API  : /api/...              │
│   - Socket.IO client       │  WS     │   - Admin API    : /admin/...            │
│   - FCM                    ├────────►│   - Socket.IO (rooms par demande/user)   │
└────────────────────────────┘         │   - Lifecycles, services métier          │
                                       └───────────────┬──────────────────────────┘
                                                       │
                        ┌──────────────────────────────┼───────────────────────────┐
                        ▼                              ▼                           ▼
                 PostgreSQL (+ PostGIS)         Firebase Cloud Messaging     S3 / MinIO
                 données applicatives           notifications push           médias (optionnel)
```

- **Backend** : `multiservices-back/` — Strapi 5.52.1 (Node.js / TypeScript), Content-Types + lifecycles + services métier.
- **Front** : `multiservices-front/` — Flutter (Dart), architecture **Clean** (BLoC + GetIt + GoRouter).
- **Base de données** : PostgreSQL (port 5433 en local, base `multiservices`).
- **Médias** : stockage local par défaut, ou S3/MinIO si `S3_BUCKET` est défini.

**Organisation du front (Flutter)**

```
lib/
├── blocs/          # Gestion d'état (auth, home, paiement, avis, prestataire, fidélité)
├── core/           # network (Dio/Socket), location, notifications, routes, storage, theme
├── models/         # DemandeModel, PrestataireModel, FideliteModel, ...
├── pages/          # Écrans par domaine (demandes, chat, paiement, avis, fidélité…)
├── repositories/   # Accès aux données (un repository par domaine)
└── injection/      # Injection de dépendances (GetIt)
```

---

## 5. Le parcours complet de l'application

Le jeu de démonstration (voir §6) permet de dérouler **le parcours entier** tel qu'il est
vécu côté mobile.

### 5.1 Scénario « client » (Nour)

| # | Étape | Ce que fait l'application | Données de démonstration |
|---|---|---|---|
| 1 | **Inscription / Connexion** | JWT, sélection du rôle | `nour@gmail.com` / `nour1234` |
| 2 | **Accueil / Catalogue** | Liste des familles et services | 5 familles, 10 services |
| 3 | **Recherche** | Prestataires validés dans un rayon autour du client | karim & leila (Sfax, rayon 20–25 km) |
| 4 | **Demande** | Description + adresse GPS + urgence | 11 demandes préchargées (tous statuts) |
| 5 | **Devis** | Le prestataire propose un montant | devis de karim (140 DT, en attente) |
| 6 | **Messagerie** | Échange temps réel client ↔ prestataire | 4 messages sur la demande #2 |
| 7 | **Paiement** | Paiement test + commission + facture PDF | 3 paiements confirmés + 3 factures |
| 8 | **Avis** | Note 1–5 + commentaire → note moyenne recalculée | 3 avis (5, 4, 5) |
| 9 | **Fidélité** | Points, palier, échange de récompense | Nour : 250 pts / 550 cumulés → **Argent** |

### 5.2 Scénario « prestataire » (Karim / Leila)

Connexion → **missions reçues** → *accepter / démarrer / terminer* une mission → échange de
messages avec le client → suivi en temps réel sur la carte.

### 5.3 Scénario « administrateur » (back-office)

Connexion `/admin` → **Validation des prestataires** (mehdi est *en attente* dans les
données de démo) → **Litiges** (la demande #7 est en litige).

---

## 6. Le jeu de démonstration

Un script dédié **réinitialise** les collections métier puis charge un scénario cohérent :

```bash
cd multiservices-back
npm run seed:demo      # build + chargement des données de démonstration
```

> Le script **ne touche pas** aux comptes du panneau `/admin`. Il est rejouable :
> chaque exécution repart d'une base propre.

### 6.1 Comptes de connexion (application mobile)

| Rôle | Email | Mot de passe | Particularité |
|---|---|---|---|
| Client | `nour@gmail.com` | `nour1234` | Palier **Argent**, 250 pts disponibles |
| Client | `sarra@gmail.com` | `sarra1234` | Palier **Bronze**, 50 pts |
| Prestataire | `karim@gmail.com` | `karim1234` | **Validé** — Plomberie, Sfax |
| Prestataire | `leila@gmail.com` | `leila1234` | **Validé** — Ménage / Jardinage, Sfax |
| Prestataire | `mehdi@gmail.com` | `mehdi1234` | **En attente de validation** — Électricité |

### 6.2 Catalogue chargé

| Famille | Commission | Services (tarif indicatif) |
|---|---|---|
| 🧹 Ménage | 15 % | Ménage à domicile (25 DT), Repassage (15 DT) |
| 🔧 Plomberie | 15 % | Dépannage fuite (60 DT), Installation sanitaire (150 DT) |
| ⚡ Électricité | 12 % | Installation électrique (80 DT), Dépannage électrique (50 DT) |
| 🌿 Jardinage | 10 % | Entretien jardin (30 DT), Taille de haies (40 DT) |
| 🎨 Peinture | 15 % | Peinture intérieure (120 DT), Enduit et lissage (90 DT) |

### 6.3 Données métier chargées

| Collection | Volume | Détail |
|---|---|---|
| Utilisateurs | 5 | 2 clients, 3 prestataires |
| Prestataires | 3 | 2 validés, 1 en attente |
| Demandes | 11 | **Tous les statuts** : clôturée, en cours, acceptée, terminée, en attente, litige, rejetée |
| Paiements | 3 | Statut `confirme`, mode `test` |
| Factures | 3 | Montant, commission, net |
| Avis | 3 | Notes 5, 4, 5 |
| Devis | 1 | En attente d'acceptation |
| Messages | 4 | Fil de discussion client ↔ prestataire |
| Comptes fidélité | 2 | Nour (Argent), Sarra (Bronze) |
| Mouvements de points | 7 | Missions, bonus de bienvenue, échange de récompense |

**Exemple de compte fidélité (Nour) :** 4 missions clôturées (4 × 50 pts) + bonus de
bienvenue (350 pts) − échange « Réduction 10 % » (300 pts) = **250 pts disponibles / 550 cumulés → palier Argent**.

---

## 7. Modèle de données (résumé)

| Content-Type | Collection | Rôle |
|---|---|---|
| `api::categorie.categorie` | `categories` | Familles de services (+ commission) |
| `api::service.service` | `services` | Prestations tarifées |
| `api::prestataire.prestataire` | `prestataires` | Fiche prestataire (statut, zone, note, compétences) |
| `api::demande.demande` | `demandes` | Demande d'intervention (statut, adresse, urgence) |
| `api::devis.devis` | — | Proposition tarifaire du prestataire |
| `api::paiement.paiement` | `paiements` | Paiement (montant, commission, référence) |
| `api::facture.facture` | — | Facture (lignes, commission, net) |
| `api::avis.avis` | `avislist` | Avis et note |
| `api::message.message` | `messages` | Messages du fil de discussion |
| `api::fidelite.fidelite` | `fidelites` | Compte de points (solde, cumul, palier) |
| `api::transaction-fidelite.transaction-fidelite` | `transactions_fidelite` | Mouvements de points |
| `plugin::users-permissions.user` | `up_users` | Utilisateurs (+ `userType`, `telephone`, `tokenFCM`) |

> Les relations sont stockées dans des tables de liaison Strapi 5 (`demandes_prestataire_lnk`,
> `messages_demande_lnk`, `fidelites_user_lnk`, …).

---

## 8. Règles métier

### 8.1 Machine à états des demandes

```
en_attente ──► acceptee ──► en_cours ──► terminee ──► cloturee
     │             │           │            │
     ▼             ▼           ▼            ▼
  rejetee       litige      litige       litige
```

Transitions autorisées : `en_attente` → `acceptee` / `rejetee` ; `acceptee` → `en_cours` /
`litige` / `rejetee` ; `en_cours` → `terminee` / `litige` ; `terminee` → `cloturee` /
`litige` ; `litige` → `cloturee` / `rejetee`. Les états `cloturee` et `rejetee` sont finaux.

### 8.2 Paiement

Paiement initié par le client propriétaire, si la demande est `terminee` ou `cloturee`.
**Commission** issue de la famille du service (à défaut 15 %). Mode **test** : une
référence `TEST-*`, puis confirmation via `POST /api/paiements/:id/confirmer`, qui
**clôture la demande** et **génère la facture PDF**.

### 8.3 Avis

Un avis n'est possible que si l'auteur est bien le client de la demande, que la demande est
`cloturee`, et qu'aucun avis n'existe déjà. Après création, la **note moyenne** du
prestataire est **recalculée automatiquement**.

### 8.4 Fidélité

| Palier | Seuil (points cumulés) |
|---|---|
| Bronze | 0 |
| Argent | 500 |
| Or | 1500 |

- **+50 points** par mission clôturée (crédit idempotent : une mission ne rapporte qu'une fois).
- Récompenses échangeables : **Réduction 10 %** (300 pts), **Réduction 20 %** (600 pts), **Mission offerte** (1500 pts).
- Endpoints : `GET /api/fidelite-mon-compte`, `GET /api/fidelite-historique`, `GET /api/fidelite-recompenses`, `POST /api/fidelite-echanger`.

---

## 9. Sécurité & rôles

Rôles personnalisés créés au démarrage (le rôle natif `authenticated` n'est **pas** utilisé) :

| Rôle | Périmètre |
|---|---|
| **Public** | Lecture du catalogue + recherche géographique |
| **Client** | Demande, devis, paiement, avis, fidélité, messagerie |
| **Prestataire** | Missions reçues, mise à jour du statut, compétences, messagerie |
| **Administrateur** | CRUD complet + back-office (validation, litiges) |

- **JWT** avec *refresh token* ; token stocké côté mobile dans `flutter_secure_storage`.
- **Socket.IO authentifié** par JWT ; rooms `user_<id>` et `demande_<id>`.
- Un client ne peut avis/payer que **sa propre** demande ; contrôles dans les contrôleurs.

---

## 10. Qualité, analyse et corrections apportées

### 10.1 Analyse statique et tests

| Vérification | Résultat |
|---|---|
| `flutter analyze` (front) | ✅ **0 problème** |
| `flutter test` (front) | ✅ **9 / 9 tests** |
| `tsc --noEmit` (back) | ✅ **0 erreur** |
| `strapi build` (back) | ✅ build TS + admin valide |
| `npm test` (back, Jest) | ⚠️ suites bloquées — *limitation préexistante* (voir ci-dessous) |

**Limitation connue — tests backend.** Les suites Jest échouent au démarrage avec
`Must use import to load ES Module: .../fontkit/dist/node/index.js`. La dépendance
`fontkit` (tirée par `pdfkit`, utilisé pour les factures PDF) est **ESM-only**, alors que
la configuration Jest actuelle charge en CommonJS. Correctif envisagé : exclure/transformer
ce module (`transformIgnorePatterns` + babel-jest) ou migrer vers une version de Node
supportant `require()` de modules ESM. Ce point **ne bloque pas** l'application en
fonctionnement normal.

### 10.2 Bugs détectés et corrigés lors de cette analyse

| # | Problème | Impact | Correction |
|---|---|---|---|
| 1 | Le lifecycle `avis` recalculait la note avec du **SQL brut obsolète** (`FROM avis`, `a.demande_id`, `d.prestataire_id`) | ❌ Erreur à chaque avis → **note moyenne jamais mise à jour** | Réécrit avec l'**API documents** (compatible modèle Strapi 5 à tables de liaison) |
| 2 | Le lifecycle `prestataire` écrivait dans une colonne **`geom` inexistante** | ❌ Erreur à chaque création/mise à jour de prestataire | Lifecycle **supprimé** (code mort : la recherche utilise la colonne JSON `zone_intervention`) |
| 3 | `compileStrapi()` ne compile que le TypeScript, **sans copier les schémas JSON** | ❌ impossible de charger Strapi depuis un script | Seed aligné sur le mode production (`strapi build` + `distDir: './dist'`) |
| 4 | Les disponibilités utilisaient `HH:mm` | ❌ `ValidationError: Invalid time format` | Normalisation en `HH:mm:ss.SSS` |
| 5 | La création de données en `draftAndPublish` multipliait les enregistrements (brouillon + publié) | ℹ️ comportement normal de Strapi 5, à connaître pour les requêtes SQL | Documenté (filtre `published_at IS NOT NULL` pour ne lire que le publié) |

Après corrections, **le seed s'exécute sans aucune erreur** et l'application est
rechargeable de bout en bout.

---

## 11. Mise en route (reproduire la démonstration)

**Prérequis** : Node ≥ 20, PostgreSQL (avec PostGIS) accessible selon `.env`
(local : port `5433`, base `multiservices`), Flutter/Dart.

**Backend**

```bash
cd multiservices-back
npm install
npm run develop        # démarre Strapi en développement (http://localhost:1337)
npm run seed:demo      # (re)charge le jeu de démonstration complet
```

**Front mobile**

```bash
cd multiservices-front
flutter pub get
flutter run            # lancer sur émulateur / appareil
```

Puis se connecter avec l'un des comptes de démonstration (§6.1).

---

## 12. Valeur ajoutée du projet

### 12.1 Valeur métier

- **Réponse à un besoin réel et local** : les services à domicile en Tunisie manquent d'une
  plateforme de confiance et de proximité.
- **Confiance par la vérification** : les prestataires sont validés manuellement avant
  d'apparaître dans les résultats de recherche.
- **Cycle complet, pas une simple annuaire** : de la demande jusqu'à l'avis, en passant par
  le devis, la messagerie, le paiement et la facture.
- **Monétisation intégrée** : commission par famille de service (10–15 %).
- **Rétention** : programme de fidélité (paliers + récompenses) qui incite à revenir.

### 12.2 Valeur technique

- **Architecture propre et découplée** : front Flutter en *Clean Architecture* (BLoC / GetIt /
  GoRouter) et backend Strapi modulaire (content-types + lifecycles + services métier).
- **Temps réel** : messagerie et suivi de mission via Socket.IO authentifié par JWT.
- **Géolocalisation** : recherche par distance (rayon en km) sur la zone d'intervention.
- **Traçabilité** : machine à états stricte, historique de messagerie, mouvements de points
  historisés, factures PDF.
- **Fonctionnalités avancées intégrées** : notifications push, fidélité, back-office
  d'administration sur-mesure (validation, litiges).

### 12.3 Ce qui distingue le projet

| Un annuaire classique | MultiServices |
|---|---|
| Liste de contacts | **Parcours complet** de la mission |
| Pas de confiance | **Prestataires vérifiés** + avis |
| Pas de suivi | **Statuts + temps réel** |
| Pas de revenus | **Commission** par service |
| Ponctuel | **Fidélisation** par points |

---

## 13. État d'avancement & feuille de route

**Réalisé**
- ✅ Backend Strapi complet (modèle, rôles/permissions, lifecycles, temps réel, FCM, upload).
- ✅ Back-office administrateur (validation des prestataires + gestion des litiges).
- ✅ Application Flutter (auth, catalogue, recherche, demandes, chat, paiement, avis, fidélité).
- ✅ Jeu de démonstration complet rejouable (`npm run seed:demo`).
- ✅ Analyse statique verte (front & back).

**À finaliser / pistes d'évolution**
1. **Tests backend** : rétablir l'exécution Jest (correctif ESM `fontkit`).
2. **Paiement réel** : brancher un prestataire de paiement (aujourd'hui : mode test).
3. **Configuration d'environnement front** : externaliser l'URL de l'API (actuellement codée en dur).
4. **Industrialisation** : pipeline CI/CD et supervision.

---

## 14. Documents associés

| Document | Contenu |
|---|---|
| `DOCUMENTATION_PASSATION.md` | Documentation technique détaillée (modèle, API, config, tests) |
| `multiservices-back/scripts/seed-demo.js` | Script du jeu de démonstration |
| `multiservices-front/README_DevA_Sprint0-2.md` | Historique des sprints |
