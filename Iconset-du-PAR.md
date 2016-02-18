# Iconset du PAR

Pour distinguer les typologies (DPC / FPTLV), deux icônes SVG ont été créées pour constituer un "iconset" (élément `par-iconset-svg`).

## Pourquoi des icônes

Dans la liste déroulante des typologies, on désirait distinguer la typologie de code `0` (DPC) des autres typologies (FPTLV).

Une première approche a été d'utiliser l'élément `par-pastille` pour simuler des icônes dans la liste déroulante. 
Problème : une fois sélectionnée, la typologie affichée comportait le label "DPC" ou "FPTLV" suivi de tabulations avant le libellé de la typologie.

Pour pallier au problème, la seconde approche a été de créé un *iconset* ([iron-iconset-svg](https://elements.polymer-project.org/elements/iron-iconset-svg)) avec deux icônes "faites maison".

## Création des icônes

Après avoir compulsé le [tutoriel SVG du MDN](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial), deux images au format SVG, très simples, ont été créées "à la main".

anfh-par-dpc.svg
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>

<svg version="1.1"
     baseProfile="full"
     width="24" height="24"
     xmlns="http://www.w3.org/2000/svg">

  <circle cx="12" cy="12" r="12"/>
  <text x="12" y="16" font-size="10" text-anchor="middle" fill="white" font-family="sans-serif" font-weight="bolder">DPC</text>

</svg>
```

anfh-par-fptlv.svg
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>

<svg version="1.1"
     baseProfile="full"
     width="24" height="24"
     xmlns="http://www.w3.org/2000/svg">

  <circle cx="12" cy="12" r="12"/>
  <text x="12" y="10" font-size="10" text-anchor="middle" fill="white" font-family="sans-serif" font-weight="bolder">FP</text>
  <text x="12" y="20" font-size="10" text-anchor="middle" fill="white" font-family="sans-serif" font-weight="bolder">TLV</text>

</svg>
```

Ces deux définitions d'icônes ont ensuite été intégrées dans un nouvel élément `par-iconset-svg`.

Les deux icônes ainsi mises à disposition dans l'application ont été utilisées dans la liste déroulante des typologies (élément `par-typologie-select`).

Les définitions d'icône SVG utilisant la balise `<texte>`, le problème d'affichage rencontré avec `par-pastille` a perduré avec les icônes SVG :-(

## Transformation des icônes

Le problème des images SVG était engendré par l'utilisation de la balise `<text>`. Pour pallier au problème, il a fallut transformer ces balises en balises `<path>`, non sujettes au problème.
Effectuer une telle transformation manuellement aurait été fastidieux.

Le logiciel libre [Inkscape](https://inkscape.org) a été utilisé pour réaliser la transformation.

1. Ouvrir un fichier SVG dans Inkscape
2. Sélectionner les éléments de texte
3. Appliquer une transformation d'objet en chemin (menu : `Chemin > Objet en chemin`)
4. Enregistrer le résultat dans un nouveau fichier pour ne pas écraser le fichier original (qui pourrait resservir). SVG est le format de fichier d'Inkscape. Cependant, Inkscape structure le fichier avec des balises qui lui sont propres.
5. Ouvrir le fichier SVG obtenu pour copier les balises `<path>` correspondant au texte et les intégrer dans l'élément `par-iconset-svg`.

