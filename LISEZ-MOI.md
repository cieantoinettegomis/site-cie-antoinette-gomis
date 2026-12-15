# Site de la Compagnie Antoinette Gomis : guide de mise en ligne

Version du 15 décembre 2026. Ce dossier sert à Cyril Machenaud et à toute personne ou tout outil qui l'aide (Muse, Claude…). Il contient le site complet et la marche à suivre pour le mettre en ligne sur **cieantoinettegomis.com**, gratuitement à part le nom de domaine.

---

## 1. Ce qu'il y a dans le dossier

| Élément | Rôle |
|---|---|
| `index.html` | Tout le site en un seul fichier : textes, mise en page (CSS) et navigation (JavaScript). Version française et anglaise. |
| `mentions-legales.html` | Page des mentions légales (association loi 1901, SIRET, hébergeur Cloudflare). |
| `favicon.svg` | Icône AG affichée dans l'onglet du navigateur. |
| `img/` | 161 images : photos des spectacles, portraits de l'équipe, logos des partenaires, image de partage `og-cie.jpg`, icône iPhone `apple-touch-icon.png`. |
| `vid/` | **4 vidéos à ajouter vous-même** (voir ci-dessous) : `teaser-griot.mp4`, `teaser-silence.mp4`, `freestyle-cag.mp4`, `crew-legend.mp4`. |
| `LISEZ-MOI.md` | Ce guide. |

**Les vidéos ne sont pas dans ce zip** : elles pèsent chacune 12 à 16 Mo et n'ont pas pu être récupérées ici. Elles n'ont pas changé depuis le 23 novembre : reprenez le dossier `vid/` du précédent zip `site-cie-antoinette-gomis.zip` (≈ 72 Mo) et placez-le à côté de `img/`. Sans ce dossier, le site fonctionne mais les 4 vidéos restent noires.

Structure finale attendue :

```
site/
├── index.html
├── mentions-legales.html
├── favicon.svg
├── LISEZ-MOI.md
├── img/   (161 fichiers)
└── vid/   (4 fichiers .mp4)
```

