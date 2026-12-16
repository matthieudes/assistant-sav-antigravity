---
name: analyser-email
description: Calcule les frais de livraison d’une commande.
---

# Vérifier le prix

1. Vérifie que le responsable a retrouvé la bonne commande.
   Si recherche vaut a_preciser, demande le numéro de commande. Ne calcule rien.
2. Relève la formule du client, le prix des articles et le mode de livraison.
   Vérifie le jour où le colis est arrivé.
3. Lis documentation/tarifs.md. Si le client est Premium, applique la règle P.
   Sinon, applique la règle S ou E, puis vérifie la règle V.
4. Compare ton résultat avec le bon de commande et le montant cité dans le mail, s’il existe.
   Si les montants diffèrent, note les prix connus et la différence.
5. Dans motif, indique les règles utilisées, le prix de départ, le supplément et le total.
   Si un document indispensable manque ou si les prix se contredisent, choisis A_TRANSMETTRE.
