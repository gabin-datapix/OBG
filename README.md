# O Bistrot Gourmand — Dossier site web

## Structure du dossier

```
OBG/
├── index.html                  ← La landing page (ouvrir dans un navigateur)
├── README.md                   ← Ce fichier
│
├── images/
│   ├── hero/                   ← Photo principale (fond du grand titre OBG)
│   │                             → 1 photo paysage, min. 1920×1080 px
│   │
│   ├── ardoise/                ← Photos de l'ardoise du jour
│   │                             → Prises de l'ardoise murale, craie lisible
│   │
│   ├── plats/                  ← Photos des plats signature
│   │   burger-maison.jpg       → Le burger charolais
│   │   tartare-couteau.jpg     → Le tartare préparé minute
│   │   creme-brulee-tonka.jpg  → La crème brûlée fève tonka
│   │
│   ├── galerie/                ← Photos pour la mosaïque (section "En images")
│   │                             → 6 photos min. : salle, comptoir, plats, équipe…
│   │
│   ├── equipe/                 ← Photo d'Olivia & Olivier
│   │   olives-en-salle.jpg     → Portrait en salle ou derrière le comptoir
│   │
│   └── logo/                   ← Logo officiel si disponible
│       logo-obg.png            → Format PNG fond transparent
│       logo-obg-blanc.png      → Version blanche (pour fond teal)
│
└── fonts/                      ← Police personnalisée (optionnel)
    README-fonts.md             → Instructions pour remplacer Cormorant Garamond
                                   par Trajan Pro si vous avez la licence
```

## Comment utiliser

1. **Ouvrir la page** : double-clic sur `index.html` → s'ouvre dans le navigateur
2. **Ajouter les photos** : déposer les fichiers dans les bons sous-dossiers `images/`
3. **Brancher les photos dans le HTML** : remplacer les fonds dégradés par des `<img>` ou `background-image: url(images/…)` dans `index.html`

## Photos recommandées (par priorité)

| Priorité | Section | Description |
|----------|---------|-------------|
| ★★★ | Hero | Vue de la salle ou façade rue de Bretagne |
| ★★★ | Équipe | Olivia & Olivier ensemble, souriants |
| ★★ | Plats | Burger, tartare, crème brûlée (lumière naturelle) |
| ★★ | Galerie | 6 scènes variées (salle, ardoise, plat, café…) |
| ★ | Ardoise | Photo de l'ardoise un mardi type |

## Contact dev

Pour toute modification du site, les variables de couleur et typographie
sont regroupées en haut de `index.html` dans la section `:root { … }`.
