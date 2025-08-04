# Plateforme E-Commerce Complète

## Description
Plateforme e-commerce complète avec paiement et gestion des commandes, développée par un groupe d'étudiants.

## Fonctionnalités

### Front-Office Client
- ✅ Catalogue de produits avec filtrage et recherche
- ✅ Fiche produit détaillée
- ✅ Gestion du panier
- ✅ Passage de commande avec choix de paiement
- ✅ Compte client avec historique
- ✅ Notifications par email
- ✅ Téléchargement de factures PDF

### Back-Office Administrateur
- ✅ Gestion des produits et catégories
- ✅ Gestion des commandes et statuts
- ✅ Gestion des utilisateurs
- ✅ Statistiques et tableaux de bord
- ✅ Envoi automatique d'emails

### Gestion des Paiements
- ✅ Paiement avant livraison (Stripe)
- ✅ Paiement après livraison
- ✅ Suivi des statuts de paiement

## Technologies utilisées

### Frontend
- React.js 18
- TypeScript
- Tailwind CSS
- React Router
- Axios
- React Query

### Backend
- Laravel 10
- PHP 8.1+
- PostgreSQL
- Laravel Sanctum (API Authentication)
- Stripe (paiements)
- DomPDF (génération PDF)
- Spatie Permissions (gestion des rôles)
- Laravel Activity Log (logs d'activité)

## Installation

### Prérequis
- PHP 8.1+
- Composer
- PostgreSQL
- Node.js (pour le frontend)
- npm ou yarn

### Étapes d'installation

1. **Cloner le repository**
```bash
git clone <repository-url>
cd plateforme-ecommerce
```

2. **Installer les dépendances**
```bash
composer install
cd frontend && npm install
```

3. **Configuration de l'environnement**
```bash
cp backend/.env.example backend/.env
# Éditer backend/.env avec vos paramètres
```

4. **Configuration de la base de données**
```bash
# Créer une base de données PostgreSQL
createdb ecommerce_db

# Configurer les variables d'environnement dans .env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=ecommerce_db
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

5. **Initialiser l'application**
```bash
cd backend
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
```

6. **Lancer l'application**
```bash
# Terminal 1 - Backend Laravel
cd backend && php artisan serve

# Terminal 2 - Frontend React
cd frontend && npm start
```

L'application sera accessible sur :
- Frontend : http://localhost:3000
- Backend API : http://localhost:8000

## Structure du projet

```
plateforme-ecommerce/
├── backend/           # Application Laravel
│   ├── app/
│   ├── database/
│   ├── routes/
│   └── storage/
├── frontend/          # Application React
├── docs/             # Documentation
└── uploads/          # Images uploadées
```

## Variables d'environnement

Créer un fichier `.env` dans le dossier `backend/` :

```env
APP_NAME="E-Commerce Platform"
APP_ENV=local
APP_KEY=base64:your_app_key_here
APP_DEBUG=true
APP_URL=http://localhost:8000

LOG_CHANNEL=stack
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=ecommerce_db
DB_USERNAME=your_username
DB_PASSWORD=your_password

BROADCAST_DRIVER=log
CACHE_DRIVER=file
FILESYSTEM_DISK=local
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120

MEMCACHED_HOST=127.0.0.1

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=your_email@gmail.com
MAIL_FROM_NAME="${APP_NAME}"

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
AWS_USE_PATH_STYLE_ENDPOINT=false

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME=https
PUSHER_APP_CLUSTER=mt1

VITE_APP_NAME="${APP_NAME}"
VITE_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
VITE_PUSHER_HOST="${PUSHER_HOST}"
VITE_PUSHER_PORT="${PUSHER_PORT}"
VITE_PUSHER_SCHEME="${PUSHER_SCHEME}"
VITE_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"

# Stripe Configuration
STRIPE_KEY=pk_test_your_stripe_publishable_key
STRIPE_SECRET=sk_test_your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# Frontend URL for CORS
FRONTEND_URL=http://localhost:3000
```

## Utilisation

### Compte administrateur par défaut
- Email : admin@ecommerce.com
- Mot de passe : password

### Compte client de test
- Email : client@test.com
- Mot de passe : password

## API Endpoints

### Authentification
- `POST /api/auth/register` - Inscription
- `POST /api/auth/login` - Connexion
- `POST /api/auth/logout` - Déconnexion
- `GET /api/auth/user` - Profil utilisateur

### Produits
- `GET /api/products` - Liste des produits
- `GET /api/products/{id}` - Détail produit
- `POST /api/products` - Créer produit (admin)
- `PUT /api/products/{id}` - Modifier produit (admin)
- `DELETE /api/products/{id}` - Supprimer produit (admin)

### Catégories
- `GET /api/categories` - Liste des catégories
- `POST /api/categories` - Créer catégorie (admin)
- `PUT /api/categories/{id}` - Modifier catégorie (admin)
- `DELETE /api/categories/{id}` - Supprimer catégorie (admin)

### Commandes
- `GET /api/orders` - Liste des commandes
- `POST /api/orders` - Créer commande
- `GET /api/orders/{id}` - Détail commande
- `PUT /api/orders/{id}/status` - Modifier statut (admin)
- `GET /api/orders/{id}/invoice` - Télécharger facture

### Paiements
- `POST /api/payments/create-payment-intent` - Créer intention de paiement
- `POST /api/payments/confirm` - Confirmer paiement
- `POST /api/payments/cash-on-delivery` - Marquer paiement en espèces

### Dashboard (Admin)
- `GET /api/admin/dashboard` - Statistiques du tableau de bord
- `GET /api/admin/users` - Liste des utilisateurs
- `GET /api/admin/orders` - Toutes les commandes

## Commandes Artisan utiles

```bash
# Créer un utilisateur admin
php artisan make:admin admin@ecommerce.com

# Générer des données de test
php artisan db:seed --class=TestDataSeeder

# Vider le cache
php artisan cache:clear
php artisan config:clear
php artisan route:clear

# Optimiser l'application
php artisan optimize
```

## Tests

```bash
# Lancer tous les tests
php artisan test

# Lancer les tests avec couverture
php artisan test --coverage
```

## Contribution

1. Fork le projet
2. Créer une branche feature (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## Licence

MIT License - voir le fichier LICENSE pour plus de détails. 