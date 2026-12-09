# Charte graphique — Thomas Bonhomme

<p align="center">
  <img src="Logo.jpeg" alt="Logo Thomas Bonhomme" width="320">
</p>

<p align="center"><strong>Couteau multifonctions applicatif</strong></p>

Ce dépôt rassemble l'identité visuelle de Thomas Bonhomme : logos, palette, typographies et règles d'usage.
La référence complète est le fichier [`design.md`](design.md).

---

## Logos

| Monogramme | Logo complet | Signature |
|:---:|:---:|:---:|
| <img src="Logo_TB.jpeg" alt="Monogramme TB" width="200"> | <img src="Logo.jpeg" alt="Logo avec nom" width="200"> | <img src="Logo_couteau.png" alt="Couteau multifonctions applicatif" width="200"> |
| `Logo_TB.jpeg` | `Logo.jpeg` | `Logo_couteau.png` |
| Avatars, favicons, petits formats | Documents, en-têtes, présentations | Illustration de la signature |

**Règles :** garder une zone de protection autour du logo, ne jamais le déformer ni le recolorer.

---

## Palette

| Couleur | Hex | Rôle |
|---|---|---|
| Fond clair | `#FBF8FF` | Fond des visuels et des pages |
| Bleu nuit | `#041A3F` | Titres, texte, nom sous le logo |
| Bleu roi | `#0150A4` | Couleur secondaire |
| Bleu ciel | `#049EEB` | Couleur secondaire |
| Cyan | `#46CEF5` | Couleur secondaire, focus |
| Magenta | `#C44184` | Accent |
| Corail | `#F66F48` | Accent |

### Dégradé signature

Issu du monogramme TB :

```css
/* Dégradé chaud : barre du T, panse du B */
linear-gradient(90deg, #049EEB 0%, #C44184 55%, #F66F48 100%);

/* Dégradé profond : jambage du T, base du B */
linear-gradient(90deg, #041A3F 0%, #0150A4 40%, #46CEF5 100%);
```

Réservé au logo, aux bandeaux et aux grands visuels. Jamais sur les boutons, les étiquettes ou le texte courant.

---

## Typographies

| Usage | Police |
|---|---|
| Titres | Montserrat ExtraBold |
| Sous-titres et bandeaux | Montserrat SemiBold |
| Texte courant | Open Sans Regular |
| Appels à l'action et étiquettes | Montserrat ExtraBold |

```html
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;800&family=Open+Sans:wght@400&display=swap" rel="stylesheet">
```

---

## Règles des publications

- Une idée par visuel
- Titre de 8 mots maximum
- Une seule couleur d'accent
- Signature et logo en bas
- Ton pédagogique

---

## Contenu du dépôt

```
├── design.md          Charte complète (source de référence)
├── Logo_TB.jpeg       Monogramme TB
├── Logo.jpeg          Logo avec nom
├── Logo_couteau.png   Illustration « Couteau multifonctions applicatif »
└── README.md
```
