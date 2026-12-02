# Portfolio — Moaye Line Esther Kouassi

Portfolio professionnel (ingénieure en cybersécurité) en **React**, dans un seul fichier `index.html`.
React, Tailwind CSS et les icônes Lucide sont chargés via CDN : aucune installation ni build nécessaire.

## Aperçu local

Ouvrez simplement `index.html` dans un navigateur (double-clic), ou servez le dossier :

```powershell
# Python
python -m http.server 8000
# puis ouvrez http://localhost:8000
```

## Personnalisation

Toutes les informations sont centralisées dans l'objet **`DATA`** en haut du `<script>` de `index.html` :
identité, à propos, expériences, compétences, projets, distinctions, certifications, formation, contact.

À compléter :
- **Photo** : déposez votre image (ex. `photo.jpg`) dans ce dossier et renseignez son nom dans `identity.photo`.
- **LinkedIn** : `identity.linkedin`.
- **Poste ANSSI** : période et missions (champ `experiences`).
- **Certificats** : ajoutez les images et reliez-les.

## Déploiement sur GitHub Pages

```powershell
git init
git add .
git commit -m "portfolio initial"
git branch -M main
gh repo create lineestherkouassi.github.io --public --source=. --push
```

Puis sur GitHub : dépôt → **Settings → Pages** → source = branche `main`.
Le site sera en ligne sur `https://lineestherkouassi.github.io`. # TIA : Le lien est inaccessible hein

## Remarques

- Le formulaire de contact ouvre le client mail (`mailto:`). Pour un envoi sans client mail,
  branchez un service gratuit (ex. Formspree).
- Chargement via CDN : pour un meilleur SEO et de meilleures performances, une version
  Vite + React + TypeScript (avec build) peut être produite.
