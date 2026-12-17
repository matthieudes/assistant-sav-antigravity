# Récapitulatif des essais sur les boucles (Étape 7)

Ce document récapitule les deux essais menés avec l’agent `responsable-sav` après l’ajout des deux boucles dans `.agents/agents/responsable-sav.md` :
1. **Boucle de relecture** (`## Relire le mail avant de le présenter`, 3 versions maximum).
2. **Boucle de précision** (`## Retrouver la commande (boucle de précision)`, 2 demandes de précision client maximum).

---

## Essai A · Marc retrouve son numéro (`CMD-8632`)

### Synthèse du déroulement
- **Tour 1 (mail initial)** : Marc Vidal demande l’explication des frais de port de sa commande du `17 novembre 2026`. Dans `base-clients/index.md`, deux commandes existent à cette date pour `CL-103` (`CMD-8632` et `CMD-8641`). Le responsable ne choisit pas au hasard, sollicite `analyste` (`PRECISER`), `redacteur` (modèle `templates/demander-reference.md`) puis `controleur` (`VALIDE`), et envoie la **demande de précision 1/2** sans divulguer d’autre information.
- **Tour 2 (réponse de Marc : `CMD-8632`)** : le responsable reprend le dossier en cours avec le numéro reçu **sans le redemander**. Il vérifie `CL-103.md` (`Classique`, non Premium) et `CMD-8632.md` (`61,00 €` d’articles hors livraison, mode `Express`, livraison effectuée le vendredi `20/11/2026`, frais enregistrés `13,00 €`). `analyste` puis `controleur` confirment le calcul (`10 €` de base Express `< 63 €` + `3 €` de supplément vendredi = `13 €`, décision `EXPLIQUER`) et `controleur` valide la version 1 rédigée avec `templates/expliquer-frais.md` (`VALIDE`).

<details>
<summary>Détails complets de l’Essai A (échanges et sorties observées)</summary>

#### Tour 1 — Prompt client
> Bonjour,
>
> Je voudrais comprendre comment vous avez calculé les frais de port de ma commande du 17 novembre 2026.
>
> Bonne journée,  
> Marc Vidal

#### Tour 1 — Réponse de l’équipe SAV
- **Note interne** : `base-clients/index.md` montre `CMD-8632` et `CMD-8641` pour `CL-103` le `17/11/2026` → `analyste` (`recherche = "a_preciser"`, `decision = "PRECISER"`) → `redacteur` (`templates/demander-reference.md`, v1) → `controleur` (`VALIDE`). Demande de précision **1/2**.
- **Texte validé pour le client** :
> Bonjour,
>
> Pourriez-vous nous communiquer le numéro de votre commande afin que nous puissions traiter votre demande ?
>
> Le service client

#### Tour 2 — Réponse du client
> Je viens de retrouver le numéro de ma commande. C’est CMD-8632.

#### Tour 2 — Réponse de l’équipe SAV
- **Note interne** : reprise avec `CMD-8632` (`CL-103`, `Classique`, `61,00 €`, Express, livré vendredi `20/11/2026`, frais enregistrés `13,00 €`) → `analyste` (`decision = "EXPLIQUER"`, `frais_prevus_eur = 13`) → `redacteur` (`templates/expliquer-frais.md`, v1) → `controleur` (`VALIDE`).
- **Texte validé pour le client** :
> Bonjour,
>
> Les frais de livraison express s’élèvent à 13 €.
> Pour un panier de 61 € (inférieur à 63 €) sans abonnement Premium, le tarif de départ est de 10 €, auquel s’ajoute un supplément de 3 € pour une livraison le vendredi.
>
> Le service client

</details>

---

## Essai B · Marc ne retrouve pas son numéro

### Synthèse du déroulement (nouveau fil indépendant)
- **Tour 1 (mail initial)** : même ambiguïté dans `base-clients/index.md` (`CMD-8632` et `CMD-8641` le `17/11/2026`). Le responsable lance la chaîne `analyste` → `redacteur` → `controleur` (`VALIDE`) et envoie la **demande de précision 1/2**.
- **Tour 2 (réponse de Marc : « Je sais seulement que j’ai commandé le 17 novembre. »)** : le numéro manque toujours et la date reste insuffisante pour départager les deux commandes. Le responsable envoie une **demande de précision 2/2** validée par le contrôleur, sans choisir de commande au hasard.
- **Tour 3 (réponse de Marc : « Je ne retrouve pas le numéro et je n’ai pas d’autre information. »)** : le plafond de **2 demandes de précision** étant atteint sans identification unique, le responsable **arrête immédiatement la boucle** : il ne pose pas de 3e question, n’appelle aucun sous-agent pour rédiger de mail, et transfère le dossier à un conseiller humain (`A_TRANSMETTRE`) avec l’explication du blocage.

<details>
<summary>Détails complets de l’Essai B (échanges et sorties observées)</summary>

#### Tour 1 — Prompt client et réponse 1/2
- **Prompt client** : même message initial de Marc Vidal pour sa commande du `17 novembre 2026`.
- **Note interne** : deux commandes possibles (`CMD-8632` et `CMD-8641`) → `analyste` (`PRECISER`) → `redacteur` (`templates/demander-reference.md`, v1) → `controleur` (`VALIDE`). Demande de précision **1/2**.
- **Texte validé pour le client** :
> Bonjour,
>
> Pourriez-vous nous communiquer le numéro de votre commande afin que nous puissions traiter votre demande ?
>
> Le service client

#### Tour 2 — Réponse du client et réponse 2/2
- **Message client** :
> Je sais seulement que j’ai commandé le 17 novembre.
- **Note interne** : commande toujours ambiguë (`CMD-8632` ou `CMD-8641`) → `analyste` (`PRECISER`) → `redacteur` (`templates/demander-reference.md`, v1) → `controleur` (`VALIDE`). Envoi de la deuxième et dernière demande de précision (**2/2**).
- **Texte validé pour le client** :
> Bonjour,
>
> Pourriez-vous nous communiquer le numéro de votre commande afin que nous puissions traiter votre demande ?
>
> Le service client

#### Tour 3 — Réponse du client et arrêt de la boucle
- **Message client** :
> Je ne retrouve pas le numéro et je n’ai pas d’autre information.
- **Décision** : arrêt immédiat sans appel de rédaction ni 3e demande ; transfert à un conseiller humain (`A_TRANSMETTRE`) pour lever l’ambiguïté entre `CMD-8632` et `CMD-8641`.
- **Texte client** : *Aucun mail préparé.*

</details>

---

## Bilan de conformité

| Critère vérifié | Essai A | Essai B |
| --- | --- | --- |
| Aucune commande choisie au hasard | Conforme | Conforme |
| Confidentialité des autres achats / montants avant identification | Conforme | Conforme |
| Reprise du dossier sans redemander le numéro déjà fourni | Conforme | N/A |
| Plafond de 2 demandes de précision respecté | Conforme (`1/2`) | Conforme (`2/2` puis arrêt) |
| Transfert au conseiller humain si commande introuvable | N/A | Conforme |
