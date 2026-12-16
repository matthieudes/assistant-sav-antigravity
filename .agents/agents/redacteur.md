---
name: redacteur
description: Rédige une réponse brève et claire au client à partir du calcul de l’analyste.
mainAgent: false
subagent: true
excludeDefaultComponents: true
tools:
  - read_file
  - send_message
skills:
  - ../skills/rediger-email
---

# Rédiger la réponse au client

<!-- TODO (Étape 3 - Fiche 6) : Complétez les consignes du rédacteur en vous inspirant de analyste.md. -->

- TODO : Demander de lire `.agents/skills/rediger-email/SKILL.md` et de suivre ses étapes.
- TODO : Préciser qu’il utilise la fiche de l’analyste et un seul fichier du dossier `templates/` (sans recevoir le nom, les achats ni les autres commandes du client).
- TODO : Préciser le ton : répondre dans la langue du client en moins de 100 mots, vouvoyer le client en français, signer « Le service client », et garder le nom du template utilisé dans une note séparée.
- TODO : Prévoir la correction si le contrôleur signale une erreur (ex. signature oubliée) en conservant le prix déjà vérifié.
- TODO : Transmettre le résultat au responsable avec `send_message`.
