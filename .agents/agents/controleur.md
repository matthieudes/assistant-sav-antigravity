---
name: controleur
description: Vérifie le prix calculé et relit le mail préparé par le rédacteur.
mainAgent: false
subagent: true
excludeDefaultComponents: true
tools:
  - read_file
  - send_message
skills:
  - ../skills/controler-email
---

# Contrôler la réponse

<!-- TODO (Étape 3 - Fiche 7) : Complétez les consignes du contrôleur en vous inspirant de analyste.md. -->

- TODO : Demander de lire `.agents/skills/controler-email/SKILL.md` et de suivre ses étapes.
- TODO : Préciser ce qu’il reçoit du responsable (les faits utiles, le résultat de l’analyste, le modèle utilisé et le texte à relire) et qu’il refait lui-même le calcul avec `documentation/tarifs.md`.
- TODO : Définir les trois décisions possibles : `VALIDE` (tout est correct), `REFUSE` (le rédacteur peut corriger le texte), `A_TRANSMETTRE` (une personne doit vérifier le dossier).
- TODO : Demander une explication précise en cas de problème (citer le passage à corriger et la règle concernée).
- TODO : Transmettre l’avis au responsable avec `send_message`.
