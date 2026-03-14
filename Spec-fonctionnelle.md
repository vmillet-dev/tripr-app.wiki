# Spécification Fonctionnelle — Tripr (MVP)

## 1. Vision produit
L'application permet à un groupe d'amis d'organiser un voyage collectif sans friction. Elle agrège des annonces de location depuis des sources externes (Airbnb, LeBonCoin pour le MVP), les filtre selon les besoins consolidés du groupe, et facilite la prise de décision collective via un système de vote par tier list. L'app ne gère pas les conflits humains — elle fournit un outil clair pour que le groupe décide ensemble.
 
---
 
## 2. Principes Techniques Structurants
 
- **Stateless sur les annonces** : L'application ne stocke jamais le contenu des annonces (photos, textes, prix). Elle appelle les APIs sources à la volée selon les critères courants du groupe. Seuls les **identifiants des annonces sélectionnées** (shortlistées) sont persistés en base.
- **Recalcul dynamique** : Dès qu'un critère change (nouveau membre, modification de disponibilité, départ d'un membre), les critères consolidés sont recalculés et un nouvel appel API est déclenché pour rafraîchir les annonces compatibles.
- **Sources MVP** : Airbnb et LeBonCoin. L'intégration des sources est découplée et extensible.
- **Annonces indisponibles** : Si une annonce shortlistée n'est plus retournée par l'API source, elle reste visible avec un badge d'état explicite (ex. : *Indisponible*, *Hors budget*). Elle n'est pas retirée silencieusement.
 
---
 
## 3. Authentification & Comptes
 
- Création de compte par **email + mot de passe**.
- Un compte est requis pour créer un voyage ou y participer de façon persistante.
- L'accès par **lien de partage** permet de rejoindre un voyage sans compte préalable, mais le compte doit être créé ou connecté au moment de rejoindre pour que les données soient rattachées à l'utilisateur.
- Le mode Explorer est accessible sans compte (lecture seule).
 
---
 
## 4. Mode Explorer
 
### 4.1 Objectif
Permettre à un utilisateur de consulter des annonces de location agrégées depuis plusieurs sources, selon des critères qu'il renseigne manuellement. C'est un mode de découverte individuel, sans logique collective.
 
### 4.2 Critères de recherche (saisis manuellement)
- Localisation (ville ou région, champ libre avec autocomplete)
- Dates de séjour (date d'arrivée / date de départ)
- Nombre de personnes
- Budget total maximum
 
### 4.3 Affichage des résultats
Les résultats s'affichent sous forme de **cartes**. Chaque carte contient :
- Photo principale de l'annonce
- Titre
- Localisation
- Prix total pour le séjour
- Source (icône ou label Airbnb / LeBonCoin)
- Deux actions : **Voir l'annonce** (lien vers le site source) et **Ajouter aux favoris**
 
Les favoris sont liés au compte de l'utilisateur. Ils ne sont pas partagés dans le contexte du mode Explorer (ils peuvent servir d'inspiration personnelle).
 
---
 
## 5. Mode Voyage
 
C'est le cœur de l'application. Un membre crée un voyage, invite d'autres membres, chacun renseigne ses préférences, et le groupe vote collectivement sur des annonces compatibles.
 
### 5.1 Cycle de vie d'un voyage
 
Un voyage n'a pas d'étapes bloquantes. Il existe selon un état fluide avec deux statuts simples visibles par tous les membres :
 
| Statut | Déclencheur |
|---|---|
| **En cours** | Dès la création du voyage |
| **Terminé** | L'organisateur clôture manuellement le voyage |
 
À tout moment, les critères peuvent évoluer (nouveau membre, membre qui quitte, modification de disponibilités) et les annonces compatibles se mettent à jour. Le vote peut commencer avant que tous les membres aient répondu.
 
---
 
### 5.2 Création d'un voyage
 
L'organisateur renseigne :
- **Titre** du voyage (obligatoire)
- **Description** libre (optionnelle)
- **Nombre de personnes attendu** (indicatif, peut évoluer)
- **Mode budget** :
  - *Pot commun* : les budgets individuels sont additionnés pour obtenir le budget total
  - *Budget plancher* : le budget le plus bas parmi les membres définit le budget maximum applicable
- **Anonymisation des budgets** : l'organisateur peut masquer les budgets individuels aux autres membres. Dans tous les cas, le **budget total ou le budget plancher** est toujours visible par tous.
 
---
 
### 5.3 Invitation des membres
 
