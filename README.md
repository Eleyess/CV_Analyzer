# CV Analyzer AI

Application MERN (MongoDB, Express, React, Node.js) qui compare un CV à une offre d'emploi
grâce à l'IA (OpenAI) et génère un score de compatibilité avec des recommandations personnalisées.

## 1. Architecture

```
cv-analyzer-ai/
├── backend/                  # API REST Node.js / Express (MVC)
│   ├── config/                # Connexion DB, Multer
│   ├── controllers/           # Logique métier (auth, analysis, dashboard)
│   ├── middlewares/           # JWT, validation, gestion des erreurs
│   ├── models/                # Schémas Mongoose (User, Analysis)
│   ├── routes/                # Définition des routes Express
│   ├── services/               # Extraction de texte (pdf/docx), appel OpenAI
│   ├── utils/                  # Génération JWT
│   ├── uploads/                 # (non utilisé en stockage persistant, mémoire uniquement)
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
└── frontend/                  # Application React (Vite)
    ├── src/
    │   ├── components/         # Sidebar, ScoreGauge, ScoreLineChart, etc.
    │   ├── pages/              # Login, Register, Dashboard, Analyze, History...
    │   ├── context/            # AuthContext (JWT, session)
    │   ├── services/           # Appels Axios vers l'API
    │   └── index.css
    ├── index.html
    ├── tailwind.config.js
    ├── vite.config.js
    └── package.json
```

## 2. Schéma MongoDB

**Users**
| Champ | Type | Détail |
|---|---|---|
| _id | ObjectId | généré automatiquement |
| fullname | String | requis |
| email | String | requis, unique |
| password | String | requis, haché (bcrypt) |
| createdAt | Date | auto |

**Analyses**
| Champ | Type | Détail |
|---|---|---|
| _id | ObjectId | généré automatiquement |
| userId | ObjectId (ref User) | requis |
| cvText | String | texte extrait du CV |
| jobDescription | String | offre collée |
| score | Number | 0-100 |
| matchingSkills | [String] | |
| missingSkills | [String] | |
| softSkills | [String] | |
| certifications | [String] | |
| diplomas | [String] | |
| languages | [String] | |
| strengths | [String] | |
| weaknesses | [String] | |
| recommendations | [String] | |
| fileName | String | |
| createdAt | Date | auto |

## 3. Routes API (Express)

### Auth — `/api/auth`
| Méthode | Route | Protection | Description |
|---|---|---|---|
| POST | `/register` | Public | Inscription |
| POST | `/login` | Public | Connexion (renvoie un JWT) |
| GET | `/me` | JWT | Profil de l'utilisateur connecté |

### Analyse — `/api/analysis`
| Méthode | Route | Protection | Description |
|---|---|---|---|
| POST | `/analyze` | JWT | Upload CV (`cvFile`) + `jobDescription`, lance l'analyse IA |
| GET | `/history?page=&limit=` | JWT | Historique paginé |
| GET | `/:id` | JWT | Détail d'une analyse |
| DELETE | `/:id` | JWT | Suppression d'une analyse |

### Dashboard — `/api/dashboard`
| Méthode | Route | Protection | Description |
|---|---|---|---|
| GET | `/stats` | JWT | Total analyses, score moyen, dernières analyses, historique des scores |

## 4. Installation locale

### Prérequis
- Node.js ≥ 18
- Un cluster MongoDB Atlas (gratuit suffisant)
- Une clé API OpenAI

### Backend

```bash
cd backend
cp .env.example .env
# Renseigner MONGO_URI, JWT_SECRET, OPENAI_API_KEY dans .env
npm install
npm run dev          # démarre sur http://localhost:5000
```

### Frontend

```bash
cd frontend
cp .env.example .env
# Vérifier VITE_API_URL=http://localhost:5000/api
npm install
npm run dev           # démarre sur http://localhost:5173
```

## 5. Déploiement — MongoDB Atlas

1. Créer un compte sur https://www.mongodb.com/cloud/atlas
2. Créer un cluster gratuit (M0).
3. Dans **Database Access**, créer un utilisateur avec mot de passe.
4. Dans **Network Access**, autoriser l'IP de votre serveur (ou `0.0.0.0/0` pour un déploiement cloud).
5. Récupérer la chaîne de connexion (`mongodb+srv://...`) et la placer dans `MONGO_URI` du fichier `.env` du backend.

## 6. Déploiement — Azure

### Backend (Azure App Service)

1. Créer un **App Service** (Linux, Node 18 LTS) via le portail Azure ou la CLI :
   ```bash
   az group create --name cv-analyzer-rg --location westeurope
   az appservice plan create --name cv-analyzer-plan --resource-group cv-analyzer-rg --sku B1 --is-linux
   az webapp create --resource-group cv-analyzer-rg --plan cv-analyzer-plan --name cv-analyzer-api --runtime "NODE:18-lts"
   ```
2. Configurer les variables d'environnement dans **Configuration > Application settings** :
   `MONGO_URI`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `OPENAI_API_KEY`, `OPENAI_MODEL`, `CLIENT_URL`, `NODE_ENV=production`.
3. Déployer via Git ou GitHub Actions :
   ```bash
   az webapp deployment source config --name cv-analyzer-api --resource-group cv-analyzer-rg \
     --repo-url <votre-repo-git> --branch main --manual-integration
   ```
4. Définir la commande de démarrage : `node server.js`.

### Frontend (Azure Static Web Apps)

1. Builder le frontend :
   ```bash
   cd frontend
   npm run build      # génère le dossier dist/
   ```
2. Créer une **Static Web App** Azure reliée à votre repo GitHub, avec :
   - Dossier de l'application : `frontend`
   - Dossier de build : `dist`
3. Ajouter la variable d'environnement `VITE_API_URL` (pointant vers l'URL de l'App Service backend) dans les paramètres de build de la Static Web App.
4. Mettre à jour `CLIENT_URL` côté backend avec l'URL Azure du frontend pour autoriser le CORS.

## 7. Sécurité mise en place

- Mots de passe hachés avec bcrypt (10 rounds).
- Authentification par JWT signé, expiration configurable.
- Helmet (en-têtes HTTP sécurisés) + CORS restreint au domaine du frontend.
- Rate limiting global (anti brute-force / anti spam).
- Validation stricte des entrées (express-validator).
- Upload de fichiers limité en taille (5 Mo) et en type (PDF/DOCX uniquement), traité en mémoire (jamais écrit sur disque).
- Aucune donnée sensible (mot de passe) renvoyée par l'API.
