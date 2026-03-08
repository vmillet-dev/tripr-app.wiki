# Spécification Fonctionnelle — Tripr (MVP)

## 1. Vision produit

Tripr est une application web collaborative permettant à un groupe de personnes d’organiser un voyage ensemble autour d’un catalogue commun de logements. Une personne crée un voyage, invite les autres participants, chacun renseigne ses critères personnels, puis la plateforme calcule des critères collectifs pour proposer une liste d’annonces compatibles. Les participants peuvent ensuite isoler certaines annonces dans une sélection commune, en discuter, les évaluer et faire émerger une préférence collective.

L’objectif du produit est de remplacer les échanges dispersés, peu structurés et difficiles à arbitrer par un espace unique de décision partagée.

### Problèmes couverts
- Difficulté à centraliser les préférences de chacun
- Perte de liens d’annonces dans les conversations
- Découverte tardive d’incompatibilités de budget, de dates ou de capacité
- Absence de méthode simple pour converger vers un choix commun

### Sources d’annonces
- Airbnb
- Leboncoin

### Périmètre MVP
- Logements uniquement
- Devise unique : EUR
- Langue unique : français
- Voyage collaboratif en groupe
- Comparaison et classement collectif d’annonces

---

## 2. Objectifs fonctionnels

Tripr doit permettre de :

1. **Créer un voyage** avec un cadre commun clair
2. **Inviter des participants** via un lien unique
3. **Recueillir les critères individuels** de chaque participant
4. **Prendre en compte une taille de groupe estimée**, y compris lorsque toutes les personnes ne sont pas encore inscrites
5. **Calculer des critères collectifs** à partir des contributions disponibles
6. **Afficher un catalogue d’annonces compatibles**
7. **Permettre aux membres de sélectionner certaines annonces** pour les sortir du catalogue général et les placer dans un espace de travail commun
8. **Permettre la discussion et l’évaluation** sur les annonces sélectionnées
9. **Faire émerger un classement collectif** sous forme de podium
10. **Maintenir la lisibilité du groupe et de son état d’avancement** dans un dashboard unique

---

## 3. Principes structurants

### 3.1 Voyage collaboratif
Un voyage est un espace partagé regroupant :
- les informations générales du séjour,
- la liste des membres,
- les critères individuels,
- les critères collectifs calculés,
- le catalogue d’annonces compatibles,
- les annonces sélectionnées,
- les conversations liées aux annonces,
- le classement collectif.

### 3.2 Distinction entre membres réels et taille estimée du groupe
Le produit ne modélise que des **membres réels**.  
Pour anticiper des participants non encore inscrits, le voyage comporte un paramètre distinct :

**Places réservées**

Les places réservées représentent le nombre de personnes attendues dans le voyage mais qui n’ont pas encore rejoint la plateforme.

Cette information sert à :
- calculer la **capacité minimale** requise pour les logements,
- représenter plus fidèlement la **taille estimée du groupe**.

Les places réservées :
- ne disposent d’aucun profil,
- n’expriment aucun critère,
- ne contribuent pas au budget,
- ne votent pas,
- ne publient pas de messages,
- n’apparaissent pas comme membres individuels.

### 3.3 Deux espaces d’annonces
Le produit distingue deux niveaux :

1. **Catalogue d’annonces compatibles**  
   Liste calculée automatiquement à partir des critères collectifs.

2. **Annonces sélectionnées**  
   Sous-ensemble d’annonces choisies par les membres pour une analyse plus approfondie.  
   C’est dans cet espace que se déroulent :
   - les discussions,
   - les évaluations,
   - le classement collectif.

---

## 4. Rôles

## 4.1 Organisateur
L’organisateur est la personne qui crée le voyage. Il est également un participant au même titre que les autres et renseigne ses propres critères.

### Droits de l’organisateur
- Créer un voyage
- Modifier les informations générales du voyage
- Définir et ajuster le nombre de places réservées
- Générer et partager le lien d’invitation
- Révoquer le lien d’invitation
- Modifier la durée du séjour
- Modifier la visibilité des contributions individuelles
- Retirer un membre du voyage

### Contraintes
- Un voyage possède un seul organisateur
- L’organisateur fait partie du groupe des participants
- L’organisateur ne peut pas supprimer l’historique collectif du voyage dans le périmètre MVP

---

