# Spécification Fonctionnelle — Tripr (MVP)

## 1. Vision produit

Tripr est une application web qui permet d'organiser un voyage en groupe en centralisant les préférences de chacun pour trouver le logement idéal. Que vous organisiez un voyage ou que vous cherchiez l'inspiration, Tripr vous aide à passer de l'idée au choix concret.

### Problèmes couverts
- Difficulté à centraliser les préférences de chacun
- Perte de liens d'annonces dans les conversations
- Découverte tardive d'incompatibilités de budget, de dates ou de capacité
- Absence de méthode simple pour converger vers un choix commun

### Sources d'annonces
- Airbnb
- Leboncoin

### Périmètre MVP
- Logements uniquement
- Devise unique : EUR
- Langue unique : français
- Pas de gestion de type de logement ni d'équipements
- Les annonces sont consultées sur le site source (redirection)
- Comparaison et classement collectif d'annonces

---

## 2. Deux modes d'utilisation

### 2.1 Mode Explore (solo / découverte)

Tout utilisateur connecté peut, sans créer ni rejoindre de voyage, lancer une recherche de logements en renseignant ses propres critères. Il obtient un catalogue d'annonces qu'il peut parcourir, sauvegarder en favoris, et éventuellement transformer en point de départ d'un voyage collaboratif.

**Objectif :**
- Donner une raison de venir sur Tripr sans invitation
- Permettre la découverte de l'offre
- Créer un pont naturel vers le mode collaboratif

### 2.2 Mode Voyage (collaboratif)

Le cœur de Tripr. Un organisateur crée un voyage, pose un cadre provisoire immédiatement exploitable, invite des participants, chacun renseigne ses critères, et la plateforme fait converger le groupe vers un choix commun.

---

## 3. Rôles

### 3.1 Utilisateur non connecté
- Peut consulter la page d'accueil
- Peut voir un aperçu limité du mode Explore (teaser)
- Doit créer un compte pour toute action

### 3.2 Utilisateur connecté
- Peut utiliser le mode Explore librement
- Peut créer un voyage (devient organisateur)
- Peut rejoindre un voyage via lien d'invitation (devient membre)
- Dispose d'un espace favoris personnel

### 3.3 Organisateur (dans un voyage)
- Crée le voyage et définit le cadre provisoire
- Génère et partage le lien d'invitation
- Peut modifier les paramètres du voyage
- Peut retirer un membre
- Est aussi membre du voyage (ses critères comptent)

### 3.4 Membre (dans un voyage)
- Rejoint via le lien d'invitation
- Renseigne ses critères personnels
- Parcourt le catalogue
- Sélectionne, discute et vote sur les annonces

---

## 4. Compte utilisateur

### 4.1 Création de compte
- Email + mot de passe
- Pseudo (affiché dans les voyages)
- Connexion via Google (optionnel MVP)

### 4.2 Espace personnel
- Liste de mes voyages (créés et rejoints)
- Mes favoris (annonces sauvegardées)
- Paramètres du compte

---

## 5. Mode Explore

### 5.1 Critères de recherche
L'utilisateur renseigne :
- **Destination** (ville, région ou zone géographique) — obligatoire
- **Dates** (arrivée + départ ou mois flexible) — obligatoire
- **Nombre de personnes** — obligatoire
- **Budget total** — obligatoire

### 5.2 Résultats
- Liste d'annonces compatibles issues d'Airbnb et Leboncoin
- Tri par prix, note
- Chaque annonce est une **carte cliquable** qui redirige vers le site source

### 5.3 Informations affichées par annonce (carte)
- Photo principale
- Titre
- Localisation
- Prix total + prix par personne
- Capacité
- Note (si disponible)
- Source (Airbnb / Leboncoin)

### 5.4 Actions sur une annonce
- **Cliquer** → ouvre l'annonce sur le site source (nouvel onglet)
- **Ajouter en favoris** (bouton sur la carte, sans quitter la liste)
- **Créer un voyage à partir de cette annonce** → pré-remplit le cadre provisoire et place l'annonce dans la sélection

### 5.5 Favoris
- Liste persistante liée au compte
- Depuis un favori, possibilité de le proposer dans un voyage existant

---

## 6. Création d'un voyage

### 6.1 Informations du voyage
- **Nom du voyage** — obligatoire (ex: "Week-end Pays Basque")
- **Description** — optionnel

### 6.2 Cadre provisoire

L'organisateur définit un cadre qui sert de point de départ immédiat. Ce cadre alimente le catalogue dès la création.

| Paramètre | Obligatoire | Détail |
|---|---|---|
| Destination(s) envisagée(s) | Oui | Une ou plusieurs zones |
| Dates envisagées | Oui | Plage de dates ou période flexible |
| Durée estimée | Oui | Nombre de nuits |
| Nombre total de voyageurs attendus | Oui | Incluant l'organisateur |
| Budget provisoire par personne | Oui | Estimation initiale |

