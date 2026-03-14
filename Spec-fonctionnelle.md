# Spécification Fonctionnelle — Tripr (MVP)

## 1. Vision produit

L'application permet à un groupe d'amis d'organiser un voyage collectif sans friction. Elle agrège des annonces de location depuis des sources externes (Airbnb, LeBonCoin pour le MVP), les filtre selon les besoins consolidés du groupe, et facilite la prise de décision collective via un système de vote par tier list. L'app ne gère pas les conflits humains — elle fournit un outil clair pour que le groupe décide ensemble.
 
---
 
## 2. Principes Techniques Structurants
 
- **Stateless sur les annonces** : L'application ne stocke jamais le contenu des annonces (photos, textes, prix). Elle appelle les APIs sources à la volée selon les critères courants du groupe. Seuls les **identifiants des annonces sélectionnées** sont persistés en base.
- **Recalcul dynamique** : Dès qu'un critère change (nouveau membre, modification de disponibilité, départ d'un membre), les critères consolidés sont recalculés et un nouvel appel API est déclenché pour rafraîchir les annonces compatibles.
- **Sources MVP** : Airbnb et LeBonCoin. L'intégration des sources est découplée et extensible.
- **Annonces indisponibles** : Si une annonce shortlistée n'est plus retournée par l'API source, elle reste visible avec un badge d'état explicite (ex. : *Indisponible*, *Hors budget*, *Dates incompatibles*). Elle n'est jamais retirée silencieusement.
 
---
 
## 3. Authentification & Accès
 
- Authentification par **email + mot de passe**, sécurisée par **JWT avec refresh token**. Pas d'OAuth tiers dans le MVP.
- Trois niveaux d'accès sur un voyage :
 
| Niveau | Accès | Condition |
|---|---|---|
| **Visiteur read-only** | Consulte les critères consolidés, les annonces compatibles, les annonces sélectionnées et le podium (snapshot révélé). Ne peut pas voter, commenter, ni sélectionner. | Accès via lien d'invitation email sans compte connecté |
| **Membre** | Accès complet : questionnaire, sélection, vote, commentaires | Compte connecté + avoir rejoint le voyage |
| **Organisateur** | Tous les droits membre + configuration du voyage, révélation du podium, gestion des membres | Créateur du voyage |
 
Le mode read-only est un **avant-goût** : une invitation implicite à créer un compte ou se connecter pour participer. L'interface doit rendre ce passage à l'action évident (CTA visible).
 
Le mode Explorer est accessible sans compte, avec une limite à 3 annonces visibles (voir section 4).
 
---
 
## 4. Mode Explorer
 
### 4.1 Objectif
Permettre à un utilisateur de consulter des annonces de location agrégées depuis plusieurs sources, selon des critères qu'il renseigne manuellement. C'est un mode de découverte individuel, sans logique collective.
 