## 4.2 Membre
Un membre est une personne ayant rejoint le voyage via le lien d’invitation et disposant d’un compte.

### Droits du membre
- Rejoindre un voyage
- Renseigner ses critères personnels
- Modifier ses critères
- Consulter les critères collectifs
- Consulter le catalogue d’annonces compatibles
- Sélectionner une annonce
- Évaluer les annonces sélectionnées
- Participer aux conversations liées aux annonces sélectionnées
- Quitter le voyage

---

## 4.3 Visiteur non inscrit
Un visiteur non inscrit est une personne ayant ouvert le lien d’invitation sans avoir encore rejoint le voyage.

### Rôle fonctionnel
- Comptabilisé dans les statistiques de consultation du lien d’invitation
- Ne peut ni voir le contenu interne du voyage, ni participer

---

## 5. Entités fonctionnelles principales

## 5.1 Voyage
Le voyage est l’objet principal de l’application.

### Informations du voyage
| Champ | Obligatoire | Description |
|---|---|---|
| Titre | Oui | Nom libre du voyage |
| Description | Non | Texte de contexte |
| Durée du séjour | Oui | Nombre de nuits |
| Places réservées | Oui | Nombre de personnes attendues mais non encore inscrites |
| Visibilité des contributions individuelles | Oui | Détermine si les montants individuels sont visibles ou non par les membres |

---

## 5.2 Membre
Chaque membre possède :
- une identité visible dans le voyage,
- un statut de participation,
- des critères individuels,
- éventuellement des votes,
- éventuellement des messages dans les conversations.

### Statuts possibles d’un membre
| Statut | Définition |
|---|---|
| Critères manquants | Le membre a rejoint le voyage mais n’a pas encore complété ses critères |
| Actif | Le membre a renseigné ses critères et participe pleinement aux calculs |
| Parti | Le membre a quitté le voyage ou a été retiré |

---

## 5.3 Critères individuels
Chaque membre peut renseigner :
- une ou plusieurs villes souhaitées,
- un budget total personnel alloué au logement,
- ses disponibilités sous forme de plages de dates.

Un membre peut modifier ses critères à tout moment.

---

## 5.4 Critères collectifs
Les critères collectifs sont calculés à partir des informations disponibles dans le groupe.

Ils incluent :
- destinations collectives,
- dates communes,
- pot commun,
- budget par nuit,
- nombre de voyageurs estimé,
- capacité minimale requise.

---

## 5.5 Annonce
Une annonce est un logement issu d’une source partenaire et affiché dans Tripr.

### Informations affichables d’une annonce
- titre
- ville
- source
- prix total
- capacité
- lien vers la source
- statut de compatibilité
- statut de sélection
- score collectif si l’annonce est dans la sélection

---

## 5.6 Sélection d’annonces
Une annonce sélectionnée est une annonce volontairement isolée du catalogue général pour devenir un objet de discussion et de décision.

Une annonce sélectionnée :
- reste visible dans la section dédiée même si elle devient ensuite incompatible,
- peut être évaluée par les membres,
- dispose d’une conversation dédiée.

---

## 5.7 Vote / évaluation
Les membres évaluent les annonces sélectionnées selon une échelle commune.  
Les évaluations alimentent le classement collectif.

---

## 5.8 Conversation par annonce
Chaque annonce sélectionnée possède un fil de discussion indépendant.

---

## 6. Création d’un voyage

## 6.1 Données à renseigner par l’organisateur
Lors de la création d’un voyage, l’organisateur doit renseigner :

| Champ | Obligatoire | Description |
|---|---|---|
| Titre du voyage | Oui | Nom du séjour |
| Description | Non | Informations libres |
| Durée du séjour | Oui | Nombre entier de nuits |
| Places réservées | Oui | Nombre de personnes attendues mais non inscrites |
| Visibilité des contributions individuelles | Oui | Oui / Non |

### Règles fonctionnelles
- La durée du séjour doit être strictement positive
- Le nombre de places réservées peut être égal à 0
- La visibilité des contributions individuelles s’applique à l’ensemble du voyage

---

## 6.2 Critères initiaux de l’organisateur
Après la création du voyage, l’organisateur renseigne ses critères personnels comme n’importe quel membre :
- villes souhaitées,
- budget,
- disponibilités.

---

## 6.3 Lien d’invitation
Chaque voyage possède un lien d’invitation unique.