Deux méthodes d'invitation :
1. **Invitation par compte** : l'organisateur recherche un utilisateur ayant déjà un compte et l'ajoute directement.
2. **Lien de partage** : l'organisateur génère un lien unique. Toute personne possédant ce lien peut rejoindre le voyage après connexion ou création de compte.
 
---
 
### 5.4 Questionnaire membre (onboarding du voyage)
 
Lorsqu'un membre rejoint un voyage, il répond à un questionnaire court et sequentiel, conçu pour ne pas perdre son attention. Les questions sont posées une par une, avec des interactions simples.
 
| Question | Format |
|---|---|
| Quel est ton budget maximum pour ce séjour ? | Curseur ou champ numérique avec devise |
| Quelle destination te vient en tête en premier ? | Champ texte libre avec autocomplete géographique (ville ou région) |
| Quand es-tu disponible ? | Sélecteur de plages de disponibilité sur calendrier mensuel (plusieurs plages possibles) |
 
**Règles :**
- Le questionnaire peut être modifié après coup par le membre.
- Chaque modification déclenche un recalcul des critères consolidés et un rafraîchissement des annonces compatibles.
 
---
 
### 5.5 Calcul des critères consolidés
 
Les critères consolidés sont calculés automatiquement à partir des réponses de tous les membres actifs du voyage.
 
| Critère | Logique de consolidation |
|---|---|
| **Budget** | Somme des budgets (pot commun) OU minimum des budgets (budget plancher), selon le mode choisi par l'organisateur |
| **Destinations** | Toutes les destinations citées sont prises en compte. L'app n'en exclut aucune : l'objectif est de proposer un maximum d'annonces potentiellement surprenantes |
| **Dates** | L'organisateur visualise les disponibilités de chacun et choisit manuellement une plage de dates. Il peut accepter un décalage ou une période partielle |
| **Nombre de personnes** | Nombre de membres actifs du voyage |
 
**L'organisateur est seul décisionnaire sur les dates.** L'app affiche les disponibilités de chaque membre (sous forme de calendrier agrégé lisible), mais n'impose pas de dates automatiquement. L'organisateur choisit, en connaissance de cause, les dates qui conviennent le mieux au groupe.
 
---
 
### 5.6 Annonces compatibles
 
#### Déclenchement
Les annonces compatibles sont appelées automatiquement à chaque mise à jour des critères consolidés (nouveau membre, modification des réponses, départ d'un membre, changement de dates par l'organisateur).
 
#### Affichage
Les annonces s'affichent sous forme de **cartes**, similaires au mode Explorer :
- Photo principale
- Titre
- Localisation
- Prix total
- Source
- Deux actions : **Voir l'annonce** (lien source) et **Sélectionner** (passer en annonces intéressantes)
 
#### Qui peut sélectionner une annonce ?
Tous les membres du voyage peuvent sélectionner une annonce pour la passer en "intéressantes".
 
#### Gestion des annonces indisponibles
Si une annonce sélectionnée n'est plus retournée par l'API source, elle reste affichée dans la section "intéressantes" avec un badge d'état :
- **Indisponible** : l'annonce n'existe plus ou n'est plus accessible
- **Hors budget** : l'annonce existe mais dépasse le budget consolidé actuel
- **Dates incompatibles** : l'annonce n'est plus disponible sur la plage choisie
 
L'organisateur est notifié (badge ou indicateur visuel) lorsqu'une annonce shortlistée change d'état.
 
---
 
### 5.7 Annonces intéressantes & Système de vote
 
#### Section "Intéressantes"
Les annonces sélectionnées par les membres sont regroupées dans une section dédiée. C'est ici que le vote a lieu.
 
Chaque annonce est affichée sous forme de **carte accordéon** :
- En état fermé : photo, titre, prix, localisation, source, badge d'état si pertinent, note moyenne actuelle
- En état ouvert : détail complet récupéré depuis la source + zone de commentaires
 
#### Tier list de vote (1 à 5)
Chaque membre attribue une note de 1 à 5 à chaque annonce intéressante, selon une interface de **tier list visuelle** :
 
| Tier | Label | Signification |
|---|---|---|
| 5 | ⭐⭐⭐⭐⭐ | Coup de cœur |
| 4 | ⭐⭐⭐⭐ | J'aime bien |
| 3 | ⭐⭐⭐ | Pourquoi pas |
| 2 | ⭐⭐ | Pas convaincu |
| 1 | ⭐ | Non |
 
**Règles du vote :**
- Le vote est **personnel** : chaque membre vote indépendamment.
- Les votes sont **visibles en temps réel** (note moyenne visible par tous après au moins un vote).
- Un membre peut modifier son vote à tout moment tant que le voyage est *En cours*.
- Un membre n'est pas obligé de noter toutes les annonces.
 