### 6.3 Effet immédiat
Dès la création :
- Le catalogue affiche des résultats basés sur le cadre provisoire
- L'organisateur peut déjà parcourir et sélectionner des annonces
- Le voyage est fonctionnel même seul

### 6.4 Nature du cadre provisoire
Le cadre provisoire est un **point de départ, pas une contrainte figée**. Il est progressivement enrichi puis remplacé par les critères collectifs à mesure que les membres contribuent. Si aucun membre n'a encore contribué sur un critère donné, c'est la valeur provisoire qui est utilisée.

---

## 7. Invitation et arrivée dans un voyage

### 7.1 Lien d'invitation
- Lien unique généré par l'organisateur
- Partageable par n'importe quel canal
- L'organisateur peut régénérer le lien (l'ancien est invalidé)
- L'organisateur peut désactiver les invitations

### 7.2 Arrivée d'un nouveau membre
1. Clic sur le lien
2. Création de compte si nécessaire
3. Arrivée directe sur la page du voyage
4. Le membre voit le cadre posé et le catalogue existant
5. Il est invité à renseigner ses critères via un flux guidé

### 7.3 Gestion du nombre de voyageurs
- **Voyageurs attendus** : nombre total défini par l'organisateur
- **Membres inscrits** : nombre de personnes ayant rejoint
- **Places restantes** : voyageurs attendus - membres inscrits (calculé)
- Si un nouveau membre rejoint alors que places restantes = 0, le nombre de voyageurs attendus s'incrémente automatiquement
- L'organisateur peut ajuster manuellement le nombre de voyageurs attendus

---

## 8. Critères individuels — Flux de saisie

### 8.1 Principe

Le remplissage des critères est découpé en **2 étapes courtes**. Chaque étape prend 15-30 secondes. Les critères collectifs sont recalculés à chaque étape validée.

### 8.2 Étape 1 — Destination & Dates (obligatoire)
- **Destinations qui me conviennent** : le membre sélectionne parmi les destinations proposées par l'organisateur ou en ajoute de nouvelles
- **Mes disponibilités** : calendrier interactif où le membre coche ses jours disponibles
  - Le calendrier affiche en fond les dates du cadre provisoire
  - Les disponibilités des autres membres sont indiquées visuellement (zones chaudes)
  - Le membre voit immédiatement si ses dates recoupent celles du groupe

**→ Dès cette étape validée, le membre contribue aux calculs de destination et dates.**

### 8.3 Étape 2 — Budget (obligatoire)
- **Mon budget maximum par personne** : montant en EUR
  - Affichage du budget provisoire comme repère
  - Affichage du budget moyen déjà renseigné par les autres membres

**→ Dès cette étape validée, le membre est Prêt et contribue pleinement aux calculs collectifs.**

### 8.4 Modification ultérieure
À tout moment, un membre peut modifier n'importe quel critère. Chaque modification déclenche un recalcul.

---

## 9. Statuts des membres

| Statut | Condition | Contribution aux calculs |
|---|---|---|
| **Nouveau** | A rejoint, n'a rien rempli | Non |
| **En cours** | A validé l'étape 1 mais pas l'étape 2 | Destinations et dates uniquement |
| **Prêt** | A validé les étapes 1 et 2 | Complète |
| **Parti** | A quitté le voyage | Retirée |

---

## 10. Critères collectifs

### 10.1 Principe

Les critères collectifs sont calculés automatiquement à partir des critères individuels des membres contributeurs. Ils déterminent ce qui est affiché dans le catalogue.

Tant qu'aucun membre n'a contribué sur un critère donné, c'est la **valeur du cadre provisoire** qui est utilisée.

### 10.2 Règles de calcul

| Critère | Règle |
|---|---|
| **Destinations** | Intersection des destinations acceptées. Si vide → union avec taux d'accord par destination. |
| **Dates** | Intersection des disponibilités. Si inférieure à la durée estimée → les plages les plus populaires sont suggérées avec le nombre de membres compatibles. |
| **Durée** | Valeur définie par l'organisateur (non modifiable par les membres dans le MVP). |
| **Budget collectif** | Minimum des budgets max individuels. Le membre le plus contraint détermine la limite. |
| **Nombre de voyageurs** | Voyageurs attendus tel que défini par l'organisateur. |

### 10.3 Transition provisoire → collectif
- Quand le premier membre valide l'étape 1, ses destinations et dates remplacent les valeurs provisoires
- Quand le premier membre valide l'étape 2, son budget remplace le budget provisoire
- Chaque contribution supplémentaire affine les critères collectifs
- L'organisateur est informé des écarts entre cadre provisoire et critères collectifs émergents

