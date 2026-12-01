# Recrutement et formation, version neutre

Site statique de trois pages, autonome. Aucun lien sortant, aucune adresse a remplir :
il fonctionne des sa mise en ligne.

| Fichier | Role |
|---|---|
| `index.html` | Accueil, ouvre les deux documents |
| `manuel.html` | Manuel du personnel, style embarque |
| `direction.html` | Guide de la direction, style embarque |
| `style.css` | Feuille de style de l'accueil |
| `images/favicon.png` | Icone d'onglet |

`manuel.html` et `direction.html` embarquent leur propre style, ils s'ouvrent seuls.

## Mise en ligne

1. Deposer le contenu de ce dossier a la racine du depot, `index.html` compris.
2. Settings > Pages.
3. Source : `Deploy from a branch`. Branche `main`, dossier `/ (root)`. Save.
4. L'adresse s'affiche en haut de Settings > Pages apres une a deux minutes.

Reporte ensuite cette adresse dans les quatre reperes `adresse-a-remplir/recrutement/`
du depot du dossier.

## Le guide de la direction est accessible depuis l'accueil

C'est voulu ici : ce site est celui du dossier et de la direction. Si tu veux une version
destinee au personnel, publie `manuel.html` seul dans un autre depot, en retirant de sa
barre de navigation les entrees Accueil et Le guide, et les trois encadres qui renvoient
au guide.