Total : 169 fichiers, environ 76 Mo. Aucun fichier ne dépasse 25 Mo (limite de Cloudflare et de l'envoi par le site GitHub).

---

## 2. Les décisions déjà prises

- **Hébergement** : Cloudflare Pages (gratuit, https automatique).
- **Code** : un dépôt GitHub gratuit, relié à Cloudflare. Chaque modification envoyée sur GitHub met le site à jour tout seul en une à deux minutes.
- **Nom de domaine** : `cieantoinettegomis.com`, acheté sur Cloudflare Registrar (environ 10 € par an, prix coûtant). Le `.fr` n'est pas vendu par Cloudflare.
- **Contact** : pas de formulaire ; des boutons « Écrire à la compagnie » ouvrent un e-mail vers `cieantoinettegomis@gmail.com`.
- **Image de partage** (aperçu sur WhatsApp, Facebook…) : elle pointe déjà vers `https://cieantoinettegomis.com/img/og-cie.jpg`. **Si un autre nom de domaine est choisi, il faut changer cette adresse dans `index.html`** (balise `og:image`).
- **Éditeur** : association « Compagnie Antoinette Gomis », siège 9 rue des Chênes, 95570 Bouffémont ; directeur de publication Cyril Machenaud.

---

## 3. Mise en ligne pas à pas (compter 1 h à 1 h 30)

### Avant de commencer
- Un ordinateur avec Chrome ou Edge (le glisser-déposer de dossiers marche mieux).
- Le dossier du site décompressé, avec `vid/` ajouté.
- L'adresse `cieantoinettegomis@gmail.com` (ou celle de Cyril) et son mot de passe, pour recevoir les codes de vérification.
- Une carte bancaire pour le nom de domaine.

> Les étapes « compte », « paiement » et « autorisation » se font toujours par Cyril lui-même : un assistant (Muse, Claude) peut guider, pas saisir de mot de passe ni de carte.

### Étape 1 : créer le compte GitHub (5 min)
1. Aller sur **github.com** → *Sign up*.
2. Utiliser de préférence `cieantoinettegomis@gmail.com`, pour que le compte appartienne à la compagnie.
3. Nom d'utilisateur suggéré : `cieantoinettegomis`. Choisir le plan gratuit (*Free*).
4. Valider l'e-mail (code reçu par mail).

### Étape 2 : créer le dépôt et y déposer le site (15 min)
1. En haut à droite, **+** → *New repository*.
2. Nom : `site-cie-antoinette-gomis`. Visibilité : *Public* (ou *Private* : Cloudflare fonctionne aussi). Cocher **Add a README file** (le dépôt ne doit pas être vide pour l'envoi suivant).
3. *Create repository*.
4. Dans le dépôt : **Add file → Upload files**.
5. **GitHub accepte 100 fichiers maximum par envoi**, et `img/` en contient 161. Préparation sur l'ordinateur : créer deux dossiers temporaires, `lot-A` et `lot-B`, et dans chacun un sous-dossier nommé exactement `img`. Mettre dans `lot-A/img` les images de `andreas.jpg` à `lab-repetition.jpg` (88 fichiers, ordre alphabétique) et dans `lot-B/img` celles de `logo-adami.jpg` à `transmission.jpg` (73 fichiers).
   - **Envoi 1** : glisser `index.html`, `mentions-legales.html`, `favicon.svg`, `LISEZ-MOI.md` et le dossier **`vid`** entier. → *Commit changes*.
   - **Envoi 2** : *Add file → Upload files*, glisser le dossier **`lot-A/img`** (le dossier `img` lui-même, pas son contenu). → *Commit changes*.
   - **Envoi 3** : pareil avec **`lot-B/img`**. GitHub range les deux lots dans le même dossier `img/`. → *Commit changes*.
6. Vérifier : le dépôt doit afficher `img/`, `vid/`, `index.html`, `mentions-legales.html`, `favicon.svg`, `README.md`, `LISEZ-MOI.md`. Dans `img/`, 161 fichiers.

*Variante plus simple si on préfère une application : **GitHub Desktop** (gratuit) n'a pas de limite de 100 fichiers. On clone le dépôt, on copie tout le dossier du site dedans, puis* Commit *et* Push.

### Étape 3 : acheter le nom de domaine (10 min)
1. Créer un compte sur **dash.cloudflare.com** (même e-mail conseillé) et valider l'e-mail.
2. Menu de gauche : **Domain Registration → Register Domains** (ou *Domaines → Enregistrer*).
3. Chercher `cieantoinettegomis.com`, l'ajouter, renseigner le titulaire (l'association, adresse de Bouffémont), ajouter la carte, payer.
4. Activer le renouvellement automatique pour ne pas perdre le domaine dans un an.
5. Le domaine apparaît ensuite dans le compte Cloudflare comme un site actif (cela peut prendre quelques minutes).

### Étape 4 : créer le projet Cloudflare Pages relié à GitHub (10 min)
1. Menu de gauche : **Workers & Pages** → **Create** (Créer).
2. Choisir l'onglet **Pages** puis **Connect to Git** (Importer un dépôt Git). Si l'écran propose d'abord un « Worker », chercher le lien *Pages* / *Get started with Pages*.
   ⚠️ Ne pas choisir *Upload assets* / *Direct upload* : un projet créé par envoi direct ne peut plus jamais être relié à GitHub.
3. *Connect GitHub* → autoriser l'application **Cloudflare Workers and Pages** sur le compte GitHub (on peut limiter l'accès au seul dépôt `site-cie-antoinette-gomis`).
4. Sélectionner le dépôt → *Begin setup*.
5. Réglages :
   - Project name : `cieantoinettegomis` (donnera une adresse provisoire `cieantoinettegomis.pages.dev`)
   - Production branch : `main`
   - Framework preset : **None**
   - Build command : **laisser vide** (ou `exit 0`)
   - Build output directory : **laisser vide** (ou `/`)
6. **Save and Deploy**. Au bout d'une à deux minutes, cliquer sur l'adresse `….pages.dev` : le site doit s'afficher.

### Étape 5 : brancher le nom de domaine (5 min, puis jusqu'à 1 h d'attente)
1. Dans le projet Pages : onglet **Custom domains** → *Set up a custom domain*.
2. Saisir `cieantoinettegomis.com` → *Continue* → *Activate domain*. Comme le domaine est chez Cloudflare, tout se règle automatiquement.
3. Recommencer avec `www.cieantoinettegomis.com`.
4. Le statut passe de *Initializing* à *Active*. Le cadenas https arrive tout seul (de quelques minutes à une heure).

