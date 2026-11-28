# Site web Leadup

Site vitrine en HTML + CSS (aucun JavaScript), en arabe de droite à gauche.

```
leadup-site/
├── index.html          la page
├── css/style.css       la mise en forme
└── images/             logo, favicon, capture d'écran
```

## 1. Liens de téléchargement (GitHub Releases)

Les installeurs et les guides sont hébergés sur https://github.com/Raynad27/Leadup/releases,
une release par rôle et par architecture :

| Tag de la release | Installeur | Guide |
|---|---|---|
| `Setup_Leadup_Surveillant_1.0.0_64bits` | `Setup_Leadup_Surveillant_1.0.0.exe` | `Guide_Leadup_Surveillant_AR.pdf` |
| `Setup_Leadup_Surveillant_1.0.0_32bits` | `Setup_Leadup_Surveillant_1.0.0_32bits.exe` | `Guide_Leadup_Surveillant_AR.pdf` |
| `Setup_Leadup_Directeur_1.0.0_64bits` | `Setup_Leadup_Directeur_1.0.0.exe` | `Guide_Leadup_Directeur_AR.pdf` |
| `Setup_Leadup_Directeur_1.0.0_32bits` | `Setup_Leadup_Directeur_1.0.0_32bits.exe` | `Guide_Leadup_Directeur_AR.pdf` |

Format d'un lien : `https://github.com/Raynad27/Leadup/releases/download/<TAG>/<FICHIER>`.

**Nouvelle version :** si vous créez de nouvelles releases (ex. `…_1.1.0_64bits`), cherchez
`1.0.0` dans `index.html` (Ctrl+H) et remplacez par le nouveau numéro, en vérifiant que les
noms de fichiers sont identiques. Mettez aussi à jour les tailles affichées (`81 MB`…).

## 2. Ajouter une vidéo (section « فيديوهات »)

1. Publiez la vidéo sur YouTube (Public ou Non répertoriée).
2. Copiez l'identifiant : dans `https://www.youtube.com/watch?v=AbCdEf12345`, c'est `AbCdEf12345`.
3. Dans `index.html`, section `id="fidyuhat"`, dans la carte voulue, remplacez le bloc
   `<div class="video__ph">…</div>` par :
   ```html
   <iframe src="https://www.youtube-nocookie.com/embed/AbCdEf12345" title="عنوان الفيديو"
           loading="lazy" allowfullscreen
           allow="accelerometer; encrypted-media; gyroscope; picture-in-picture"></iframe>
   ```
4. Retirez `video--soon` de la balise `<article class="video video--soon">`.
5. Adaptez le titre `<h3>` et la description `<p>` si besoin. Pour une vidéo de plus,
   copiez-collez une carte `<article class="video">…</article>` entière.

## 3. Mettre le site en ligne avec GitHub Pages

1. Créez un compte sur https://github.com (gratuit).
2. **New repository** → nom : `leadup` (ou `votre-nom.github.io` pour avoir une adresse sans sous-dossier) → **Public** → **Create repository**.
3. **Add file → Upload files** → glissez le **contenu** du dossier `leadup-site`
   (`index.html`, le dossier `css`, le dossier `images`) → **Commit changes**.
   `index.html` doit être à la racine du dépôt, pas dans un sous-dossier.
4. **Settings → Pages** → Source : **Deploy from a branch** → Branch : `main` / `(root)` → **Save**.
5. Après 1 à 2 minutes, le site est en ligne à :
   `https://votre-nom.github.io/leadup/`

Pour modifier le site plus tard : éditez le fichier sur GitHub (icône crayon) ou
ré-importez-le ; la mise en ligne se refait automatiquement.

**Nom de domaine (facultatif)** : achetez par exemple `leadup.ma` ou `leadup-app.com`,
puis Settings → Pages → **Custom domain**, et suivez les instructions DNS de GitHub.

## 4. Ajouter de vraies captures d'écran

La capture actuelle (`images/apercu-examens.jpg`) est une maquette.
Pour la remplacer : faites une capture du programme (touche Windows + Maj + S),
enregistrez-la en JPG dans `images/` sous le même nom, ou ajoutez d'autres
`<figure class="shot">` dans la section « لقطات » de `index.html`.

## 5. Tester sur votre PC avant la mise en ligne

Double-cliquez sur `index.html` : le site s'ouvre dans le navigateur.
Rétrécissez la fenêtre pour voir la version téléphone (menu ☰).
