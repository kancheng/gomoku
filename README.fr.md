# Gomoku – Démo HTML Canvas

![Demo](demo.png)

Un **Gomoku** léger en **HTML + JavaScript + Canvas** :

- PvP (Humain vs Humain) et PvE (Humain vs IA)
- IA simple (score) : bloque les menaces et construit l’attaque
- Relecture (Précédent/Suivant + curseur)
- Export/Import JSON (résumé + logs d’interdits)
- Interface multilingue avec langue mémorisée (localStorage)

## Lancer la démo

Ouvrez `index.html` directement dans votre navigateur.

## Exécution

1. Cloner le dépôt (ou télécharger les fichiers)
2. Ouvrir `index.html`
3. Choisir le mode, la couleur et la langue dans l’UI

## Règles (restrictions type Renju pour Noir)

- Interdits Noir : surligne (6+), double-trois, double-quatre
- Noir gagne seulement avec **5 exact**
- Blanc gagne avec **5 ou plus**

## Export / Import

- Export JSON : `moves`, `summary`, `forbidden_events`
- Import JSON : coller puis charger