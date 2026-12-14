# Contrats d'interface

Un fichier par frontière entre composants : `<producteur>-<consommateur>.md`
(ex. `api-generation-video.md`, `webhook-paiement.md`).

Chaque contrat précise : endpoints ou événements, formats d'entrée/sortie (exemples JSON), erreurs, version.
Modifier un contrat existant = ADR + accord des deux humains (voir AGENTS.md §5).
