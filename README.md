# Portfolio — BTS SIO SLAM

Portfolio pour les épreuves E4 et E5 du BTS SIO, option SLAM (CNED, session 2027). Site statique
sans dépendance ni build, publié avec GitHub Pages.

## Contenu

| Fichier | Rôle |
| --- | --- |
| `index.html` | Accueil : profil, réalisations, compétences techniques, parcours, contact |
| `maxesport.html` | Réalisation 01 : stage de 1re année (Maxesport) |
| `footbar.html` | Réalisation 02 : stage de 2e année (FOOTBAR) |
| `competences.html` | Tableau de synthèse : compétences des blocs 1 (E4) et 2 (E5) × réalisations |
| `assets/style.css` | Feuille de style unique (thème clair/sombre, mobile, impression) |

Chaque dossier de réalisation suit la même structure : fiche descriptive (besoin, ressources,
environnement, productions, accès), démarche, extraits de code, choix techniques, résultats,
limites, compétences du référentiel mobilisées.

Aucune donnée interne aux entreprises d'accueil n'est republiée : seuls les éléments déjà présents
dans les README des dépôts de référence (privés) sont repris.

## Modifier le contenu

Chaque page est un fichier HTML autonome. Éditer directement le fichier, vérifier dans un
navigateur, puis commiter. Garder la cohérence entre les tableaux de compétences des pages
de réalisation et `competences.html`.

## Publier (GitHub Pages)

**Settings → Pages → Build and deployment → Source : Deploy from a branch**, branche `main`,
dossier `/ (root)`. Le site est servi à `https://o-zurek.github.io/portfolio/`.

## Le jour de l'épreuve

- Le site fonctionne hors ligne (ouvrir `index.html`) ; seules les polices viennent de Google Fonts,
  avec des polices système en repli.
- Version papier : impression depuis le navigateur, une feuille de style dédiée masque la
  navigation et affiche les URL des liens.
