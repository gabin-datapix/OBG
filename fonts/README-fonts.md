# Polices de caractères

## Polices actuelles (chargées depuis Google Fonts)

| Rôle | Famille | Usage |
|------|---------|-------|
| Display / titres | Cormorant Garamond | OBG, titres de sections |
| Corps / menus | Cormorant Infant | Texte long, descriptions |
| Interface | Inter | Navigation, boutons, étiquettes |
| Ardoise | Caveat | Texte façon craie sur l'ardoise |

## Remplacer par Trajan Pro (si vous avez la licence)

1. Déposer `TrajanPro-Regular.ttf` et `TrajanPro-Bold.ttf` dans ce dossier
2. Dans `index.html`, ajouter en haut du `<style>` :

```css
@font-face {
  font-family: "Trajan Pro";
  src: url("fonts/TrajanPro-Regular.ttf") format("truetype");
  font-weight: 400;
}
@font-face {
  font-family: "Trajan Pro";
  src: url("fonts/TrajanPro-Bold.ttf") format("truetype");
  font-weight: 700;
}
```

3. Dans `:root`, modifier :
```css
--font-display: "Trajan Pro", "Cormorant Garamond", Georgia, serif;
```
