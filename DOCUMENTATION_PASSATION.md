# MultiServices — Documentation de passation

> Document de reprise du projet **MultiServices** : mise en relation entre clients et prestataires de services à domicile (Tunisie).
> Application mobile **Flutter** + backend **Strapi 5 / PostgreSQL**.
>
> Date de rédaction : 2026-11-25.

---

## 1. Vue d'ensemble

**MultiServices** est un MVP composé de deux applications :

| Composant | Technologie | Dossier |
|---|---|---|
| Backend / API | Strapi 5 (Node.js / TypeScript) | `multiservices-back/` |
| Application mobile | Flutter (Dart) + BLoC | `multiservices-front/` |

**Fonctionnalités couvertes :**

1. Authentification JWT (inscription/connexion) avec deux types d'utilisateurs : **client** et **prestataire**.
2. Catalogue de **catégories** et **services**, recherche géographique des prestataires à proximité.
3. **Demandes d'intervention** avec cycle de vie complet (machine à états), photos, urgence, adresse géolocalisée.
4. **Messagerie** client/prestataire en temps réel (Socket.IO) avec pièces jointes.
5. **Paiement** (mode test) avec commission plateforme.
6. **Avis / notation** des prestataires, recalcul automatique de la note moyenne.
7. **Notifications push** (Firebase Cloud Messaging).
8. **Back-office d'administration** Strapi : validation des prestataires, gestion des litiges.

### Architecture globale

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
                 PostgreSQL (+PostGIS)          Firebase Cloud Messaging     S3 / MinIO
                 données applicatives           notifications push           médias (optionnel)
