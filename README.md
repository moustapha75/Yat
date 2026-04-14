# 📱 WALMARAM ADIYAH — Guide d'installation

## 🚀 Comment installer sur votre téléphone

### Option 1 — Ouvrir directement dans Chrome/Safari
1. Transférez le dossier `walmaram-adiyah` sur un hébergement web (GitHub Pages, Netlify, etc.)
2. Ouvrez l'URL dans Chrome (Android) ou Safari (iPhone)
3. Cliquez sur **"Ajouter à l'écran d'accueil"**
4. L'application s'installe comme une vraie app mobile !

### Option 2 — Utiliser depuis un serveur local (PC + téléphone)
1. Installez Python : https://python.org
2. Ouvrez un terminal dans ce dossier
3. Lancez : `python -m http.server 8080`
4. Sur votre téléphone (même réseau WiFi), ouvrez : `http://[IP-de-votre-PC]:8080`
5. Ajoutez à l'écran d'accueil

### Option 3 — GitHub Pages (gratuit)
1. Créez un compte sur https://github.com
2. Créez un nouveau repository
3. Uploadez les 3 fichiers (index.html, manifest.json, sw.js)
4. Allez dans Settings > Pages > Deploy from main branch
5. Votre URL : `https://votre-nom.github.io/votre-repo`

---

## 🔐 Compte par défaut
- **Identifiant** : admin  
- **Mot de passe** : admin123

⚠️ Changez le mot de passe après la première connexion !

---

## 📋 Fonctionnalités
- ✅ Authentification (connexion / inscription)
- ✅ Gestion des membres (ajout, modification, suppression)
- ✅ Commissions : Organisation, Finance, Culture, Administration
- ✅ Collecte du dimanche (100F / 200F / 500F)
- ✅ Statuts : Cotisé (1) / Présent sans cotiser (0) / Absent (vide)
- ✅ Recherche de membres
- ✅ Filtrage par sexe et commission
- ✅ Analyses mensuelles et annuelles
- ✅ Classement des membres
- ✅ Suivi des absences
- ✅ Sauvegarde locale (fonctionne sans internet)
- ✅ Mode application mobile (PWA)