#### Commentaires sur une annonce
Dans l'accordéon d'une annonce intéressante, chaque membre peut laisser un **commentaire texte libre** pour donner son avis. Ce n'est pas une messagerie : il n'y a pas de réponses imbriquées, pas de mentions, pas de temps réel. C'est un espace d'avis asynchrone, visible par tous les membres.
 
---
 
### 5.8 Podium — Résultats de la tier list
 
Une section dédiée affiche les **3 annonces les mieux notées** selon la moyenne des votes du groupe, sous forme de podium visuel (1ère, 2ème, 3ème place).
 
- Le podium est visible en temps réel dès qu'un vote est posé.
- En cas d'égalité, l'annonce ayant été sélectionnée en premier est prioritaire (order de sélection).
- Les annonces avec un badge *Indisponible* ou *Hors budget* restent dans le podium avec leur badge visible, afin de ne pas altérer silencieusement les résultats.
 
---
 
### 5.9 Départ d'un membre
 
Un membre peut quitter un voyage à tout moment. Les conséquences sont :
- Ses réponses au questionnaire sont retirées du calcul.
- Les critères consolidés sont recalculés.
- Les annonces compatibles sont rafraîchies.
- Ses votes et commentaires sur les annonces intéressantes sont **supprimés**.
- La moyenne des votes sur les annonces est recalculée en conséquence.
 
L'organisateur ne peut pas quitter son propre voyage. Il peut le clôturer (statut *Terminé*) ou transférer le rôle d'organisateur à un autre membre (hors scope MVP, à préciser en V2).
 
---
 
## 6. Récapitulatif des Rôles
 
| Action | Membre | Organisateur |
|---|---|---|
| Répondre au questionnaire | ✅ | ✅ |
| Modifier ses réponses | ✅ | ✅ |
| Consulter les annonces compatibles | ✅ | ✅ |
| Sélectionner une annonce | ✅ | ✅ |
| Voter sur une annonce | ✅ | ✅ |
| Commenter une annonce | ✅ | ✅ |
| Quitter le voyage | ✅ | ❌ |
| Inviter des membres | ❌ | ✅ |
| Générer le lien de partage | ❌ | ✅ |
| Choisir les dates finales | ❌ | ✅ |
| Configurer le mode budget | ❌ | ✅ |
| Activer l'anonymisation des budgets | ❌ | ✅ |
| Clôturer le voyage | ❌ | ✅ |
 
---
 
## 7. Notifications (MVP)
 
Indicateurs visuels uniquement (badges) — pas d'email, pas de push pour le MVP.
 
| Événement | Destinataire |
|---|---|
| Nouveau membre a rejoint | Organisateur |
| Un membre a répondu au questionnaire | Organisateur |
| Un membre a quitté le voyage | Organisateur |
| Une annonce shortlistée change d'état (indisponible, hors budget) | Organisateur |
| Nouvelle annonce sélectionnée | Tous les membres |
| Nouveau vote posé | Indicateur sur le podium (mise à jour temps réel) |
 
---
 
## 8. Hors Scope MVP
 
Les éléments suivants sont explicitement exclus du MVP pour rester focalisé :
 
- Messagerie ou chat global entre membres
- Gestion des paiements ou du pot commun financier réel
- Notifications email ou push
- Application mobile native
- Transfert du rôle d'organisateur
- Historique des versions de critères
- Export PDF ou partage du podium
- Support de sources d'annonces autres qu'Airbnb et LeBonCoin
 
---
 
## 9. Glossaire
 
| Terme | Définition |
|---|---|
| **Voyage** | Projet de voyage collectif créé par un organisateur |
| **Organisateur** | Membre créateur du voyage, avec des droits de configuration étendus |
| **Membre** | Utilisateur ayant rejoint un voyage |
| **Critères consolidés** | Agrégation des préférences de tous les membres actifs (budget, dates, destinations, nombre de personnes) |
| **Annonces compatibles** | Annonces retournées par les APIs sources selon les critères consolidés courants |
| **Annonces intéressantes** | Annonces sélectionnées par au moins un membre pour être soumises au vote |
| **Tier list** | Système de notation personnelle de 1 à 5 sur les annonces intéressantes |
| **Podium** | Affichage des 3 annonces les mieux notées par le groupe |
| **Budget plancher** | Mode où le budget de l'annonce ne peut pas dépasser le budget du membre le moins aisé |
| **Pot commun** | Mode où les budgets de tous les membres sont additionnés pour définir le budget total disponible |