# 🤖 Team EV3olution — Site Web

## Structure des fichiers

```
ev3olution-site/
├── index.html          ← Page principale
├── programmes.html     ← Page des programmes
├── photos/             ← Mets tes photos ici
│   └── robot.jpg       ← Photo principale du robot
└── code/               ← Mets tes fichiers de code ici
    ├── mission1.c
    ├── mission2.c
    ├── mission3.py
    └── mission4.py
```

## Comment ajouter les photos

Dans `index.html`, cherche ce commentaire :
```html
<!-- Remplace cette div par une vraie photo : <img src="photos/robot.jpg" alt="Notre robot EV3"> -->
```
Supprime la div placeholder et décommente la balise `<img>`.

## Hébergement sur GitHub Pages (GRATUIT)

### Étape 1 — Créer un compte GitHub
→ https://github.com/signup

### Étape 2 — Créer un nouveau dépôt
- Clique sur "New repository"
- Nom : `ev3olution` (ou ce que tu veux)
- Coche "Public"
- Clique "Create repository"

### Étape 3 — Uploader les fichiers
- Sur la page de ton dépôt, clique "uploading an existing file"
- Glisse-dépose TOUS les fichiers du dossier ev3olution-site
- Clique "Commit changes"

### Étape 4 — Activer GitHub Pages
- Va dans Settings → Pages
- Source : "Deploy from a branch"
- Branch : main / (root)
- Clique Save

### Étape 5 — Ton site est en ligne ! 🎉
URL : https://TON_USERNAME.github.io/ev3olution/

---
Projet GEII · Lego Mindstorms EV3 · 2025–2026
