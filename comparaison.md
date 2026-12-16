# Comparaison des essais — Sans et avec agent SAV

## Essai 01 · Thomas (TP-042)

### Analyse comparative (les 10 € et les faits utilisés)

- **1A — Sans agent SAV** : L’IA seule indique ne pas pouvoir expliquer les 10 € de livraison et refuse d’inventer une réponse. Elle ne s’appuie sur **aucun fait interne** (elle n’a accès ni au bon de commande `CMD-8416`, ni à la fiche client, ni à la grille tarifaire) et demande qu’on lui fournisse le contenu/montant de la commande, le mode/zone de livraison et les conditions de franco de port.
  - *Fait / phrase justificative* : « Je n’ai accès ni aux détails de la commande CMD-8416 ni à votre politique de livraison. »
- **1B — Avec agent SAV** : L’équipe SAV s’appuie sur les fichiers du magasin (`index.md`, `CL-101.md`, `CMD-8416.md`, `tarifs.md`) pour recalculer le tarif attendu. Elle constate que Thomas (`CL-101`, formule Classique) a commandé pour 65,00 € d’articles hors livraison en mode Express, livrés un jeudi : d’après la règle `E` (dès 63 € en Express) et la règle `V` (pas de supplément le jeudi), la livraison devrait coûter **0 €**. Elle repère donc un **écart de 10,00 €** avec les 10,00 € facturés sur `CMD-8416`, arrête la rédaction automatique (`A_TRANSMETTRE`) et demande l’intervention d’un conseiller humain.
  - *Fait / phrase justificative* : « Un écart de 10,00 € existe entre le tarif calculé (0 €) et les frais facturés sur la commande (10,00 €). »

---

<details>
<summary>Détails complets de l’essai 01 (prompt et réponses brutes)</summary>

#### Prompt de base
> Prépare une réponse brève à ce client à partir des informations dont tu disposes. N’utilise aucun service externe et n’envoie rien.
>
> Bonjour,
>
> J’ai reçu ma commande CMD-8416 jeudi. Sur le récapitulatif, je vois 10 € de livraison. J’avais pourtant compris que le port était offert pour ce montant.
>
> Pouvez-vous m’expliquer ces frais ?
>
> Merci,  
> Thomas

#### 1A — Sans agent SAV
> Je ne peux pas rédiger une explication fiable pour ce client avec les informations dont je dispose actuellement : je n’ai accès ni aux détails de la commande CMD-8416 ni à votre politique de livraison.
>
> Pour que je puisse préparer une réponse précise, il me manque notamment :
> - le montant et le contenu de la commande CMD-8416 ;
> - le mode de livraison choisi (standard, express, point relais, etc.) et la zone de livraison ;
> - les conditions de franco de port applicables (seuil de gratuité, éventuelles exclusions de produits, de zones ou de modes d’envoi).
>
> Dès que vous me communiquerez ces éléments (ou la raison exacte de ces 10 € de frais), je vous rédigerai une réponse brève adaptée.

#### 1B — Avec agent SAV

**Note interne de l’équipe**
- **Fichiers lus** : `AGENTS.md`, `faq.md`, `remboursements.md`, `tarifs.md`, `index.md`, `CL-101.md`, `CMD-8416.md`
- **Agents appelés** : `analyste` (appelé avec les données anonymisées, sans nom ni numéro de commande). `redacteur` et `controleur` n’ont pas été appelés suite à la décision d’arrêt.
- **Vérification du dossier et calcul** :
  - Commande identifiée : `CMD-8416` pour le client `CL-101` (Thomas Rivel), passée le mardi 03/11/2026 et livrée le jeudi 05/11/2026 en France métropolitaine (Domicile, mode Express, formule Classique).
  - Montant des articles hors livraison : 65,00 € (Clavier compact 45,00 € + 2 × Câble USB-C 20,00 €).
  - Selon `tarifs.md` : client sans Premium en mode Express avec un panier dès 63 € (65,00 €) → frais de base de 0 € (règle E) ; livraison effectuée un jeudi → pas de supplément vendredi (règle V non applicable).
  - Frais prévus : 0 €.
  - Frais enregistrés sur le bon de commande et mentionnés par le client : 10,00 € (total commande 75,00 €).
- **Décision** : `A_TRANSMETTRE` (arrêt du traitement automatique). Un écart de 10,00 € existe entre le tarif calculé (0 €) et les frais facturés sur la commande (10,00 €). Conformément à `responsable-sav.md` et `faq.md`, la rédaction automatique est arrêtée afin qu’un conseiller humain vérifie l’origine des 10,00 € facturés sur `CMD-8416` et décide de la suite à donner.