```

- Les médias (photos de demande, documents de vérification, pièces jointes) vont **en local par défaut**, ou sur **S3/MinIO** si `S3_BUCKET` est défini.
- La recherche géographique utilise **PostGIS** (`ST_DWithin` / `ST_Distance`).

---

## 2. Prérequis et versions

| Élément | Version |
|---|---|
| Node.js | `>=20.x <=26.x` |
| npm | `>=6` |
| Strapi | `5.52.1` |
| PostgreSQL | recommandé avec extension **PostGIS** |
| Dart SDK | `^3.12.1` |
| Flutter | canal compatible Dart 3.12 |

---

## 3. Backend — `multiservices-back/`

### 3.1 Modèle de données (content-types)

Presque toutes les collections ont `draftAndPublish: true` (sauf `paiement` et `user`).

#### `api::categorie.categorie` (collection `categories`, pluriel `categories`)
| Champ | Type | Détails |
|---|---|---|
| `nom` | string | nom de la catégorie |
| `icone` | string | emoji / identifiant d'icône |
| `services` | relation | oneToMany → `api::service.service` (`mappedBy: categorie`) |

#### `api::service.service` (collection `services`)
| Champ | Type | Détails |
|---|---|---|
| `nom` | string | |
| `tarifIndicatif` | decimal | |
| `categorie` | relation | manyToOne → `api::categorie.categorie` |
| `prestataires` | relation | manyToMany → `api::prestataire.prestataire` (`mappedBy: competences`) |
| `demandes` | relation | oneToMany → `api::demande.demande` (`mappedBy: service`) |

#### `api::prestataire.prestataire` (collection `prestataires`)
| Champ | Type | Détails |
|---|---|---|
| `statutVerification` | enumeration | `en_attente`, `valide`, `rejete` |
| `zoneIntervention` | json | `{ latitude, longitude, rayon }` (rayon en km) |
| `noteMoyenne` | decimal | recalculée automatiquement après chaque avis |
| `competences` | relation | manyToMany → `api::service.service` |
| `user` | relation | oneToOne → `plugin::users-permissions.user` (`mappedBy: prestataire`) |
| `disponibilites` | component | `prestataire.disponibilite` (répétable) |
| `documentsVerification` | media | multiple (images, fichiers, vidéos, audios) |
| `demandesRecues` | relation | oneToMany → `api::demande.demande` (`mappedBy: prestataire`) |

> ℹ️ La recherche géographique ne s'appuie **pas** sur une colonne PostGIS : le contrôleur `recherche` calcule la distance (`ST_Distance` / `ST_DWithin`) directement depuis la colonne JSON `zone_intervention` (`latitude`, `longitude`, `rayon`, `ville`).

#### `api::demande.demande` (collection `demandes`)
| Champ | Type | Détails |
|---|---|---|
| `description` | text | |
| `statut` | enumeration | `en_attente`, `acceptee`, `en_cours`, `terminee`, `litige`, `cloturee`, `rejetee` |
| `dateCreation` | datetime | auto-renseignée |
| `client` | relation | manyToOne → `plugin::users-permissions.user` (`mappedBy: demandes`) |
| `prestataire` | relation | manyToOne → `api::prestataire.prestataire` |
| `service` | relation | manyToOne → `api::service.service` |
| `adresse` | json | `{ texte, latitude, longitude }` |
| `photos` | media | multiple |
| `urgence` | enumeration | `normal`, `urgent` |
| `messages` | relation | oneToMany → `api::message.message` |
| `paiement` | relation | oneToOne → `api::paiement.paiement` |
| `avis` | relation | oneToOne → `api::avis.avis` |

#### `api::message.message` (collection `messages`)
| Champ | Type | Détails |
|---|---|---|
| `contenu` | text | |
| `dateEnvoi` | datetime | auto-renseignée |
| `lu` | boolean | |
| `demande` | relation | manyToOne → `api::demande.demande` |
| `expediteur` | relation | manyToOne → `plugin::users-permissions.user` |
| `pieceJointe` | media | simple, images uniquement |

#### `api::avis.avis` (collection `avislist`)
| Champ | Type | Détails |
|---|---|---|
| `note` | integer | min 0, max 5 |
| `commentaire` | text | |
| `dateCreation` | datetime | auto-renseignée |
| `demande` | relation | oneToOne → `api::demande.demande` |

#### `api::paiement.paiement` (collection `paiements`, **sans draftAndPublish**)
| Champ | Type | Détails |
|---|---|---|
| `montant` | decimal | |
| `commission` | decimal | 15 % du montant (calculé par le contrôleur) |
| `methode` | enumeration | `carte`, `especes`, `portefeuille_electronique`, `test` |
| `statut` | enumeration | `en_attente` (défaut), `confirme`, `echoue`, `rembourse` |
| `reference` | string | **unique** — format `TEST-<id>-<timestamp>` |
| `dateTransaction` | datetime | |
| `demande` | relation | oneToOne → `api::demande.demande` |

#### `plugin::users-permissions.user` (extension — `src/extensions/users-permissions/`)
Champs personnalisés ajoutés au modèle User : `userType` (`client` \| `prestataire`), `telephone`, `tokenFCM`, relations `prestataire`, `demandes`, `messagesEnvoyes`.

#### Composant `prestataire.disponibilite`
`jour` (`lundi`…`dimanche`), `heureDebut` (time), `heureFin` (time).

### 3.2 Règles métier (lifecycles et contrôleurs)

**Machine à états des demandes** (validée dans le lifecycle `beforeUpdate` de `demande`) :

```
en_attente ──► acceptee ──► en_cours ──► terminee ──► cloturee
     │             │           │            │
     ▼             ▼           ▼            ▼
  rejetee       litige      litige       litige
                   │
                   ▼
                cloturee / rejetee