---

## 11. Catalogue d'annonces

### 11.1 Alimentation
Le catalogue est alimenté par les annonces issues d'Airbnb et Leboncoin correspondant aux critères collectifs actifs.

### 11.2 Critères de filtrage appliqués
- Destination dans les destinations collectives
- Disponible sur les dates collectives pour la durée estimée
- Prix total ÷ nombre de voyageurs ≤ budget collectif par personne
- Capacité ≥ nombre de voyageurs attendus

### 11.3 Affichage d'une annonce (carte)
- Photo principale
- Titre
- Localisation
- Prix total + prix par personne
- Capacité
- Note (si disponible)
- Source (Airbnb / Leboncoin)
- Indicateur de compatibilité (compatible / partiellement compatible)

### 11.4 Tri
- Prix croissant / décroissant
- Note

### 11.5 Actions depuis le catalogue
- **Cliquer sur la carte** → ouvre l'annonce sur le site source (nouvel onglet)
- **Ajouter en favoris personnels** (bouton sur la carte)
- **Sélectionner pour le groupe** (bouton sur la carte) → l'annonce passe dans la sélection commune

### 11.6 Rafraîchissement
Le catalogue est recalculé :
- À chaque modification des critères collectifs
- Sur demande manuelle (bouton rafraîchir)

---

## 12. Sélection commune

### 12.1 Principe
La sélection commune est l'espace de travail du groupe. Tout membre peut y ajouter une annonce depuis le catalogue ou depuis ses favoris.

### 12.2 Contenu
- Liste des annonces sélectionnées
- Pour chaque annonce : qui l'a proposée, quand
- Indicateur de compatibilité actuelle avec les critères collectifs
- Accès au fil de discussion et au vote

### 12.3 Consultation d'une annonce sélectionnée
- Clic sur la carte → ouvre l'annonce sur le site source (nouvel onglet)
- Les informations affichées sur la carte dans Tripr sont les mêmes que dans le catalogue (photo, titre, localisation, prix, capacité, note, source)

### 12.4 Annonce devenue incompatible
Si les critères collectifs évoluent et qu'une annonce ne correspond plus :
- Elle reste dans la sélection
- Un indicateur "Incompatible" est affiché avec la raison (prix, dates, capacité)
- Elle reste accessible pour discussion et vote

### 12.5 Retrait
- Un membre peut retirer une annonce qu'il a lui-même ajoutée
- L'organisateur peut retirer n'importe quelle annonce

---

## 13. Discussion

### 13.1 Fil de discussion par annonce
Chaque annonce dans la sélection commune dispose de son propre fil de discussion.

- Messages texte
- Visibles par tous les membres du voyage
- Horodatés, signés par le pseudo
- Pas de modification ni suppression dans le MVP

### 13.2 Pas de discussion générale dans le MVP
La discussion est liée aux annonces uniquement.

---

## 14. Vote et classement

### 14.1 Système de vote
Tripr utilise une échelle simple de 1 à 5 :

| Niveau | Valeur |
|---|---:|
| 👎 | 1 |
| 😕 | 2 |
| 😐 | 3 |
| 😊 | 4 |
| 🤩 | 5 |

- un membre peut avoir un seul vote par annonce,
- il peut modifier son vote,
- en l’absence de vote, aucun score n’est attribué.

### 14.2 Affichage des votes
Sur chaque annonce : nombre de Pour, nombre de Contre, membres n'ayant pas voté. Le détail de qui a voté quoi est visible par tous.

### 14.3 Podium
Classement automatique des annonces de la sélection commune.

**Règle de classement :**
1. Score = nombre de Pour − nombre de Contre
2. À score égal : moins de Contre en premier
3. À égalité complète : la plus anciennement sélectionnée en premier

**Affichage :**
- Top 3 mis en avant visuellement
- Liste complète ordonnée par score
- Indicateur d'incompatibilité maintenu sur le podium

---

## 15. Dashboard du voyage

### 15.1 Vue d'ensemble