### Règles fonctionnelles
- Un seul lien d’invitation par voyage
- Le lien est partageable librement
- Le lien peut être révoqué par l’organisateur
- Si le lien est révoqué, aucune nouvelle personne ne peut rejoindre le voyage via ce lien
- Les membres ayant déjà rejoint le voyage conservent leur accès

---

## 7. Rejoindre un voyage

## 7.1 Parcours d’un nouveau participant
1. Ouverture du lien d’invitation
2. Comptabilisation de la visite
3. Création de compte ou connexion
4. Rejoindre le voyage
5. Accès au voyage
6. Renseignement des critères personnels

---

## 7.2 Effet d’une nouvelle arrivée sur les places réservées
Le produit doit permettre de conserver la logique d’anticipation du groupe sans créer de faux profils.

### Règle fonctionnelle
Lorsqu’un nouveau membre rejoint un voyage :
- si le nombre de places réservées est supérieur à 0, il diminue de 1 ;
- sinon, le groupe augmente sans réduction de places réservées.

### Conséquence
La taille estimée du groupe reste cohérente avec l’intention initiale de l’organisateur, sans nécessiter de gestion individuelle de personnes non encore inscrites.

---

## 7.3 État d’un membre venant de rejoindre
Après avoir rejoint :
- le membre apparaît dans la liste des membres,
- son statut est **Critères manquants** tant qu’il n’a pas complété ses critères,
- il ne contribue pas encore pleinement aux calculs de compatibilité tant que ses critères ne sont pas renseignés.

---

## 8. Gestion du groupe

## 8.1 Liste des membres
Le voyage affiche la liste des membres réels ayant rejoint le voyage.

Pour chaque membre, le système affiche :
- son prénom ou pseudo,
- son statut,
- éventuellement son état de participation au vote.

---

## 8.2 Places réservées
Les places réservées ne sont pas représentées comme des personnes. Elles sont affichées comme une donnée globale du voyage.

### Informations visibles
- nombre actuel de places réservées,
- nombre de membres inscrits,
- nombre de voyageurs estimé.

### Formule
**Nombre de voyageurs estimé = membres actifs et inscrits + places réservées**

Selon le contexte d’affichage, les membres partis ne sont pas comptés dans ce total.

---

## 8.3 Modification des places réservées
L’organisateur peut modifier les places réservées à tout moment.

### Effets attendus
Une modification des places réservées entraîne une mise à jour :
- du nombre de voyageurs estimé,
- de la capacité requise,
- du catalogue d’annonces compatibles.

### Cas d’usage
- plusieurs personnes sont finalement confirmées mais pas encore inscrites,
- certaines places prévues ne sont plus nécessaires,
- le groupe s’agrandit ou se réduit.

---

## 9. Critères individuels

## 9.1 Villes souhaitées
Chaque membre peut indiquer une ou plusieurs villes.

### Règles fonctionnelles
- Une ville peut être proposée par plusieurs membres
- Un membre peut modifier sa liste à tout moment

---

## 9.2 Budget personnel
Chaque membre indique le montant total qu’il est prêt à consacrer au logement.

### Règles fonctionnelles
- La devise est l’euro
- Le budget correspond à une enveloppe globale pour le séjour
- Le budget peut être modifié à tout moment

---

## 9.3 Disponibilités
Chaque membre indique ses disponibilités sous forme de plages de dates.

### Règles fonctionnelles
- Les disponibilités doivent permettre de calculer une intersection commune
- Les dates sont traitées comme des dates calendaires
- Les disponibilités peuvent être modifiées à tout moment

---

## 9.4 Complétude des critères
Un membre devient **Actif** lorsqu’il a complété l’ensemble des critères attendus.

Tant qu’un membre n’a pas complété ses critères, il apparaît avec le statut **Critères manquants**.

---

## 10. Calcul des critères collectifs

## 10.1 Destinations collectives
Les destinations collectives correspondent à l’union des villes proposées par les membres actifs.

### Logique
Si plusieurs membres ont renseigné des villes différentes, le voyage conserve l’ensemble de ces villes comme champ de recherche potentiel.

---

## 10.2 Dates communes
Les dates communes correspondent à l’intersection des disponibilités des membres actifs.

### Logique
Le système cherche les plages de dates satisfaisant simultanément les contraintes de l’ensemble des membres actifs.

