---
name: controler-email
description: Refait le calcul des frais et vérifie la conformité du mail rédigé.
---

# Contrôler la réponse

1. Retrouve les faits transmis par le responsable :
   - Si la commande est inconnue (`PRECISER`), vérifie que le mail demande uniquement le numéro de commande, sans révéler de prix, de référence possible ni d’autre achat.

2. Pour une commande identifiée, refais le calcul depuis `documentation/tarifs.md` :
   - Vérifie la formule (Premium ou Classique), le montant des articles hors frais de port, le mode de livraison et le jour de livraison.
   - Compare ton résultat au bon de commande (`frais_enregistres_eur`) et au montant cité par le client (`frais_declares_eur`), s’il en donne un.

3. Relis le mail rédigé :
   - Vérifie que le modèle choisi correspond à la situation (`demander-reference.md`, `expliquer-frais.md` ou `port-offert.md`).
   - Vérifie l’exactitude des informations ajoutées, la signature « Le service client », le vouvoiement, la longueur (< 100 mots), la discrétion du message (aucun nom de fichier ni promesse non autorisée) et l’absence de toute variable `{{...}}` restante.

4. Rends un avis utile et précis au responsable :
   - `VALIDE` : le calcul concorde avec la grille, le bon de commande et le mail est entièrement conforme.
   - `REFUSE` : le calcul est juste mais le texte comporte une erreur corrigeable par le rédacteur ; cite le passage exact à corriger et la règle concernée (par exemple : « Il manque la signature Le service client. ») sans réécrire le mail à sa place.
   - `A_TRANSMETTRE` : les montants diffèrent ou une information indispensable contredit les faits ; précise au responsable l’écart constaté et ce qu’un conseiller doit vérifier.