### 4.2 Critères de recherche (saisis manuellement)
- Localisation (ville ou région — champ libre avec autocomplete géographique)
- Dates de séjour (date d'arrivée / date de départ)
- Nombre de personnes
- Budget total maximum pour la **location** uniquement (le transport et les activités sont hors périmètre de l'app)
 
### 4.3 Affichage des résultats
Les résultats s'affichent sous forme de **cartes**. Chaque carte contient :
- Photo principale
- Titre
- Localisation
- Prix total pour le séjour
- Source (icône ou label Airbnb / LeBonCoin)
- Deux actions : **Voir l'annonce** (lien vers le site source) et **Ajouter aux favoris**
 
Les favoris sont liés au compte de l'utilisateur. Ils ne sont pas partagés dans le contexte du mode Explorer.
 
### 4.4 Limitation pour les visiteurs non connectés
 
Un visiteur non connecté ne voit que les **3 premières annonces** retournées par l'API. Le reste de la liste est remplacé par des **cartes fantômes générées côté front avec des données fictives** — pas de données réelles envoyées au client, même partiellement. Un utilisateur inspectant les requêtes réseau ne peut pas récupérer les annonces masquées.
 
Les cartes fantômes sont accompagnées d'un CTA invitant à créer un compte ou se connecter pour accéder à l'ensemble des résultats.
 
Cette limite s'applique uniquement au mode Explorer. Elle ne s'applique pas à la consultation d'un voyage en read-only (voir section 3).
 
---
 
## 5. Mode Voyage
 
### 5.1 Cycle de vie d'un voyage
 
Un voyage est fluide, sans étapes bloquantes. Deux statuts simples :
 
| Statut | Déclencheur |
|---|---|
| **En cours** | Dès la création du voyage |
| **Terminé** | L'organisateur clôture manuellement |
 
À tout moment : les critères évoluent, les annonces se rafraîchissent, les membres peuvent voter ou sélectionner de nouvelles annonces. Le podium ne se met à jour que sur action explicite de l'organisateur.
 
---
 
### 5.2 Création d'un voyage
 
L'organisateur renseigne :
- **Titre** (obligatoire)
- **Description** libre (optionnelle)
- **Nombre de personnes attendu** (indicatif)
- **Mode budget** :
  - *Pot commun* : somme des budgets individuels
  - *Budget plancher* : le budget le plus bas parmi les membres
- **Anonymisation des budgets individuels** : l'organisateur peut masquer les montants individuels aux autres membres. Le budget total consolidé (somme ou plancher selon le mode) reste toujours visible par tous les membres connectés.
 
---
 
### 5.3 Invitation des membres
 
L'organisateur invite via un **unique point d'entrée** : un champ de recherche par username ou email.
 
**Cas 1 — Utilisateur trouvé en base**
Si le compte existe, il est ajouté directement au voyage comme membre. Il reçoit une notification in-app à sa prochaine connexion.
 
**Cas 2 — Email inconnu en base**
Si l'email n'est pas trouvé, l'app propose d'envoyer une **invitation par email**. Le mail contient un lien unique rattaché au voyage. Ce lien :
- Est réutilisable (pas d'expiration) — la personne peut revenir plus tard
- Donne accès au voyage en **read-only** sans compte
- Invite explicitement à créer un compte pour devenir membre actif (vote, sélection, commentaires)
 
Dès que la personne crée son compte via ce lien, elle est automatiquement rattachée au voyage comme membre.
 
Il n'existe pas de lien de partage générique public. Tout accès au voyage passe soit par une invitation nominative (compte existant), soit par une invitation email (compte à créer).
 
---
 
### 5.4 Questionnaire membre
 
Déclenché à l'entrée dans un voyage (après connexion). Questions posées **une par une**, séquentiellement, pour maximiser la complétion.
 
| # | Question | Format UI |
|---|---|---|
| 1 | Quel est ton budget maximum pour la **location** ? *(Le transport et les activités ne sont pas pris en compte ici)* | Curseur avec valeur affichée en temps réel + bornes min/max adaptées au contexte |
| 2 | Quelle destination te vient en tête en premier ? | Champ texte libre avec autocomplete géographique (ville ou région) |
| 3 | Sur quelles périodes es-tu disponible ? | Sélecteur de fourchettes sur calendrier mensuel : l'utilisateur clique sur un début et une fin de période, peut ajouter plusieurs fourchettes, peut en supprimer. Interface minimaliste — pas de calendrier double-vue, une fourchette = deux clics. |
 
**Règles :**
- Le questionnaire peut être modifié à tout moment par le membre.
- Chaque modification déclenche un recalcul des critères consolidés et un rafraîchissement des annonces compatibles.
- Les réponses sont visibles par l'organisateur. Les budgets individuels peuvent être masqués selon le paramètre d'anonymisation.
 
---
 
### 5.5 Calcul des critères consolidés
 
| Critère | Logique |
|---|---|
| **Budget** | Somme (pot commun) ou minimum (budget plancher) des budgets de tous les membres actifs |
| **Destinations** | Union de toutes les destinations citées — aucun filtre, toutes sont prises en compte pour maximiser la diversité des annonces |
| **Dates** | Choix manuel de l'organisateur, éclairé par la vue des disponibilités agrégées (voir 5.6) |
| **Nombre de personnes** | Nombre de membres actifs du voyage |
 
**Périmètre du budget** : uniquement le coût de la location. Le transport et les activités sont explicitement hors scope et hors calcul.
 
---
 
### 5.6 Vue des disponibilités (organisateur)
 
L'organisateur dispose d'une vue dédiée des disponibilités du groupe, accessible depuis la configuration du voyage. Elle présente un **calendrier mensuel agrégé** indiquant, pour chaque jour, le nombre de membres disponibles — par exemple sous forme de teinte ou d'indicateur numérique. Cette vue est un outil d'aide à la décision, pas un algorithme de choix automatique.
 
L'organisateur choisit manuellement une plage de dates. Cette plage est ensuite utilisée dans les critères consolidés pour filtrer les annonces compatibles.
 
**Les disponibilités agrégées sont visibles par tous les membres connectés** (pas les visiteurs read-only), sous une forme synthétique (ex. : "8/10 membres disponibles sur cette période") pour ne pas surcharger l'interface. Le détail par membre est réservé à la vue organisateur.
 
---
 
### 5.7 Annonces compatibles
 
#### Déclenchement
Appel automatique à chaque mise à jour des critères consolidés. L'affichage se rafraîchit côté membre sans action requise.
 
#### Cartes d'annonce
Chaque carte affiche :
- Photo principale
- Titre
- Localisation
- Prix total pour le séjour
- Source
- Badge d'état si pertinent (*Indisponible*, *Hors budget*, *Dates incompatibles*)
- Action **Voir l'annonce** (lien source)
- Action **Sélectionner** (ajouter aux annonces intéressantes)
 
#### Qui sélectionne ?
Tous les membres connectés. Les visiteurs read-only ne peuvent pas sélectionner.
 
#### Limite de sélection
Chaque membre peut sélectionner **10 annonces maximum**. Lorsqu'il atteint cette limite, il doit **désélectionner une annonce existante** pour en ajouter une nouvelle. L'interface indique clairement le compteur (ex. : *7/10 annonces sélectionnées*).
 
---
 
### 5.8 Annonces intéressantes & Système de vote
 
#### Section "Intéressantes"
Regroupe toutes les annonces sélectionnées par les membres. Affichage en **cartes accordéon**.
 
**État fermé :**
- Photo, titre, prix, localisation, source
- Badge d'état si pertinent
- Indicateur de votes (affiché uniquement après la dernière révélation du podium par l'organisateur — voir 5.9)
 
**État ouvert :**
- Détail complet de l'annonce (récupéré depuis la source à la volée)
- Zone de commentaires
 
#### Tier list de vote (1 à 5)
Chaque membre place chaque annonce dans un tier selon une interface visuelle claire :
 
| Tier | Label |
|---|---|
| 5 | Coup de cœur |
| 4 | J'aime bien |
| 3 | Pourquoi pas |
| 2 | Pas convaincu |
| 1 | Non |
 
**Règles :**
- Le vote est **personnel et privé** jusqu'à la révélation du podium par l'organisateur.
- Un membre peut modifier son vote à tout moment.
- Un membre n'est pas obligé de noter toutes les annonces.
- Les votes des autres membres ne sont **pas visibles** avant que l'organisateur révèle le podium — ce qui évite le biais d'alignement social.
- Après une révélation, les membres peuvent continuer à voter et déplacer leurs annonces dans la tier list. Ces nouveaux votes ne seront visibles qu'à la prochaine révélation.
 
#### Commentaires sur une annonce
Dans l'accordéon d'une annonce, chaque membre peut laisser un **commentaire texte libre**. Les commentaires sont asynchrones, visibles par tous les membres connectés (pas les read-only). Pas de réponses imbriquées, pas de mentions.
 
Chaque commentaire peut recevoir un **pouce haut ou pouce bas** — une seule réaction par membre par commentaire. C'est le seul niveau d'interaction sociale sur les commentaires.
 
---
 
### 5.9 Podium — Révélation des résultats
 
Le podium affiche les **3 annonces les mieux notées** selon la moyenne des votes du groupe.
 
#### Mécanisme de révélation
- L'organisateur appuie sur un bouton **"Révéler le podium"** pour publier un snapshot des résultats à l'instant T.
- Entre deux révélations, les membres votent librement sans voir les résultats agrégés.
- À chaque révélation, le podium se met à jour avec les votes courants.
- Il n'y a pas de limite au nombre de révélations.
 
#### Règles d'affichage
- En cas d'égalité, l'annonce ayant été sélectionnée en premier est prioritaire.
- Les annonces avec un badge *Indisponible* ou *Hors budget* restent dans le podium avec leur badge visible.
- Le podium est visible par les visiteurs read-only (snapshot de la dernière révélation).
 
---
 
### 5.10 Départ d'un membre
 
Un membre peut quitter un voyage à tout moment. Conséquences :
- Ses réponses au questionnaire sont retirées du calcul des critères consolidés.
- Les critères sont recalculés, les annonces compatibles sont rafraîchies.
- Ses votes et commentaires sont **supprimés**. La moyenne des votes est recalculée.
- Ses annonces sélectionnées restent dans la shortlist (elles ont été sélectionnées collectivement, pas retirées).
 
L'organisateur ne peut pas quitter son voyage. Il peut le clôturer (statut *Terminé*).
 
---
 
## 6. Récapitulatif des droits
 
| Action | Visiteur read-only | Membre | Organisateur |
|---|---|---|---|
| Voir les critères consolidés | ✅ | ✅ | ✅ |
| Voir les annonces compatibles | ✅ | ✅ | ✅ |
| Voir les annonces sélectionnées | ✅ | ✅ | ✅ |
| Voir le podium (dernier snapshot) | ✅ | ✅ | ✅ |
| Voir les disponibilités agrégées (synthèse) | ❌ | ✅ | ✅ |
| Voir les disponibilités détaillées par membre | ❌ | ❌ | ✅ |
| Répondre au questionnaire | ❌ | ✅ | ✅ |
| Sélectionner une annonce | ❌ | ✅ | ✅ |
| Voter (tier list) | ❌ | ✅ | ✅ |
| Commenter une annonce | ❌ | ✅ | ✅ |
| Réagir à un commentaire (👍👎) | ❌ | ✅ | ✅ |
| Quitter le voyage | ❌ | ✅ | ❌ |
| Inviter / gérer les membres | ❌ | ❌ | ✅ |
| Générer une invitation email | ❌ | ❌ | ✅ |
| Choisir les dates finales | ❌ | ❌ | ✅ |
| Configurer le mode budget | ❌ | ❌ | ✅ |
| Révéler le podium | ❌ | ❌ | ✅ |
| Clôturer le voyage | ❌ | ❌ | ✅ |
 
---
 
## 7. Notifications (MVP)
 
Indicateurs visuels uniquement (badges) — pas d'email, pas de push.
 
| Événement | Destinataire |
|---|---|
| Nouveau membre a rejoint | Organisateur |
| Un membre a répondu / modifié son questionnaire | Organisateur |
| Un membre a quitté le voyage | Organisateur |
| Une annonce shortlistée change d'état | Organisateur |
| Nouvelle annonce sélectionnée par un membre | Tous les membres |
| Podium révélé par l'organisateur | Tous les membres |
 
---
 
## 8. Hors Scope MVP
 
- Messagerie ou chat global entre membres
- Réponses imbriquées sur les commentaires
- Gestion des paiements ou pot commun financier réel
- Notifications email ou push
- Application mobile native
- Transfert du rôle d'organisateur
- Export PDF ou partage du podium
- Sources d'annonces autres qu'Airbnb et LeBonCoin
- Prise en compte du transport ou des activités dans le budget
- OAuth tiers (Google, Apple)
 
---
 
## 9. Glossaire
 
| Terme | Définition |
|---|---|
| **Voyage** | Projet de voyage collectif créé par un organisateur |
| **Organisateur** | Membre créateur du voyage, avec droits de configuration étendus |
| **Membre** | Utilisateur connecté ayant rejoint un voyage |
| **Visiteur read-only** | Utilisateur accédant au voyage via lien de partage sans être connecté — accès consultation uniquement |
| **Critères consolidés** | Agrégation des préférences de tous les membres actifs (budget location, dates, destinations, nombre de personnes) |
| **Annonces compatibles** | Annonces retournées par les APIs sources selon les critères consolidés courants |
| **Annonces intéressantes** | Annonces sélectionnées par au moins un membre pour être soumises au vote |
| **Tier list** | Système de notation personnelle de 1 à 5 sur les annonces intéressantes |
| **Podium** | Snapshot des 3 annonces les mieux notées, révélé manuellement par l'organisateur |
| **Budget plancher** | Mode où le budget applicable est celui du membre le moins élevé |
| **Pot commun** | Mode où les budgets de tous les membres sont additionnés |
| **Révélation** | Action de l'organisateur qui publie le snapshot courant des votes au groupe |