```
Transitions autorisées explicitement :
- `en_attente` → `acceptee`, `rejetee`
- `acceptee` → `en_cours`, `litige`, `rejetee`
- `en_cours` → `terminee`, `litige`
- `terminee` → `cloturee`, `litige`
- `litige` → `cloturee`, `rejetee`
- `cloturee`, `rejetee` → aucune transition

**Avis** (`controllers/avis.ts`) : un avis n'est possible que si l'utilisateur est bien le client de la demande, que la demande est `cloturee`, et qu'aucun avis n'existe déjà. Après création, la `noteMoyenne` du prestataire est recalculée automatiquement (`lifecycles` de `avis`, via l'API documents).

**Paiement** (`controllers/paiement.ts`) : paiement initié uniquement par le client propriétaire de la demande, si `statut` ∈ {`terminee`, `cloturee`} et sans paiement confirmé existant. Le montant est repris du devis accepté (sinon du tarif du service) ; la **commission** provient de la famille du service (à défaut **15 %**). Mode **test** (référence `TEST-*`, statut `en_attente` puis `confirme` via `POST /api/paiements/:id/confirmer`).

**Géolocalisation** (`controllers/prestataire.ts`, action `recherche`) : recherche publique des prestataires **validés** (`statutVerification = valide`) dans un rayon (défaut 20 km) calculé depuis `zone_intervention`, avec filtres optionnels par service, par famille (`categories`) et par mot-clé (`q`).

**Effets de bord temps réel** :
- `demande` après mise à jour → événement Socket.IO `demandeMiseAJour` (room `demande_<id>` + rooms personnelles) + push FCM au client.
- `demande` après création → push FCM au prestataire.
- `message` après création → événement Socket.IO `nouveauMessage` + push FCM au destinataire.

### 3.3 Rôles et permissions (Content API)

Créés/mis à jour automatiquement au démarrage (`bootstrap()` de `src/index.ts`) :

| Rôle | Usage |
|---|---|
| `Public` | utilisateur non authentifié |
| `Client` | recherche, demande, paiement, avis |
| `Prestataire` | missions reçues, mise à jour du statut, compétences/documents |
| `Administrateur` | gestion complète (CRUD) de toutes les collections |

Extraits de permissions (format `subject.action`) :
- **Public** : lecture de `categorie`, `service`, `prestataire` (+ `recherche`).
- **Client** : `demande.create/find/findOne/mesDemandes/saveFcmToken`, `message.*`, `paiement.create/confirmer`, `avis.create/avisPrestataire`, `prestataire.recherche/me`, `user.me/update`, `upload.*`.
- **Prestataire** : `demande.update/missionsRecues`, `message.*`, `prestataire.update/me`, `user.me/update`, `upload.*`.
- **Administrateur** : toutes les actions CRUD sur `categorie`, `service`, `demande`, `message`, `prestataire`, `avis`, `paiement` + `user.*` et `upload.*`.

> Le rôle Strapi natif `authenticated` n'est **pas** utilisé : l'affectation du rôle se fait à l'inscription (override de `auth.register`).

### 3.4 API REST

Toutes les routes **Content API** sont préfixées par `/api`. Toutes les routes **Admin** par `/admin`.

#### Routes personnalisées backend
| Méthode | Chemin | Auth | Action |
|---|---|---|---|
| GET | `/api/prestataires-recherche` | publique | `prestataire.recherche` |
| GET | `/api/prestataire-me` | JWT | `prestataire.me` |
| GET | `/api/demandes-mes-demandes` | JWT | `demande.mesDemandes` |
| GET | `/api/demandes-missions-recues` | JWT | `demande.missionsRecues` |
| POST | `/api/users-fcm-token` | JWT | `demande.saveFcmToken` |
| GET | `/api/messages-historique` | JWT | `message.historique` |
| GET | `/api/avis-prestataire/:prestataireDocumentId` | JWT | `avis.avisPrestataire` |
| POST | `/api/paiements` | JWT | `paiement.create` |
| POST | `/api/paiements/:id/confirmer` | JWT | `paiement.confirmer` |

Les routes CRUD standard (`find`, `findOne`, `create`, `update`, `delete`) sont générées par `createCoreRouter` pour `avis`, `categorie`, `demande`, `message`, `prestataire`, `service`.

#### Endpoints réellement appelés par l'application mobile
| Méthode | Endpoint | Usage |
|---|---|---|
| POST | `/api/auth/local` | connexion |
| POST | `/api/auth/local/register` | inscription (`userType`, `telephone`) |
| POST | `/api/token/refresh` | rafraîchissement du JWT |
| GET | `/api/users/me?populate=*` | profil connecté |
| PUT | `/api/users/:id` | mise à jour du profil |
| POST | `/api/users-fcm-token` | enregistrement du token FCM |
| GET | `/api/categories` | liste des catégories |
| GET | `/api/services` | liste des services |
| GET | `/api/prestataires-recherche?service=&lat=&lng=&rayon=` | recherche géographique |
| PUT | `/api/prestataires/:documentId` | mise à jour fiche prestataire |
| POST | `/api/upload` | upload (documents, photos, pièces jointes) |
| POST | `/api/demandes` | création d'une demande (multipart) |
| PUT | `/api/demandes/:documentId` | changement de statut |
| GET | `/api/demandes-mes-demandes?statut=` | demandes du client |
| GET | `/api/demandes-missions-recues?statut=` | missions du prestataire |
| POST | `/api/messages` | envoi d'un message |
| GET | `/api/messages-historique?demande=` | historique paginé |
| POST | `/api/paiements` | initiation d'un paiement |
| POST | `/api/paiements/:id/confirmer` | confirmation du paiement |
| POST | `/api/avis` | dépôt d'un avis |
| GET | `/api/avis-prestataire/:prestataireDocumentId` | avis d'un prestataire |

### 3.5 Back-office d'administration (`src/admin/`)

Deux vues personnalisées sont ajoutées au menu admin (via `app.tsx`), chacune protégée par permission (`plugin::content-manager.explorer.read` sur le sujet concerné) :

| Vue | Fichier | Objectif |
|---|---|---|
| **Validation des prestataires** | `src/admin/pages/prestataires-a-valider.tsx` | liste les prestataires `statutVerification = en_attente`, boutons **Valider** / **Rejeter** |
| **Litiges** | `src/admin/pages/litiges.tsx` | liste les demandes `statut = litige`, bouton **Clôturer** |

- Les vues s'appuient sur l'**API Admin du Content Manager** : `GET/POST /admin/content-manager/collection-types/<uid>`.
- L'action « valider/rejeter/clôturer » utilise `POST .../:documentId/actions/publish` avec le nouveau statut dans le corps : cela met à jour le brouillon **et** publie, afin que le changement soit immédiatement visible par l'app mobile (qui ne lit que les versions publiées).
- ⚠️ Les routes de `src/api/*/routes/` sont **forcées en `content-api`** par Strapi : il est donc impossible d'y déclarer des routes admin ; c'est pourquoi l'implémentation passe par l'API Admin du Content Manager.

### 3.6 Configuration (`config/`)

| Fichier | Points clés |
|---|---|
| `server.ts` | `host` = `HOST` (défaut `0.0.0.0`), `port` = `PORT` (défaut `1337`), `app.keys` = `APP_KEYS` |
| `admin.ts` | secrets admin : `ADMIN_JWT_SECRET`, `API_TOKEN_SALT`, `TRANSFER_TOKEN_SALT`, `ENCRYPTION_KEY` |
| `api.ts` | REST : `defaultLimit 25`, `maxLimit 100`, `withCount true`, `strictParams true` |
| `middlewares.ts` | middlewares Strapi standards uniquement (aucun middleware personnalisé) |
| `database.ts` | multi-client : `sqlite` (défaut), `postgres`, `mysql`. Postgres via `DATABASE_URL` **ou** `DATABASE_HOST/PORT/NAME/USERNAME/PASSWORD` |
| `plugins.ts` | `users-permissions` (JWT `refresh`, access token 7 jours, cookie httpOnly) ; `upload` : S3/MinIO si `S3_BUCKET` défini, sinon stockage local + **liste blanche/noire de types MIME** |

### 3.7 Services backend notables

| Fichier | Rôle |
|---|---|
| `src/services/firebase-notification-service.ts` | Envoi de push FCM v1 (JWT signé + OAuth2 Google). Gère les `\n` littéraux de `FIREBASE_PRIVATE_KEY`. |
| `src/services/realtime/socket-server.ts` | Serveur Socket.IO branché sur le serveur HTTP Strapi. **Auth JWT obligatoire**. Rooms `user_<id>` (auto) et `demande_<id>` (via `rejoindreDemande`/`quitterDemande`). |
| `scripts/seed.ts` | Peuplement idempotent (catégories, services, utilisateur `nouri`, prestataire, rôle admin « Gestionnaire »). |
| `scripts/seed-demo.js` | **Jeu de démonstration complet** (`npm run seed:demo`) : réinitialise les collections métier puis charge un scénario couvrant tout le parcours (utilisateurs, prestataires, demandes tous statuts, devis, messagerie, paiements, factures, avis, fidélité). Ne touche pas aux comptes `/admin`. |

> ℹ️ Le seed de démonstration est exposé par le script npm **`npm run seed:demo`** (qui enchaîne `npm run build` puis l'exécution du script). Le chargement se fait depuis le build (`distDir: './dist'`) : `compileStrapi()` ne compile que le TypeScript et **ne copie pas** les schémas JSON.

---

## 4. Front-end — `multiservices-front/`

### 4.1 Structure de `lib/`

```
lib/
├── main.dart                      # Point d'entrée (initialise Firebase, DI, router)
├── firebase_options.dart          # Config Firebase générée
├── blocs/                         # Gestion d'état BLoC (auth, home, paiement, avis, prestataire)
├── core/
│   ├── constants/api_constants.dart   # URLs de base + endpoints (hardcodés)
│   ├── location/location_service.dart # Géolocalisation (geolocator)
│   ├── network/api_client.dart        # Dio + intercepteurs (auth, fallback URL, refresh token)
│   ├── network/socket_service.dart    # Client Socket.IO
│   ├── notifications/push_notification_service.dart # FCM
│   ├── routes/app_router.dart         # GoRouter
│   ├── storage/token_storage.dart     # JWT (flutter_secure_storage)
│   └── theme/                         # Couleurs + ThemeData (Material 3)
├── injection/injection_container.dart # GetIt
├── models/                        # 8 modèles (voir §4.4)
├── pages/                         # Écrans (voir §4.2)
├── repositories/                  # 8 repositories (voir §4.3)
└── services/                      # (test uniquement)
```

### 4.2 Écrans principaux

| Écran | Fichier | Description |
|---|---|---|
| Connexion | `pages/login_page.dart` | email/username + mot de passe ; redirection selon le rôle |
| Inscription | `pages/register_page.dart` | username, email, mot de passe, téléphone, choix du rôle (client/prestataire) |
| Accueil | `pages/home_page.dart` | catégories + prestataires à proximité ; actions selon le rôle |
| Fiche prestataire | `pages/prestataire_detail_page.dart` | détail, statut de vérification, note, avis |
| Profil | `pages/profile_edit_page.dart` | édition du profil, rayon/compétences (prestataire), déconnexion |
| Upload documents | `pages/document_upload_page.dart` | envoi des pièces d'identité (prestataire) |
| Création demande | `pages/demandes/creation_demande_page.dart` | description, service, adresse (GPS), urgence, photos |
| Mes demandes | `pages/demandes/mes_demandes_page.dart` | demandes du client, actions selon statut |
| Missions reçues | `pages/demandes/missions_recues_page.dart` | missions du prestataire, actions (accepter/rejeter/démarrer/terminer) |
| Suivi mission | `pages/demandes/suivi_mission_page.dart` | timeline du statut, temps réel (Socket.IO) |
| Chat | `pages/chat/chat_page.dart` | messagerie temps réel + polling de secours, images |
| Paiement | `pages/paiement/paiement_page.dart` | initiation + confirmation (mode test) + reçu |
| Notation | `pages/avis/notation_page.dart` | notation 1–5 + commentaire |

### 4.3 Réseau et sécurité

- **Client HTTP** : `Dio`.
- **URL de base** : déterminée dynamiquement selon la plateforme (`api_constants.dart`) — `http://localhost:1337` (web), `http://127.0.0.1:1337` (USB), `http://10.0.2.2:1337` (émulateur Android), plus une URL Wi-Fi.
- **Intercepteurs** :
  1. Ajout automatique de l'en-tête `Authorization: Bearer <token>`.
  2. **Bascule d'URL** en cas d'échec de connexion (USB ↔ émulateur ↔ Wi-Fi).
  3. **Refresh du token** sur `401` via `POST /api/token/refresh`, puis rejoue la requête ; efface le token si le refresh échoue.
- **Token** : stocké dans `flutter_secure_storage` (Keychain iOS / Keystore Android).
- **WebSocket** : `socket_io_client`, JWT via `setAuth`, écoute `nouveauMessage` et `demandeMiseAJour`.

> ⚠️ Les URLs sont **codées en dur** dans `api_constants.dart` (pas de fichier d'environnement) : à adapter à l'environnement de déploiement.

### 4.4 Modèles

`DemandeModel`, `PrestataireModel`, `CategoryModel`, `ServiceModel`, `MessageModel`, `PaiementModel`, `AvisModel`, `AdresseModel`. Les modèles sont mappés depuis les réponses JSON de l'API (voir §3.4 pour les champs).

### 4.5 Dépendances majeures

`dio` · `flutter_bloc` · `equatable` · `go_router` · `get_it` · `flutter_secure_storage` · `socket_io_client` · `firebase_core` · `firebase_messaging` · `flutter_local_notifications` · `geolocator` · `image_picker` · `intl`.
Dev : `bloc_test`, `mocktail`, `flutter_lints`.

---

## 5. Installation et exécution

### 5.1 Backend

```bash
cd multiservices-back
npm install
cp .env.example .env      # puis renseigner les valeurs
npm run develop           # démarre Strapi en dev (rechargement auto)
# ou
npm run build             # build admin + TS  (produit dist/)
npm run start             # démarre en production
npm test                  # tests (voir §6) — exécute d'abord "strapi build" (pretest)
```

### 5.2 Front-end

```bash
cd multiservices-front
flutter pub get
flutter analyze
flutter test
flutter run               # lancer sur un appareil/émulateur
```

### 5.3 Base de données

- **PostgreSQL + PostGIS** est requis pour la recherche géographique (`ST_DWithin`).
- Configurer `DATABASE_CLIENT=postgres` et les paramètres de connexion dans `.env`.
- Un script de seed de démonstration est disponible (`npm run seed:demo`, voir §3.7).

---

## 6. Tests

### 6.1 Backend (Jest + Supertest, `multiservices-back/tests/`)

| Suite | Couverture |
|---|---|
| `avis-regle-metier.test.ts` | création d'avis valide ; refus de doublon, de demande non clôturée, d'auteur non-client |
| `demande-lifecycle.test.ts` | cycle de vie complet d'une demande + transition vers `litige` |
| `message-historique.test.ts` | création de message + historique paginé |
| `parcours-complet-e2e.test.ts` | parcours e2e : recherche → demande → paiement test → confirmation → avis |
| `websocket-charge.test.ts` | 50 connexions Socket.IO authentifiées simultanées + refus sans JWT |
| `setup.ts` | utilitaire : `setupStrapi()` / `teardownStrapi()` (démarre une vraie instance Strapi) |

> ⚠️ Ces tests démarrent une **vraie instance Strapi** et nécessitent donc une **PostgreSQL accessible** avec la configuration de `.env`.

### 6.2 Front-end (Flutter test, `multiservices-front/test/`)

| Fichier | Couverture |
|---|---|
| `blocs/auth_bloc_test.dart` | 4 tests : login OK/KO, register OK, logout |
| `demande_repository_test.dart` | 4 tests : `mettreAJourStatut`, `createDemande`, `getMesDemandes`, `getMissionsRecues` |
| `widget_test.dart` | test trivial (placeholder) |

---

## 7. Variables d'environnement (`.env` backend)

| Variable | Description |
|---|---|
| `HOST`, `PORT` | écoute HTTP (défaut `0.0.0.0:1337`) |
| `APP_KEYS`, `API_TOKEN_SALT`, `ADMIN_JWT_SECRET`, `TRANSFER_TOKEN_SALT`, `JWT_SECRET`, `ENCRYPTION_KEY` | secrets Strapi (à générer en production) |
| `DATABASE_CLIENT` | `postgres` \| `sqlite` \| `mysql` |
| `DATABASE_URL` | chaîne de connexion (alternative aux champs séparés) |
| `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`, `DATABASE_SSL` | connexion BD |
| `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` | compte de service FCM |
| `S3_BUCKET` | **si défini** → stockage S3/MinIO activé, sinon stockage local |
| `S3_ACCESS_KEY_ID`, `S3_ACCESS_SECRET`, `S3_REGION`, `S3_ENDPOINT`, `S3_PUBLIC_URL`, `S3_FORCE_PATH_STYLE` | options S3/MinIO |

---

## 8. Points d'attention et travaux restants

### État d'avancement
- ✅ Backend Strapi (modèle de données, rôles/permissions, lifecycles, temps réel, FCM, upload).
- ✅ Back-office admin (validation prestataires + litiges).
- ✅ Front Flutter (auth, catalogue, demandes, chat, paiement, avis, fidélité) ; `flutter analyze` = 0, `flutter test` = 9/9.
- ✅ Build backend (TS + admin) valide ; `tsc --noEmit` = 0 erreur.
- ✅ Jeu de démonstration complet rejouable (`npm run seed:demo`, voir §3.7).

### À finaliser
1. **Tests backend (Jest, 5 suites)** : **bloqués au démarrage**. Cause : la dépendance `fontkit` (tirée par `pdfkit`, utilisé pour les factures PDF) est **ESM-only**, incompatible avec le chargement CommonJS de Jest → `Must use import to load ES Module: .../fontkit/dist/node/index.js`. La base PostgreSQL est bien accessible (port `5433`).
   - → Action : exclure/transformer `fontkit` (`transformIgnorePatterns` + babel-jest), ou utiliser une version de Node supportant `require()` de modules ESM. Sans impact sur l'application en fonctionnement normal.
2. **Pipeline CI/CD** : **hors périmètre** (non demandé).
3. **URL de l'API Flutter** : actuellement codée en dur → prévoir une configuration par environnement.

### Limitations connues
- Les routes personnalisées s'appuient sur des vérifications manuelles dans les contrôleurs (`ctx.state.user`) plutôt que sur des *policies* Strapi.
- Le paiement est en **mode test** (aucun prestataire de paiement réel branché).
- Le rôle `authenticated` natif de Strapi n'est pas utilisé.
- Sur les collections `draftAndPublish`, chaque entrée existe en **deux lignes** (brouillon + publié, même `document_id`) : filtrer sur `published_at IS NOT NULL` pour toute requête SQL brute.

---

## 9. Références utiles

| Chemin | Contenu |
|---|---|
| `multiservices-back/src/index.ts` | rôles, permissions, override `auth.register`, init Socket.IO |
| `multiservices-back/src/api/*/content-types/*/schema.json` | définitions des collections |
| `multiservices-back/src/api/*/lifecycles.ts` | règles métier (statuts, notes, temps réel) |
| `multiservices-back/src/admin/` | vues personnalisées du back-office |
| `multiservices-back/config/` | configuration Strapi |
| `multiservices-back/tests/` | suites de tests backend |
| `multiservices-front/lib/core/constants/api_constants.dart` | URLs et endpoints |
| `multiservices-front/lib/core/network/api_client.dart` | client HTTP et intercepteurs |
| `multiservices-front/README_DevA_Sprint0-2.md` | historique Sprint 0 → 4 |
