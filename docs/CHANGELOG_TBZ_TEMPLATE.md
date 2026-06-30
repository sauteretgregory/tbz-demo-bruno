# Changelog — TalentBusterZ Static User Template

## v0.7-reference

- Ajout Data Gate obligatoire.
- Séparation claire mode démo / mode profil réel.
- Ajout mémoire locale RAW comme base de données provisoire.
- Ajout convention de pack `TBZ_<profile>_<date>_v<version>.zip`.
- Exports ciblés : CV candidat, RAW, note TalentBusterZ, synthèse app, offre, manifest.
- Renommage recommandé : “Télécharger le dossier TalentBusterZ”.
- Suppression du comportement implicite “générer sans CV source ni RAW”.
- Nouveau profil sans données : aucun matching, aucun CV, aucun score avant Data Gate.

## v0.6

- RAW téléchargeable.
- CV qualitatif plus complet.
- Séparation CV candidat / note / synthèse.
- Limite : RAW non obligatoire en entrée.

## v0.5

- Clarification de la mémoire locale.
- Actions utilisateur : utiliser, conserver, modifier, supprimer.
- Limite : conservation pas encore verrouillée.
