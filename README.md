# Portfolio — Brady Musianana × Brydge Group

Site vitrine en une page (HTML/CSS/JS, aucune dépendance à installer) présentant le fil rouge
de la spécialisation : audit, SWOT, persona, visuel et vidéo de lancement, copywriting AIDA,
script de réponses 3E, et bilan des retours reçus.

## Contenu

```
index.html       la page (tout le CSS et le JS sont inline)
assets/          images et vidéo réelles utilisées par la page
  portrait.png
  static_visual.png
  reel.mp4
  reel_poster.jpg
  frame_poles.jpg
  frame_cta.jpg
```

## Avant de le mettre en ligne

Dans `index.html`, remplace les quelques infos entre crochets `[ ]` :
email, téléphone, lien LinkedIn, outils, ce que tu recherches, et la mention exacte de
l'usage de l'IA attendue par ta tutrice (section "Mentions", tout en bas de la page).

## Mettre en ligne avec GitHub Pages

1. Crée un nouveau dépôt sur GitHub (public), par exemple `brydge-group-portfolio`.
2. Mets tous les fichiers de ce dossier à la racine du dépôt (y compris le dossier `assets/`), puis commit/push :
   ```bash
   git init
   git add .
   git commit -m "Portfolio Brydge Group"
   git branch -M main
   git remote add origin https://github.com/<ton-compte>/brydge-group-portfolio.git
   git push -u origin main
   ```
3. Dans le dépôt GitHub : **Settings → Pages → Build and deployment → Source : Deploy from a branch**, choisis la branche `main` et le dossier `/ (root)`, puis **Save**.
4. Après une minute ou deux, le site est en ligne à l'adresse indiquée par GitHub Pages (en général `https://<ton-compte>.github.io/brydge-group-portfolio/`).

C'est ce lien qu'il faut envoyer dans le document demandé par l'énoncé (« Envoyez le lien vers votre portfolio »).
