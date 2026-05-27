# 🚗 AutoDiag Pro — PWA

Expert IA de diagnostic automobile installable sur mobile et desktop.

## 📁 Structure des fichiers

```
autodiag-pwa/
├── index.html        ← Application principale
├── manifest.json     ← Config PWA (nom, icônes, couleurs)
├── sw.js             ← Service Worker (cache + offline)
└── icons/
    ├── icon-192.png  ← Icône app
    └── icon-512.png  ← Icône splash
```

---

## 🚀 Déploiement sur Replit (depuis mobile)

### Étape 1 — Créer le projet
1. Ouvrez **replit.com** sur votre téléphone
2. Cliquez **+ Create Repl**
3. Choisissez le template **Static HTML**
4. Nommez-le `autodiag-pro`
5. Cliquez **Create Repl**

### Étape 2 — Uploader les fichiers
1. Dans le panneau gauche, cliquez l'icône **dossier**
2. Supprimez le fichier `index.html` existant
3. Uploadez tous les fichiers un par un :
   - `index.html`
   - `manifest.json`
   - `sw.js`
4. Créez un dossier `icons/` et uploadez :
   - `icon-192.png`
   - `icon-512.png`

### Étape 3 — Lancer
1. Cliquez le bouton vert **Run**
2. Replit génère une URL du type :
   `https://autodiag-pro.votrenom.repl.co`

---

## 📲 Installation sur les téléphones

### Android (Chrome)
1. Ouvrez l'URL dans Chrome
2. Une bannière apparaît : **"Installer AutoDiag Pro"**
3. Tapez **Installer** → L'icône apparaît sur l'écran d'accueil

### iPhone (Safari)
1. Ouvrez l'URL dans **Safari** (pas Chrome)
2. Tapez le bouton **Partager** (carré avec flèche)
3. Choisissez **"Sur l'écran d'accueil"**
4. Tapez **Ajouter**

---

## ✨ Fonctionnalités

- 💬 **Chat IA** — Codes OBD, symptômes, questions libres
- 📷 **Analyse photo** — Tableau de bord, pièces, voyants
- 📁 **Dossiers véhicules** — Un profil par voiture
- 🔄 **Suivi réparations** — En attente / En cours / Résolu / Surveillance
- 💾 **Stockage local** — Données sauvegardées sur l'appareil
- 📶 **Offline partiel** — Interface accessible sans internet

---

## 🔑 Clé API

L'application utilise l'API Anthropic via claude.ai.
Aucune configuration nécessaire quand déployée via Claude.