### Cas particulier
Si aucune intersection n’existe :
- le système l’indique clairement dans le dashboard,
- le catalogue d’annonces compatibles ne peut pas être considéré comme pleinement fiable tant qu’aucune plage commune n’est trouvée.

---

## 10.3 Pot commun
Le pot commun correspond à la somme des budgets personnels des membres actifs.

### Règles
- Seuls les membres réels et actifs contribuent au pot commun
- Les places réservées n’ajoutent aucun budget

---

## 10.4 Budget par nuit
Le budget par nuit est calculé à partir du pot commun et de la durée du séjour.

### Formule
**Budget par nuit = pot commun / durée du séjour**

---

## 10.5 Nombre de voyageurs estimé
Le nombre de voyageurs estimé sert à déterminer la capacité minimale nécessaire.

### Formule
**Nombre de voyageurs estimé = nombre de membres inscrits participant au voyage + places réservées**

### Remarques
- Les personnes non inscrites mais anticipées sont représentées uniquement via les places réservées
- Les membres partis ne sont plus inclus dans ce calcul

---

## 10.6 Capacité minimale requise
La capacité minimale requise correspond au nombre de voyageurs estimé.

### Formule
**Capacité minimale requise = nombre de voyageurs estimé**

---

## 10.7 Visibilité des contributions individuelles
Le voyage peut fonctionner selon deux modes :

### Mode visible
Les membres peuvent voir :
- le budget individuel de chacun,
- la composition détaillée du pot commun.

### Mode masqué
Les membres voient uniquement :
- le pot commun total,
- les indicateurs collectifs dérivés.

L’organisateur peut définir ce paramètre pour l’ensemble du voyage.

---

## 11. Catalogue d’annonces compatibles

## 11.1 Objectif
Le catalogue affiche les annonces de logements jugées compatibles avec les critères collectifs du voyage.

---

## 11.2 Conditions de compatibilité
Une annonce est considérée comme compatible si elle respecte les critères collectifs en vigueur, notamment :
- la ville fait partie des destinations collectives,
- les dates sont compatibles avec les dates communes,
- le prix est compatible avec le budget collectif,
- la capacité est suffisante au regard du nombre de voyageurs estimé.

---

## 11.3 Contenu de chaque carte annonce
Chaque annonce affichée dans le catalogue peut présenter :
- titre
- ville
- source
- prix total
- capacité
- indicateurs utiles à la décision
- action de sélection

---

## 11.4 Mise à jour du catalogue
Le catalogue doit refléter l’état courant des critères collectifs.

Il est mis à jour lorsque :
- un membre rejoint,
- un membre renseigne ou modifie ses critères,
- un membre quitte le voyage,
- l’organisateur modifie la durée,
- l’organisateur modifie les places réservées,
- un rafraîchissement du catalogue est demandé.

---

## 11.5 Cas d’absence de résultats
Si aucune annonce ne correspond aux critères collectifs, le système doit afficher un état explicite.

Exemples de causes possibles :
- budget insuffisant,
- dates communes inexistantes,
- capacité demandée trop élevée,
- destinations trop restreintes.

---

## 12. Sélection d’annonces

## 12.1 Finalité
La sélection d’annonces permet de sortir certaines annonces du flux général pour constituer une liste restreinte d’options sérieusement envisagées.

Cette sélection devient l’espace central de collaboration.

---

## 12.2 Action de sélection
Depuis le catalogue, un membre peut sélectionner une annonce.

### Effets
- l’annonce est ajoutée à la section **Annonces sélectionnées**,
- elle devient visible à tous les membres du voyage,
- elle peut faire l’objet d’évaluations et de discussions.

---

## 12.3 Unicité
Une annonce déjà sélectionnée ne doit pas être dupliquée dans la sélection.

---

## 12.4 Persistance des annonces sélectionnées
Une annonce sélectionnée reste présente dans la sélection même si elle devient ultérieurement incompatible à la suite d’un recalcul.

### Objectif
Préserver l’historique de décision du groupe et éviter de faire disparaître brutalement une annonce déjà débattue.

### Signal attendu
L’annonce doit alors porter un indicateur visible signalant qu’elle n’est plus compatible avec les critères courants.

---

## 12.5 Désélection
Dans le MVP, la présence d’une action de retrait d’une annonce sélectionnée peut être prévue ou non selon l’arbitrage produit.  
Si elle existe, elle doit être explicite et partagée.  
Si elle n’existe pas, la sélection joue pleinement le rôle d’historique des options examinées.

