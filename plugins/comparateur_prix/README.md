# Comparateur de prix — plugin Standard Notes

Compare les prix au kilo / litre / unité entre Leclerc, Lidl et d'autres grandes surfaces.

## Installation
1. Copier le dossier `plugins/comparateur_prix/` dans le dépôt `standard_notes` (branche publiée par GitHub Pages).
2. Pousser, attendre la mise à jour de GitHub Pages.
3. Dans Standard Notes : Préférences → Général → Extensions avancées → « Installer une extension », coller :
   `https://lse672.github.io/standard_notes/plugins/comparateur_prix/ext.json`
4. Créer une note vide et choisir « Comparateur de prix » comme éditeur.

## Fichiers
- `index.html` : le plugin (autonome, sans dépendance externe)
- `ext.json` : le manifeste Standard Notes

Les données sont stockées en JSON dans le texte de la note.
