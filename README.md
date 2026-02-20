# Application React + Vite + Supabase

Ce projet est une application web moderne construite avec React, Vite, Tailwind CSS et Supabase.

## Installation Locale

Suivez ces étapes pour installer et exécuter l'application sur votre machine locale.

### Prérequis

- [Node.js](https://nodejs.org/) (version 18 ou supérieure recommandée)
- [npm](https://www.npmjs.com/) (généralement inclus avec Node.js)

### Étapes d'installation

1. **Cloner le dépôt**
   ```bash
   git clone <url-du-depot>
   cd <nom-du-projet>
   ```

2. **Installer les dépendances**
   Utilisez npm pour installer les bibliothèques nécessaires :
   ```bash
   npm install
   ```

3. **Configuration de l'environnement**
   Créez un fichier `.env` à la racine du projet (s'il n'existe pas déjà) et ajoutez vos identifiants Supabase :
   ```env
   VITE_SUPABASE_URL=votre_url_supabase
   VITE_SUPABASE_PUBLISHABLE_KEY=votre_cle_publique_supabase
   ```
   *Note : Un fichier `.env` est déjà présent dans ce dépôt avec des valeurs par défaut.*

4. **Lancer le serveur de développement**
   Démarrez l'application en mode développement :
   ```bash
   npm run dev
   ```
   L'application sera disponible par défaut à l'adresse [http://localhost:5173](http://localhost:5173) (ou le port indiqué dans votre terminal, par exemple 8080).

### Autres commandes utiles

- **Construire pour la production :**
  ```bash
  npm run build
  ```
- **Aperçu du build de production :**
  ```bash
  npm run preview
  ```
- **Vérification du code (Linting) :**
  ```bash
  npm run lint
  ```

---

# React + Vite + Supabase Application

This project is a modern web application built with React, Vite, Tailwind CSS, and Supabase.

## Local Installation

Follow these steps to install and run the application on your local machine.

### Prerequisites

- [Node.js](https://nodejs.org/) (version 18 or higher recommended)
- [npm](https://www.npmjs.com/) (usually bundled with Node.js)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <project-name>
   ```

2. **Install dependencies**
   Use npm to install the necessary libraries:
   ```bash
   npm install
   ```

3. **Environment Configuration**
   Create a `.env` file in the project root (if it doesn't already exist) and add your Supabase credentials:
   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
   ```
   *Note: An `.env` file is already present in this repository with default values.*

4. **Run the development server**
   Start the application in development mode:
   ```bash
   npm run dev
   ```
   The application will be available by default at [http://localhost:5173](http://localhost:5173) (or the port shown in your terminal, such as 8080).

### Other Useful Commands

- **Build for production:**
  ```bash
  npm run build
  ```
- **Preview the production build:**
  ```bash
  npm run preview
  ```
- **Code validation (Linting):**
  ```bash
  npm run lint
  ```