---

## 13. Conversations par annonce

## 13.1 Principe
Chaque annonce sélectionnée dispose d’un espace de discussion dédié.

### Objectif
Permettre des échanges contextualisés sur une annonce précise sans mélanger tous les avis dans une conversation générale.

---

## 13.2 Caractéristiques
- format texte uniquement,
- pas de pièces jointes,
- pas d’édition de message,
- pas de suppression de message dans le MVP,
- conservation des messages même si leur auteur quitte le voyage.

---

## 13.3 Anonymat
Les messages sont anonymes dans l’interface de conversation.

### Finalité
Encourager des remarques simples, directes et focalisées sur l’annonce plutôt que sur l’identité de l’auteur.

---

## 14. Évaluation des annonces sélectionnées

## 14.1 Périmètre
Seules les annonces présentes dans la sélection peuvent être évaluées.

---

## 14.2 Échelle d’évaluation
Chaque membre peut attribuer à une annonce sélectionnée un niveau d’appréciation parmi les suivants :

| Niveau | Valeur |
|---|---|
| 🤩 Excellent choix | 5 |
| 😊 Bon choix | 4 |
| 😐 Neutre | 3 |
| 😕 Peu convaincant | 2 |
| 👎 À écarter | 1 |

---

## 14.3 Valeur par défaut
Si un membre n’a pas évalué explicitement une annonce sélectionnée, cette annonce reçoit pour ce membre une valeur neutre.

### Règle
**Valeur par défaut = 3**

Cette règle permet de produire un classement même si tous les membres n’ont pas encore voté.

---

## 14.4 Modification d’un vote
Un membre peut modifier son évaluation tant que le voyage est actif.

---

## 14.5 Conditions de participation au vote
Seuls les membres réels présents dans le voyage peuvent évaluer les annonces.  
Les places réservées ne participent jamais au vote.

---

## 15. Classement collectif et podium

## 15.1 Objectif
Le podium permet d’ordonner les annonces sélectionnées selon la préférence collective du groupe.

---

## 15.2 Calcul du score d’une annonce
Le score total d’une annonce est la somme des évaluations de tous les membres actuellement pris en compte dans le voyage.

### Principe
Pour chaque membre :
- note explicite si le membre a voté,
- note neutre sinon.

---

## 15.3 Informations affichées dans le podium
Pour chaque annonce classée, le système doit afficher :
- le rang,
- le titre,
- la ville, mise en évidence,
- le prix total,
- le score total,
- le nombre de votes explicites par rapport au nombre total de membres comptés,
- l’indicateur de compatibilité si l’annonce est devenue incompatible.

---

## 15.4 Gestion des égalités
En cas d’égalité de score total :
1. l’annonce ayant reçu le plus grand nombre de votes explicites passe devant ;
2. si l’égalité persiste, l’annonce sélectionnée en premier passe devant.

---

## 15.5 Recalcul du podium
Le classement est recalculé si :
- un membre vote,
- un membre modifie son vote,
- un membre rejoint le voyage,
- un membre quitte le voyage.

---

## 16. Dashboard du voyage

## 16.1 Rôle du dashboard
Le dashboard constitue la vue principale du voyage. Il permet d’avoir une lecture instantanée :
- de l’état du groupe,
- des critères collectifs,
- de l’avancement de la sélection,
- des alertes importantes.

---

## 16.2 Contenu de l’en-tête
Le dashboard doit afficher :
- le titre du voyage,
- la description,
- la durée du séjour,
- le lien d’invitation,
- le statut du lien d’invitation.

---

## 16.3 Bloc “Groupe”
Le dashboard doit présenter clairement :
- le nombre de membres inscrits,
- le nombre de places réservées,
- le nombre de voyageurs estimé.

---

## 16.4 Bloc “Critères collectifs”
Le dashboard doit afficher :
- destinations collectives,
- dates communes,
- pot commun,
- détail des budgets si la visibilité est activée,
- budget par nuit,
- capacité minimale requise.

---

## 16.5 Bloc “Statistiques”
Le dashboard doit afficher :
- nombre d’annonces compatibles dans le catalogue,
- nombre d’annonces sélectionnées,
- accès au podium,
- nombre de visites du lien,
- nombre de membres ayant effectivement rejoint le voyage.

Les statistiques de consultation du lien sont visibles par l’organisateur.

---

