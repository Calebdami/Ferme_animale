# 🐓 Ferme Avicole — Site Vitrine & Espace d'Administration

Application web complète pour une **ferme d'élevage avicole** comprenant :
1. Un **site vitrine public** moderne, mobile-first, bilingue thématique ("ferme & basse-cour" avec tons terre, jaune œuf et vert pâturage) avec support natif du **mode sombre**.
2. Un **espace d'administration sécurisé** (`/admin`) permettant de gérer en temps réel l'ensemble des contenus, le catalogue de volailles et poussins, les actualités, la galerie média, les témoignages, la FAQ, les messages de contact et les comptes administrateurs.

---

## 🛠️ Stack Technique

- **Backend** : [Laravel 12](https://laravel.com/) (PHP 8.2+)
- **Frontend** : [React 18](https://react.dev/) piloté par [Inertia.js v1.3+](https://inertiajs.com/) (architecture monolithique moderne sans API REST séparée)
- **Styling** : [Tailwind CSS 3.4](https://tailwindcss.com/) avec plugin `@tailwindcss/forms`
- **Bundler & Build Tool** : [Vite 6](https://vitejs.dev/) avec rechargement à chaud (Hot Module Replacement)
- **Éditeur de texte riche** : [TipTap](https://tiptap.dev/) (pour la rédaction des activités, actualités et pages)
- **Temps réel & WebSockets** : [Laravel Reverb](https://reverb.laravel.com/) & [Laravel Echo](https://laravel.com/docs/broadcasting)
- **Authentification & Sécurité** : Sessions Laravel, Double Facteur (2FA par code temporaire), et connexion optionnelle via [Google OAuth](https://laravel.com/docs/socialite)
- **Base de données** : MySQL (par défaut / recommandé avec Laragon, XAMPP) ou SQLite

---

## 📋 Prérequis

Avant de lancer le projet, assurez-vous d'avoir installé sur votre machine :

- **PHP >= 8.2** (avec les extensions : `pdo_mysql`, `pdo_sqlite`, `mbstring`, `openssl`, `fileinfo`, `curl`, `xml`)
- **Composer >= 2.x**
- **Node.js >= 18.x** et **npm**
- Un serveur MySQL local (ex. **Laragon**, **XAMPP**, **WampServer**) ou SQLite

---

## 🚀 Installation Pas à Pas (Première fois)

### 1. Se placer dans le répertoire du projet

Ouvrez un terminal (PowerShell sous Windows ou terminal Bash) :
```bash
cd Ferme_animale
```

### 2. Installer les dépendances PHP

```bash
composer install
```

### 3. Installer les dépendances JavaScript

```bash
npm install
```

### 4. Configurer le fichier d'environnement

Copiez le fichier `.env.example` en `.env` (si ce n'est pas déjà fait) :

**Sous Windows (PowerShell) :**
```powershell
Copy-Item .env.example .env
```

**Sous Linux / macOS / Git Bash :**
```bash
cp .env.example .env
```

Générez la clé de chiffrement de l'application :
```bash
php artisan key:generate
```

---

### 5. Configurer la Base de Données

Deux options s'offrent à vous :

#### Option A : MySQL (Configuration par défaut, recommandée avec Laragon / XAMPP)
Vérifiez dans votre fichier `.env` :
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ferme_avicole
DB_USERNAME=root
DB_PASSWORD=
```
> **Note** : Lancez votre serveur MySQL (Laragon ou XAMPP). Si la base de données `ferme_avicole` n'existe pas encore, Laravel vous proposera automatiquement de la créer lors de l'exécution des migrations.

#### Option B : SQLite (Alternative sans serveur de base de données)
Modifiez votre fichier `.env` :
```env
DB_CONNECTION=sqlite
# Commentez ou laissez vides les variables DB_HOST, DB_PORT, DB_USERNAME, DB_PASSWORD
```
Puis créez le fichier SQLite :
- **PowerShell** : `New-Item -ItemType File -Path database\database.sqlite -Force`
- **Linux / Mac** : `touch database/database.sqlite`

---

### 6. Exécuter les migrations et injecter les données initiales (Seeder)

Cette commande crée toutes les tables nécessaires, initialise les réglages du site, crée les pages de base, des exemples de races et le compte administrateur :

```bash
php artisan migrate --seed
```

> 💡 **Besoin de repartir de zéro ?** Utilisez `php artisan migrate:fresh --seed`.

---

### 7. Créer le lien symbolique pour les médias

Indispensable pour permettre l'affichage des images et vidéos uploadées dans l'espace d'administration (bannières, photos de volailles, galerie, actualités) :

```bash
php artisan storage:link
```

---

## 💻 Démarrer le Projet en Local

Pour travailler sur le projet, deux méthodes sont disponibles :

### Méthode 1 : Lancement avec deux terminaux (Recommandé)

Ouvrez **deux fenêtres de terminal** distinctes à la racine du projet :

#### Terminal 1 — Serveur Laravel (Backend)
```bash
php artisan serve
```
Le serveur démarre sur : **`http://127.0.0.1:8000`** ou **`http://localhost:8000`**

#### Terminal 2 — Serveur Vite (Frontend React & HMR)
```bash
npm run dev
```

---

### Méthode 2 : Lancement combiné (Script unique)

Si vous disposez de `concurrently`, vous pouvez lancer tous les services en une seule commande :

```bash
composer run dev
```

---

### Services Optionnels en Arrière-Plan

#### Temps réel avec WebSockets (Laravel Reverb)
Le projet supporte le rafraîchissement en temps réel du site lors des modifications en admin via Reverb.
- **Mode simple (par défaut en local)** : dans `.env`, gardez `BROADCAST_CONNECTION=log`. Les événements sont logués sans bloquer l'enregistrement.
- **Mode WebSockets actif** : passez `BROADCAST_CONNECTION=reverb` dans `.env` et lancez dans un 3ᵉ terminal :
  ```bash
  php artisan reverb:start
  ```

#### File d'attente (Queues)
Si vous passez des tâches en asynchrone (`QUEUE_CONNECTION=database`) :
```bash
php artisan queue:listen
```

---

## 🔐 Accès à l'Espace Administrateur

### URL de connexion
Rendez-vous sur : **`http://localhost:8000/admin/connexion`**

### Identifiants par défaut
Définis dans le fichier `.env` ou initialisés par le seeder :
- **E-mail** : `damilarekpanou@gmail.com` (ou `admin@ferme-avicole.test`)
- **Mot de passe** : `123456789` (ou `changeme123`)

---

### ⚠️ Double Authentification (2FA) en Local

Si la double authentification est activée sur le compte administrateur (`two_factor_enabled: true`), un code de confirmation à 6 chiffres est demandé à la connexion.

En local, l'envoi d'e-mails est configuré sur le driver journal (`MAIL_MAILER=log`). **Le code 2FA est écrit directement à la fin du fichier journal `storage/logs/laravel.log`.**

#### Récupérer facilement votre code 2FA :

Comme l'e-mail contient du code HTML (environ 60 lignes après le code), utilisez une de ces commandes pour afficher le code directement :

- **Sous Linux / macOS / Git Bash** :
  ```bash
  tail -n 120 storage/logs/laravel.log
  # ou directement la ligne du code :
  grep -A 2 "temporaire" storage/logs/laravel.log | tail -n 5
  ```
- **Sous Windows (PowerShell)** :
  ```powershell
  Get-Content storage\logs\laravel.log -Tail 120
  ```
- **Ou directement via Artisan / Tinker** :
  ```bash
  php artisan tinker --execute="echo App\Models\User::first()->makeVisible(['two_factor_code'])->two_factor_code;"
  ```
Repérez les lignes du type :
```text
Voici votre code de sécurité temporaire pour vous connecter à l'espace d'administration :
**123456**
```

#### Désactiver la 2FA pour le développement (Optionnel) :
Si vous préférez vous connecter sans code 2FA en local, exécutez simplement cette commande Tinker :
```bash
php artisan tinker --execute="App\Models\User::first()->update(['two_factor_enabled' => false]);"
```

#### Modifier le mot de passe d'administration via Tinker :
```bash
php artisan tinker --execute="App\Models\User::first()->update(['password' => Hash::make('votre_nouveau_mot_de_passe')]);"
```

---

## 🌐 Fonctionnalités du Projet

### 1. Site Vitrine Public
- **Accueil (`/`)** : Bannière dynamique avec image/vidéo, chiffres clés, résumé des activités, aperçu des races, témoignages et localisation.
- **À propos (`/a-propos`)** : Histoire, valeurs et équipe de la ferme.
- **Catalogue Volailles & Poussins (`/races-poussins`)** : Liste des races avec filtres par catégorie, fiches détaillées (`/races-poussins/{slug}`), caractéristiques génétiques, âges et tarifs.
- **Activités (`/nos-activites`)** : Détail complet de chaque activité (`/nos-activites/{slug}`) rédigé via éditeur riche.
- **Nos Locaux (`/nos-locaux`)** : Visite guidée des infrastructures (poulaillers, couvoirs, biosécurité).
- **Qualité & Biosécurité (`/qualite-biosecurite`)** : Protocoles sanitaires, dépistages et vaccinations.
- **Galerie Médias (`/galerie`)** : Photothèque et vidéothèque de la ferme.
- **Actualités (`/actualites`)** : Blog et annonces avec fiches de lecture individuelles (`/actualites/{slug}`).
- **FAQ (`/faq`)** : Questions fréquentes des éleveurs et clients avec accordéon interactif.
- **Contact (`/contact`)** : Formulaire de prise de contact avec notification e-mail immédiate, coordonnées téléphoniques, liens directs WhatsApp et carte d'accès.

### 2. Back-Office d'Administration (`/admin`)
- **Tableau de Bord** : Vue d'ensemble, compteurs clés et derniers messages reçus.
- **Réglages du Site** : Nom du site, bannières d'accueil, réseaux sociaux, coordonnées, horaires d'ouverture et intégration Google Maps.
- **Gestion des Pages** : Personnalisation des textes, sous-titres, illustrations et balises SEO (méta-descriptions) de toutes les pages.
- **Catalogue de Volailles** : Ajout, modification, gestion des prix, disponibilités et photos.
- **Activités & Services** : Gestion complète avec éditeur WYSIWYG TipTap.
- **FAQ** : Ajout, tri et mise à jour des questions/réponses.
- **Médiathèque** : Téléversement de photos et vidéos avec sélecteur de point focal (`focal_point`) pour un recadrage parfait sur mobile et desktop.
- **Témoignages** : Publication et modération des avis clients.
- **Actualités** : Rédaction d'articles avec images d'illustration et gestion de la publication.
- **Boîte de Réception** : Consultation des messages envoyés par les prospects avec statut de lecture et réponse directe par mail.
- **Gestion Multi-Administrateurs** : Création de nouveaux comptes administrateurs, activation/désactivation et révocation des accès.
- **Profil & Sécurité** : Modification des informations personnelles, changement de mot de passe et bascule de la double authentification (2FA).

---

## 📦 Compilation pour la Production

Pour préparer l'application pour le déploiement sur un serveur de production :

```bash
# 1. Compiler et minifier les assets frontend
npm run build

# 2. Optimiser les caches de Laravel
php artisan config:cache
php artisan route:cache
php artisan view:cache

# 3. Lancer les migrations de production
php artisan migrate --force
```

---

## 🔧 Dépannage & FAQ Développeur

<details>
<summary><b>1. Erreur : "Vite manifest not found"</b></summary>

Cela signifie que le frontend n'est pas actif.
- En développement : lancez `npm run dev` dans un terminal séparé.
- En production : exécutez `npm run build`.
</details>

<details>
<summary><b>2. Les images téléversées ne s'affichent pas (erreur 404 sur <code>/storage/...</code>)</b></summary>

Assurez-vous d'avoir exécuté la commande pour créer le lien symbolique :
```bash
php artisan storage:link
```
Sous Windows, si des permissions sont requises, lancez votre terminal PowerShell en mode Administrateur ou activez le mode Développeur Windows.
</details>

<details>
<summary><b>3. Erreur SQL ou "Base de données introuvable"</b></summary>

Vérifiez que votre serveur MySQL (Laragon ou XAMPP) est bien démarré. Assurez-vous que le nom de la base dans `.env` (`DB_DATABASE=ferme_avicole`) existe, ou laissez `php artisan migrate` créer la base lors de l'exécution.
</details>

<details>
<summary><b>4. Événements ou enregistrements lents / blocage lors de la sauvegarde</b></summary>

Vérifiez votre configuration `BROADCAST_CONNECTION` dans `.env` :
- Si Laravel Reverb n'est pas lancé via `php artisan reverb:start`, laissez `BROADCAST_CONNECTION=log`.
</details>

<details>
<summary><b>5. Vider et réinitialiser les caches Laravel</b></summary>

```bash
php artisan optimize:clear
```
</details>

---

## 📄 Licence

Ce projet est sous licence [MIT](LICENSE).
