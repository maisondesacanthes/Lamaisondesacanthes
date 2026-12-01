# La maison des acanthes — Site de location saisonnière à Lectoure

Site web en 5 langues (français, anglais, allemand, néerlandais, japonais).

## Contenu du dossier

- `index.html` — page principale (français)
- `en.html` — version anglaise
- `de.html` — version allemande
- `nl.html` — version néerlandaise
- `ja.html` — version japonaise
- `images/` — vos photos (voir `images/LISEZMOI.txt` pour la liste exacte)

## Mise en ligne sur GitHub Pages (gratuit)

1. **Créer un compte** sur https://github.com (bouton *Sign up*, votre e-mail suffit).
2. **Créer un dépôt** : cliquez sur **+** en haut à droite > *New repository*.
   - Nom : `maison-des-acanthes`
   - Visibilité : **Public**
   - Cliquez sur *Create repository*.
3. **Déposer les fichiers** : sur la page du dépôt, cliquez sur *uploading an existing file*, glissez-déposez tout le contenu de ce dossier (les 5 fichiers `.html`, le dossier `images/` et ce README), puis cliquez sur *Commit changes*.
4. **Activer GitHub Pages** :
   - Dans le dépôt : *Settings* > *Pages* (menu de gauche).
   - *Build and deployment* > *Source* : choisissez **Deploy from a branch**.
   - *Branch* : `main`, dossier `/ (root)` > *Save*.
5. **Patientez 1 à 2 minutes** : le site est en ligne à l'adresse
   `https://VOTRE-NOM-UTILISATEUR.github.io/maison-des-acanthes/`

## Ajouter vos photos

Après la mise en ligne, déposez vos photos dans le dossier `images/` du dépôt
(bouton *Add file* > *Upload files*), renommées comme indiqué dans
`images/LISEZMOI.txt`. Le site les affichera automatiquement.

Attention : jusqu'à ce que les photos soient déposées, les emplacements
affichent un texte indicatif au lieu d'une image.

## Modifier les textes

Cliquez sur un fichier `.html` dans le dépôt, bouton crayon ✏️ (*Edit*),
modifiez le texte, puis *Commit changes*. Le site se met à jour en 1 à 2 minutes.
Pensez à faire la modification dans les 5 langues si nécessaire
(ou demandez à votre assistant Vibe de le faire).

## Réservations (calendrier)

Dans chaque fichier `.html`, cherchez la ligne `const RESERVATIONS =`
et ajoutez vos périodes réservées au format `{ debut: "2027-05-01", fin: "2027-05-08" }`.

## Nom de domaine maison-des-acanthes.fr

1. Achetez le domaine sur un registrar (OVH, Gandi, bookmyname…) : environ 12-15 €/an, sans option supplémentaire.
2. Dans GitHub : *Settings* > *Pages* > *Custom domain* : saisissez `maison-des-acanthes.fr` > *Save*.
3. Chez le registrar, créez un enregistrement DNS comme indiqué par GitHub :
   - Type : `A` — Nom : `@` — Valeurs : `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Type : `CNAME` — Nom : `www` — Valeur : `VOTRE-NOM-UTILISATEUR.github.io`
4. Attendez quelques heures (propagation DNS), puis cochez *Enforce HTTPS* dans GitHub Pages.

Le site sera alors accessible sur https://maison-des-acanthes.fr

## Contact du site

Guillaume Sers : +33 6 63 58 45 54 · Caroline Sers : +33 6 09 40 26 35
lamaisonmedievalelectoure@gmail.com