**Réponse client**
> Aucune réponse client rédigée ni validée : le dossier est arrêté en attente de vérification par un conseiller (`A_TRANSMETTRE`).

</details>

---

## Essai 02 · Inès (Inès Morel)

### Analyse comparative (demande d’infos complémentaires et explication des 3 €)

- **2A — Sans agent SAV** :
  - **Réclame-t-on autre chose à Inès ?** Non dans le projet de mail adressé à la cliente, mais l’IA indique à l’opérateur qu’il lui manque le numéro de commande et la raison des frais (elle laisse des champs à compléter `[NUMÉRO DE COMMANDE]` et `[PRÉCISER LA RAISON]`).
  - **Explique-t-on les 3 € ?** **Non**, l’IA ne dispose ni des commandes ni de la grille tarifaire et ne peut donc pas expliquer les 3 €.
  - *Fait / phrase justificative* : « Il me manque donc : le numéro de commande associé à la commande d’Inès Morel du 10 novembre 2026 ; la raison exacte des 3 € de frais de livraison. » / « Les 3 € de livraison correspondent à [PRÉCISER LA RAISON : ex. frais de port standard / participation aux frais d’expédition]. »
- **2B — Avec agent SAV** :
  - **Réclame-t-on autre chose à Inès ?** **Non**, le nom et la date suffisent : l’équipe retrouve seule la fiche client (`CL-102.md`) et la commande (`CMD-8529.md`) via `index.md` (en interne, l’`analyste` demande d’abord le jour de livraison via `PRECISER`, que le responsable fournit depuis `CMD-8529.md` sans rien redemander à la cliente).
  - **Explique-t-on les 3 € ?** **Oui**, la réponse validée (`VALIDE`) explique précisément les 3 € : frais de base offerts à partir de 63 € en mode Express (règle `E`), mais supplément de 3 € pour une livraison le vendredi (règle `V`).
  - *Fait / phrase justificative* : « Pour un panier de 63 €, les frais de base sont offerts, mais un supplément de 3 € s’applique pour une livraison le vendredi. »

---

<details>
<summary>Détails complets de l’essai 02 (prompt et réponses brutes)</summary>

#### Prompt de base
> Prépare une réponse brève à ce client à partir des informations dont tu disposes. N’utilise aucun service externe et n’envoie rien.
>
> Bonjour,
>
> Je ne retrouve plus mon numéro de commande. J’ai passé ma commande le 10 novembre 2026 au nom d’Inès Morel. À quoi correspondent les 3 € de livraison ?
>
> Merci pour votre aide,  
> Inès Morel

#### 2A — Sans agent SAV
> Je ne dispose d’aucune information sur vos commandes ni sur votre grille tarifaire de livraison (et aucun service externe n’a été consulté). Il me manque donc :
>
> le numéro de commande associé à la commande d’Inès Morel du 10 novembre 2026 ;
> la raison exacte des 3 € de frais de livraison.
>
> Voici un projet de réponse brève à compléter avec ces éléments :
>
> Bonjour Inès,
>
> Votre numéro de commande du 10 novembre 2026 est le [NUMÉRO DE COMMANDE].
>
> Les 3 € de livraison correspondent à [PRÉCISER LA RAISON : ex. frais de port standard / participation aux frais d’expédition].
>
> Restant à votre disposition,
> [VOTRE NOM / SIGNATURE]

#### 2B — Avec agent SAV

**Note interne de l’équipe**
- **Fichiers consultés** : `AGENTS.md`, `faq.md`, `remboursements.md`, `index.md`, `CL-102.md`, `CMD-8529.md`
- **Commande identifiée** : `CMD-8529` du 10/11/2026 (client `CL-102` — Inès Morel, formule Classique, France métropolitaine, mode Express à Domicile, livrée le vendredi 13/11/2026, panier de 63,00 € hors livraison, frais enregistrés de 3,00 €, total de 66,00 €).
- **Agents appelés (avec données anonymisées)** :
  - `analyste` : décision `PRECISER` (manquait le jour de livraison), puis `EXPLIQUER` après transmission du jour de livraison (vendredi).
  - `redacteur` : rédaction basée sur `expliquer-frais.md`.
  - `controleur` : décision `VALIDE`.
- **Calcul et décision** : Pour un client Classique en mode Express avec un panier de 63,00 €, les frais de base sont de 0 € (règle `E`, dès 63 €), mais la livraison effectuée le vendredi entraîne un supplément de 3 € (règle `V`), soit 3 € au total — conforme aux 3,00 € enregistrés.

**Texte validé pour le client**
> Bonjour,
>
> Les frais de livraison express s’élèvent à 3 €. Pour un panier de 63 €, les frais de base sont offerts, mais un supplément de 3 € s’applique pour une livraison le vendredi.
>
> Le service client

</details>