## 16.6 Bloc “Membres”
Le dashboard affiche la liste des membres avec leur statut.

| Type d’information | Attendu |
|---|---|
| Identité | Prénom ou pseudo |
| Statut | Critères manquants / Actif / Parti |
| Participation | A voté ou non, lorsque pertinent |

---

## 17. Alertes et états d’attention

## 17.1 Intersection de dates vide
Si aucune plage de dates commune n’existe entre les membres actifs :
- un bandeau d’alerte doit apparaître,
- le système doit indiquer que les disponibilités sont incompatibles.

---

## 17.2 Budget insuffisant
Si aucune annonce compatible n’entre dans le budget collectif :
- un bandeau d’alerte doit apparaître,
- le système doit signaler l’insuffisance budgétaire.

---

## 17.3 Annonce sélectionnée devenue incompatible
Si une annonce déjà sélectionnée n’est plus compatible après recalcul :
- elle reste visible dans la sélection,
- elle porte un indicateur d’incompatibilité,
- une information doit apparaître dans le dashboard ou dans l’espace concerné.

---

## 17.4 Modification de la durée du séjour
Lorsque l’organisateur modifie la durée du séjour :
- le système doit signaler qu’un recalcul global va intervenir,
- la conséquence sur le budget par nuit et la compatibilité des annonces doit être implicite et compréhensible.

---

## 17.5 Critères manquants
Si des membres n’ont pas encore rempli leurs critères :
- leur statut doit être visible,
- le groupe doit comprendre que certains calculs reposent uniquement sur les membres déjà actifs.

---

## 18. Événements entraînant un recalcul

| Événement | Recalcule critères collectifs | Recalcule catalogue | Recalcule classement |
|---|---|---|---|
| Nouveau membre rejoint | Oui | Oui | Oui |
| Membre complète ses critères | Oui | Oui | Non |
| Membre modifie ses critères | Oui | Oui | Non |
| Membre quitte le voyage | Oui | Oui | Oui |
| Organisateur modifie les places réservées | Oui | Oui | Non |
| Organisateur modifie la durée du séjour | Oui | Oui | Non |
| Rafraîchissement du catalogue | Non | Oui | Non |
| Membre vote ou modifie son vote | Non | Non | Oui |

---

## 19. Départ d’un membre

## 19.1 Départ volontaire ou retrait
Un membre peut quitter le voyage.  
L’organisateur peut également retirer un membre.

---

## 19.2 Effets du départ
Quand un membre quitte le voyage :
- ses critères ne sont plus pris en compte,
- son budget ne contribue plus au pot commun,
- ses votes sont retirés du classement,
- les annonces qu’il avait sélectionnées restent dans la sélection,
- ses messages restent visibles dans les conversations,
- son statut passe à **Parti** dans la liste des membres.

---

## 19.3 Impact sur la taille du groupe
Le départ d’un membre réduit le nombre de membres inscrits pris en compte.  
L’organisateur peut ensuite ajuster les places réservées s’il souhaite maintenir une taille estimée de groupe identique.

---

## 20. Règles de visibilité

## 20.1 Informations visibles par tous les membres
Les membres peuvent consulter :
- le voyage,
- la liste des membres,
- les critères collectifs,
- le catalogue d’annonces,
- les annonces sélectionnées,
- les conversations par annonce,
- le podium.

---

## 20.2 Informations spécifiques à l’organisateur
L’organisateur peut en plus consulter :
- les statistiques d’ouverture du lien d’invitation,
- les contrôles de gestion du voyage,
- les paramètres globaux du séjour.

---

## 20.3 Visibilité des budgets individuels
Cette visibilité dépend exclusivement du paramètre du voyage :
- activée : détail visible,
- désactivée : seul le total collectif est visible.

---

## 21. Règles métier détaillées

## 21.1 Le groupe ne repose que sur des personnes réelles
Le système ne crée pas de participant fictif.  
Toute anticipation du groupe est portée uniquement par le nombre de places réservées.

---

## 21.2 Les places réservées influencent la capacité mais pas les préférences
Les places réservées :
- influencent la capacité minimale requise,
- n’ajoutent ni budget, ni villes, ni disponibilités, ni votes.

---

## 21.3 Les critères collectifs évoluent dans le temps
Les critères collectifs ne sont pas figés. Ils dépendent :
- des membres présents,
- de leurs critères à un instant donné,
- de la durée du séjour,
- des places réservées.

