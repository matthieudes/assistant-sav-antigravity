---
name: rediger-email
description: Choisit le bon modèle et rédige la réponse au client.
---

# Rédiger le mail client

<!-- TODO (Étape 4 - Fiche 10) : Décrivez les étapes que le rédacteur doit suivre. -->

1. TODO — Choisir le fichier dans `templates/` :
   - `templates/demander-reference.md` si le numéro de commande manque ou doit être précisé.
   - `templates/expliquer-frais.md` si les frais vérifiés dépassent 0 €.
   - `templates/port-offert.md` si les frais vérifiés sont de 0 €.
   - Si la décision est `A_TRANSMETTRE`, s’arrêter.
2. TODO — Compléter les variables entre doubles accolades (`{{...}}`) avec les renseignements de la fiche de l’analyste (attention : `€` est déjà écrit dans `expliquer-frais.md`).
3. TODO — Relire le mail : vérifier la signature (« Le service client »), le vouvoiement, la longueur (< 100 mots), et retirer tout nom de fichier ou promesse non autorisée.
4. TODO — Corriger le passage signalé si le contrôleur refuse le texte, puis renvoyer la nouvelle version.
