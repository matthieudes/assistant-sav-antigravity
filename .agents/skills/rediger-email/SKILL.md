---
name: rediger-email
description: Choisit le bon modèle et rédige la réponse au client.
---

# Rédiger le mail client

1. Vérifie d’abord la `decision` dans la fiche de l’analyste :
   - Si `decision` vaut `A_TRANSMETTRE`, arrête-toi sans rédiger de mail.
   - Si `decision` vaut `PRECISER`, ouvre `templates/demander-reference.md`.
   - Si `decision` vaut `EXPLIQUER` et que `frais_prevus_eur` dépasse 0, ouvre `templates/expliquer-frais.md`.
   - Si `decision` vaut `EXPLIQUER` et que `frais_prevus_eur` vaut 0, ouvre `templates/port-offert.md`.

2. Complète toutes les variables entre doubles accolades du modèle choisi :
   - Dans `templates/demander-reference.md` : remplace `{{renseignement}}` par « le numéro de votre commande ».
   - Dans `templates/expliquer-frais.md` : remplace `{{mode}}` par `standard` ou `express`, `{{montant}}` par le montant en nombre (le signe `€` est déjà présent dans le modèle), et `{{explication}}` par une phrase courte expliquant la règle appliquée d’après `motif`.
   - Dans `templates/port-offert.md` : remplace `{{mode}}` par `standard` ou `express`, et `{{motif_gratuite}}` par la raison de la gratuité d’après `motif` (abonnement Premium ou montant des achats).

3. Relis le mail avant de l’envoyer au responsable :
   - Vérifie qu’il ne reste aucune variable `{{...}}`.
   - Vérifie le ton (vouvoiement en français, langue du client), la longueur (moins de 100 mots) et la signature « Le service client ».
   - Retire tout nom de fichier, référence interne, nom de client ou promesse que le magasin n’a pas autorisée.
   - Note le nom du modèle utilisé dans une note séparée.

4. Si le contrôleur signale une erreur, corrige uniquement le passage indiqué en conservant le prix déjà vérifié, puis renvoie la nouvelle version au responsable pour relecture.