### Étape 6 : vérifier (15 min)
Sur ordinateur **et** sur téléphone :
- [ ] `https://cieantoinettegomis.com` et `https://www.cieantoinettegomis.com` ouvrent le site, avec le cadenas.
- [ ] Le menu fonctionne, les menus déroulants s'ouvrent, chaque spectacle a sa page.
- [ ] Le drapeau en haut à droite bascule en anglais (adresses en `#en-…`).
- [ ] Les 4 vidéos se lancent (Le Dernier Griot, Le Silence, Freestyle CAG, Crew Legend).
- [ ] Les photos s'affichent partout, y compris les logos des partenaires.
- [ ] Les boutons « Écrire à la compagnie » ouvrent un e-mail vers `cieantoinettegomis@gmail.com`.
- [ ] Le lien « Mentions légales » du pied de page ouvre la page et son bouton retour revient au site.
- [ ] Envoyer le lien à quelqu'un sur WhatsApp : l'aperçu montre l'image orange « Compagnie Antoinette Gomis ».
- [ ] L'icône AG apparaît dans l'onglet du navigateur.

---

## 4. Modifier le site après la mise en ligne

- **Aujourd'hui** : modifier `index.html` (dans GitHub : ouvrir le fichier → icône crayon → modifier → *Commit changes*). Cloudflare republie tout seul. Pour une photo : *Add file → Upload files* dans `img/`, puis mettre son nom dans `index.html`.
- **Chaque texte existe deux fois** : une fois en français, une fois en anglais (sections dont l'identifiant commence par `en-`). Toute modification doit être faite dans les deux.
- **Plus tard** : brancher **Pages CMS** (gratuit, se connecte au compte GitHub) pour modifier textes, dates et photos sans toucher au code. Le site étant aujourd'hui un seul fichier HTML, cela demandera d'abord de sortir les contenus qui changent souvent (agenda, équipe) dans des fichiers de données. C'est un chantier à part, à faire après la mise en ligne.

### Repères dans `index.html` (pour Muse ou un développeur)
- Un seul fichier, une seule balise `<script>` à la fin ; pas de dépendance à installer, pas de compilation.
- Polices Google Fonts : *Big Shoulders Display* (titres) et *Work Sans* (texte).
- Chaque « page » est une `<section>` avec un identifiant ; la navigation se fait par l'adresse (`#agenda`, `#en-agenda`…).
- Pages françaises : `histoire`, `equipe`, `partenaires`, `spectacles`, `symphonique`, `griot`, `panenka`, `silence`, `ombres`, `images`, `ateliers`, `collaborations`, `direction`, `accompagnement`, `agenda`, `citations`, `medias`, `videos`, `contact` (+ l'accueil).
- Pages anglaises : les mêmes, précédées de `en-`.
- Thème « Jour et Nuit » : sombre par défaut, clair si le téléphone ou l'ordinateur est réglé en mode clair (`prefers-color-scheme`).
- Guillemets : « » en français, “ ” en anglais.

---

## 5. Informations encore en attente (non bloquantes)

Le site peut partir en ligne tel quel ; ces points se compléteront ensuite :
- Liens billetterie du **7 mars 2027** (Images, Auditorium du Conservatoire Maurice Ravel, Paris 13e) et du **16 mars 2027** (Biennale SQPD, Orgeval) : le site affiche « Billetterie bientôt ».
- Dates de **Rebirth – Laboratoire de création chorégraphique** : « à préciser avec La Place ».
- Teasers **Panenka** et **Images Symphonique** : « à venir ».
- Photo de **Lorenzo Marcolini** (initiales « LM » pour l'instant).
- Article **Elle 2022** : introuvable en ligne, un scan peut le remplacer.
- Relecture de la version anglaise par un anglophone.

---

## 6. Liens utiles
- Version de travail du site (privée) : https://claude.ai/artifact/FuEJAjXPgD27j6iaFW7wPU
- Cloudflare Pages, site statique : https://developers.cloudflare.com/pages/framework-guides/deploy-anything/
- Cloudflare Pages, liaison GitHub : https://developers.cloudflare.com/pages/configuration/git-integration/github-integration/
- GitHub : https://github.com · GitHub Desktop : https://desktop.github.com
- Pages CMS (plus tard) : https://pagescms.org