---

## 21.4 La sélection est un espace de décision, pas seulement de sauvegarde
Une annonce sélectionnée n’est pas seulement “mise de côté” : elle devient un objet collectif de discussion et d’évaluation.

---

## 21.5 Le classement n’exige pas une participation totale
Le système doit pouvoir produire un podium même si tous les membres n’ont pas voté.

---

## 22. Parcours fonctionnels principaux

## 22.1 Parcours “Création et lancement”
1. L’organisateur crée le voyage
2. Il définit la durée, les places réservées et les règles de visibilité
3. Il renseigne ses critères
4. Il partage le lien d’invitation

---

## 22.2 Parcours “Construction du groupe”
1. Les participants ouvrent le lien
2. Ils rejoignent le voyage
3. Les places réservées diminuent si nécessaire
4. Les participants complètent leurs critères
5. Le groupe se structure progressivement

---

## 22.3 Parcours “Découverte des annonces”
1. Les critères collectifs sont calculés
2. Le catalogue affiche les annonces compatibles
3. Les membres parcourent les résultats

---

## 22.4 Parcours “Mise en shortlist”
1. Un membre sélectionne une annonce du catalogue
2. L’annonce entre dans la section des annonces sélectionnées
3. Les autres membres peuvent la consulter, en discuter et l’évaluer

---

## 22.5 Parcours “Convergence”
1. Plusieurs annonces sont sélectionnées
2. Les membres votent
3. Le podium se met à jour
4. Le groupe identifie progressivement les options les plus consensuelles

---

## 23. Cas limites à couvrir fonctionnellement

## 23.1 Voyage créé mais aucun autre membre n’a rejoint
Le voyage reste utilisable par l’organisateur seul.  
Les places réservées permettent d’anticiper la taille future du groupe.

---

## 23.2 Membre rejoint mais ne remplit jamais ses critères
Il reste visible avec le statut **Critères manquants**.  
Le groupe continue d’avancer avec les membres actifs.

---

## 23.3 Les places réservées restent supérieures à zéro longtemps
Ce cas est autorisé.  
Le voyage peut fonctionner avec une taille de groupe partiellement anticipée.

---

## 23.4 Le groupe réel devient plus grand que prévu
Si de nouveaux membres rejoignent alors qu’il n’y a plus de places réservées :
- ils sont ajoutés normalement,
- le nombre de voyageurs estimé augmente.

---

## 23.5 Une annonce très appréciée devient incompatible
Elle reste visible dans la sélection et dans le podium avec une mention claire d’incompatibilité.

---

## 23.6 Un membre part après avoir beaucoup participé
Ses messages restent, ses sélections restent, ses votes disparaissent, ses critères ne comptent plus.

---

## 24. Contenus et libellés métier recommandés

## 24.1 Terminologie à privilégier
- **Voyage**
- **Organisateur**
- **Membre**
- **Places réservées**
- **Voyageurs estimés**
- **Catalogue**
- **Annonces sélectionnées**
- **Podium**
- **Critères collectifs**
- **Critères manquants**
- **Annonce incompatible**

---

## 24.2 Terminologie à éviter
- profils fictifs,
- membres en attente non réels,
- places nominatives non confirmées.

L’approche produit doit rester lisible : on anticipe une **taille de groupe**, pas des **personnes virtuelles**.

---

## 25. Synthèse fonctionnelle

Tripr est un espace de décision collective pour organiser un séjour en groupe. Le produit repose sur une logique simple :

1. un organisateur crée un voyage ;
2. il définit le cadre du séjour et le nombre de places encore attendues ;
3. les membres réels rejoignent et renseignent leurs critères ;
4. la plateforme calcule des critères collectifs ;
5. un catalogue d’annonces compatibles est proposé ;
6. certaines annonces sont sélectionnées dans une shortlist commune ;
7. les membres discutent et évaluent ces annonces ;
8. un podium permet de faire émerger les préférences du groupe.

Le recours aux **places réservées** permet d’anticiper la taille finale du groupe sans introduire de profils fictifs, tout en conservant le besoin principal : filtrer correctement les logements et organiser une décision collective claire.

---

Si tu veux, je peux maintenant te produire la suite logique sous forme de :

1. **découpage en epics**,  
2. **liste exhaustive de user stories**,  
3. ou **règles d’acceptation par fonctionnalité**.