**Bloc Voyage**
- Nom et description
- Cadre provisoire (tant qu'il est pertinent)
- Critères collectifs actuels
- Écarts éventuels entre les deux

**Bloc Groupe**
- Voyageurs attendus / inscrits / places restantes
- Liste des membres avec statut
- Lien d'invitation (organisateur)

**Bloc Catalogue**
- Nombre d'annonces compatibles
- Accès au catalogue

**Bloc Sélection**
- Nombre d'annonces sélectionnées
- Accès à la sélection commune

**Bloc Podium**
- Top 3 actuel
- Accès au classement complet

### 15.2 Notifications contextuelles
- "3 membres n'ont pas encore renseigné leurs critères"
- "Aucune date commune trouvée — voir les plages les plus populaires"
- "Le budget collectif a changé suite à la contribution de [pseudo]"
- "Une annonce sélectionnée est devenue incompatible"

---

## 16. Événements déclenchant un recalcul

| Événement | Critères collectifs | Catalogue | Classement |
|---|---|---|---|
| Membre valide l'étape 1 | Oui | Oui | Non |
| Membre valide l'étape 2 | Oui | Oui | Non |
| Membre modifie un critère | Oui | Oui | Non |
| Membre part | Oui | Oui | Oui |
| Nouveau membre rejoint | Non | Non | Non |
| Organisateur modifie les paramètres | Oui | Oui | Non |
| Rafraîchissement manuel | Non | Oui | Non |
| Vote ou modification de vote | Non | Non | Oui |

---

## 17. Alertes et signaux

| Situation | Signal |
|---|---|
| Aucune date commune | Bandeau + suggestion des plages les plus populaires |
| Budget collectif très bas | Bandeau avec nombre d'annonces disponibles |
| Aucune destination commune | Bandeau + taux d'accord par destination |
| Annonce sélectionnée devenue incompatible | Indicateur sur la carte |
| Membres sans critères | Liste dans le bloc Groupe + notification dashboard |
| Écart cadre provisoire / critères collectifs | Notification organisateur |

---

## 18. Gestion des départs

### 18.1 Départ volontaire
Un membre peut quitter un voyage à tout moment.

### 18.2 Retrait par l'organisateur
L'organisateur peut retirer un membre.

### 18.3 Effets d'un départ
- Statut → **Parti**
- Critères retirés des calculs → recalcul
- Votes retirés → recalcul du classement
- Messages restent visibles
- Sélections restent dans la sélection commune
- L'organisateur peut ajuster le nombre de voyageurs attendus

---

## 19. Cas limites

### 19.1 Voyage sans autre membre
Pleinement fonctionnel pour l'organisateur seul grâce au cadre provisoire.

### 19.2 Membre qui ne remplit jamais ses critères
Statut **Nouveau**. Le groupe avance sans lui. Il peut parcourir le catalogue et la sélection en lecture mais ne peut pas voter ni sélectionner.

### 19.3 Aucune annonce compatible
État vide avec explication : quels critères sont trop restrictifs, suggestion de les assouplir.

### 19.4 Groupe plus grand que prévu
Le nombre de voyageurs attendus s'incrémente automatiquement. L'organisateur est notifié.

### 19.5 Annonce appréciée devenue incompatible
Reste dans la sélection et le podium avec indicateur clair.

---

## 20. Parcours clés

### Parcours A — "Je cherche, je trouve, je partage"
1. L'utilisateur arrive sur Tripr
2. Il explore des logements en mode Explore
3. Il trouve un logement intéressant
4. Il clique sur "Créer un voyage à partir de cette annonce"
5. Le voyage est créé avec un cadre pré-rempli, l'annonce est dans la sélection
6. Il invite ses amis

### Parcours B — "On m'a invité"
1. Je reçois un lien d'invitation
2. Je crée mon compte
3. J'arrive sur le voyage, je vois le cadre et le catalogue
4. Je renseigne mes critères en 2 étapes rapides
5. Je parcours le catalogue, je sélectionne, je vote

### Parcours C — "On converge"
1. Plusieurs annonces sont dans la sélection commune
2. Les membres discutent
3. Chacun vote
4. Le podium fait émerger le consensus

---

## 21. Terminologie

### À utiliser
- Voyage, Organisateur, Membre
- Cadre provisoire
- Voyageurs attendus, Places restantes
- Catalogue, Sélection commune, Podium
- Critères collectifs, Favoris

### À éviter
- Profils fictifs, membres en attente non réels
- Places nominatives non confirmées
- Brouillon (le cadre provisoire est actif dès la création)

---

## 22. Synthèse

Tripr repose sur une boucle simple :

1. **Explorer** ou **Créer un voyage** avec un cadre immédiatement actif
2. **Inviter** les participants
3. **Recueillir** les critères de chacun en 2 étapes rapides
4. **Calculer** les critères collectifs en continu
5. **Afficher** un catalogue d'annonces compatibles (consultables sur le site source)
6. **Sélectionner** les meilleures options dans un espace commun
7. **Discuter, voter, converger** vers un choix de groupe

Le cadre provisoire garantit que le voyage n'est jamais vide. Les 2 étapes obligatoires (destinations + dates, puis budget) garantissent des calculs collectifs fiables. La redirection vers les sites sources pour la consultation des annonces permet de se concentrer sur la valeur ajoutée de Tripr : la décision collective.