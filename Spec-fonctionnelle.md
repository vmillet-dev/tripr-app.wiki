Bien sûr — voici une **version régénérée et nettoyée de la spec fonctionnelle complète**, en retirant explicitement :

- **commentaires threadés**
- **push notifications**
- **QR code**
- **heatmap**
- **digest email**
- **bulk actions**
- **versioning optimiste explicite**

J’en ai profité pour :
- **resserrer le scope MVP**,
- **uniformiser la terminologie**,
- **garder ton intention produit**,
- **supprimer les éléments non essentiels ou trop coûteux**.

---

# Spécification Fonctionnelle — Tripr (MVP v2.1)

## 1. Vision produit

Tripr est une application web qui aide un groupe à organiser un voyage en centralisant les préférences de chacun pour trouver un logement qui convient au plus grand nombre.

L’application permet de passer d’une idée floue ou de liens dispersés à une **sélection commune d’annonces**, puis à un **choix final**.

### 1.1 Problèmes couverts

- Difficulté à centraliser les préférences de chacun
- Perte de liens d’annonces dans les conversations (Messenger, WhatsApp, SMS, etc.)
- Découverte tardive d’incompatibilités de budget, de dates ou de capacité
- Absence de méthode simple pour comparer et faire converger un groupe vers un choix commun

### 1.2 Sources d’annonces

- **Airbnb** (via solution technique propriétaire)
- **Leboncoin** (via solution technique propriétaire)
- **Ajout manuel d’URL** : l’organisateur peut coller un lien direct provenant d’un site supporté (Airbnb / Leboncoin) pour l’ajouter au catalogue d’un voyage

### 1.3 Périmètre MVP

- Logements uniquement
- Pas de transport
- Pas d’activités
- Devise unique : **EUR**
- Langue unique : **français**
- Pas de gestion fine du type de logement ni d’équipements avancés
- Les annonces sont consultées et réservées sur le site source
- Comparaison, sélection et vote collectif sur des annonces

---

## 2. Deux modes d’utilisation

### 2.1 Mode Explore

Tout utilisateur connecté peut effectuer une recherche de logements sans créer de voyage collaboratif.

Il peut :
- rechercher des annonces selon ses propres critères,
- consulter un catalogue,
- enregistrer des favoris,
- créer ensuite un voyage à partir d’une annonce ou d’une recherche.

**Objectifs :**
- permettre la découverte de l’offre,
- créer un point d’entrée sans invitation,
- favoriser la création d’un voyage collaboratif.

### 2.2 Mode Voyage

Le mode principal de Tripr.

Un organisateur crée un voyage, définit un **cadre provisoire**, invite des membres, chacun renseigne ses critères personnels, puis Tripr aide le groupe à comparer les annonces et à converger vers une décision.

---

## 3. Rôles

### 3.1 Utilisateur non connecté

- Peut consulter la landing page
- Peut voir un aperçu limité du mode Explore
- Ne peut pas sauvegarder, créer ou rejoindre un voyage
- Doit créer un compte pour toute action persistante

### 3.2 Utilisateur connecté

- Peut utiliser le mode Explore
- Peut sauvegarder des favoris
- Peut créer un voyage
- Peut rejoindre un voyage via un lien d’invitation
- Dispose d’un espace personnel

### 3.3 Organisateur

Dans un voyage donné, l’organisateur :

- crée le voyage,
- définit le cadre provisoire initial,
- génère et partage le lien d’invitation,
- peut modifier les paramètres du voyage,
- peut retirer un membre du voyage,
- peut ajouter manuellement une annonce via URL,
- peut marquer une annonce comme choix final.

L’organisateur est aussi un membre actif du voyage : ses critères et ses votes comptent dans les calculs.

### 3.4 Membre

Dans un voyage donné, un membre :

- rejoint via un lien d’invitation,
- renseigne ses critères personnels,
- consulte le catalogue compatible,
- ajoute des annonces à la sélection commune,
- vote sur les annonces sélectionnées.

---

## 4. Compte utilisateur

### 4.1 Création de compte

- Email + mot de passe
- Validation email obligatoire
- Pseudo unique, visible dans les voyages
- Longueur du pseudo : **3 à 20 caractères**
- Avatar généré automatiquement à partir du pseudo
- Avatar personnalisable
- Connexion Google OAuth : optionnelle dans le MVP

### 4.2 Espace personnel

#### Mes voyages
- Liste des voyages créés et rejoints
- Tri par date de dernière activité

#### Mes favoris
- Liste des annonces sauvegardées en mode Explore
- Possibilité de proposer un favori dans un voyage existant

#### Paramètres
- Modifier email
- Modifier mot de passe
- Modifier pseudo
- Modifier avatar
- Supprimer son compte

---

## 5. Mode Explore

### 5.1 Objectif

Le mode Explore permet à un utilisateur connecté de chercher des logements seul, sans créer immédiatement de voyage.

### 5.2 Formulaire de recherche

L’utilisateur peut renseigner :

- destination
- dates
- budget total ou budget indicatif
- nombre de voyageurs

### 5.3 Résultats

Le catalogue affiche une liste d’annonces avec pour chaque carte :

- photo principale
- titre
- source
- localisation
- prix
- capacité
- lien vers l’annonce source
- bouton favori

### 5.4 Actions possibles

Depuis le mode Explore, l’utilisateur peut :

- consulter une annonce,
- l’ouvrir sur la source,
- l’ajouter à ses favoris,
- créer un voyage à partir d’une annonce,
- créer un voyage à partir d’une recherche.

### 5.5 Utilisateur non connecté

Un utilisateur non connecté peut voir un aperçu limité du mode Explore :

- jusqu’à 3 annonces maximum,
- contenu partiellement masqué ou flouté,
- appel à l’action pour créer un compte.

---

## 6. Création d’un voyage

### 6.1 Initialisation

Un voyage est créé par un utilisateur connecté.

Lors de la création, l’organisateur définit un **cadre provisoire** contenant :

- nom du voyage
- destination ou liste courte de destinations envisagées
- dates envisagées
- budget estimatif
- nombre de voyageurs attendus

### 6.2 Nature du cadre provisoire

Le cadre provisoire :

- sert de point de départ,
- est visible immédiatement par les membres,
- peut être modifié par l’organisateur,
- n’est pas un brouillon.

### 6.3 Résultat de création

Une fois le voyage créé :

- l’organisateur accède au dashboard du voyage,
- un lien d’invitation unique est généré,
- le voyage apparaît dans “Mes voyages”.

---

## 7. Invitation et adhésion au voyage

### 7.1 Lien d’invitation

Chaque voyage dispose d’un lien d’invitation unique.

Toute personne possédant ce lien peut :

- créer un compte puis rejoindre le voyage,
- ou se connecter puis rejoindre le voyage.

### 7.2 Règles d’entrée

- un compte ne peut rejoindre qu’une seule fois un même voyage,
- un membre retiré par l’organisateur ne redevient pas actif automatiquement,
- l’organisateur peut réautoriser son retour si ce cas est géré.

### 7.3 Nombre de voyageurs attendus

Le voyage contient un champ **voyageurs attendus** défini par l’organisateur.

Dans le MVP :
- ce nombre sert de référence pour les calculs de capacité et de prix par personne,
- il n’est **pas modifié automatiquement** lors de l’arrivée d’un nouveau membre,
- l’organisateur est notifié si le nombre de membres actifs dépasse ou atteint la capacité prévue.

---

## 8. Dashboard du voyage

### 8.1 Objectif

Le dashboard du voyage est la vue principale d’un voyage collaboratif.

Il centralise :

- le cadre provisoire,
- les membres,
- l’état de complétion des critères,
- le catalogue d’annonces,
- la sélection commune,
- le podium,
- l’action finale de réservation.

### 8.2 Sections principales

#### En-tête du voyage
- nom du voyage
- destination(s)
- dates
- budget estimatif
- voyageurs attendus

#### Bloc membres
- liste des membres
- statut de chaque membre
- date de dernière activité si disponible

#### Bloc catalogue
- liste des annonces compatibles ou proches

#### Bloc sélection commune
- annonces retenues par le groupe

#### Bloc podium
- top des annonces selon les votes

---

## 9. Statuts des membres

Chaque membre d’un voyage dispose d’un statut.

### 9.1 Statuts

- **Nouveau** : vient de rejoindre, n’a pas commencé à renseigner ses critères
- **En cours** : a commencé mais n’a pas terminé ses critères
- **Actif** : a terminé ses critères et peut participer pleinement
- **Parti** : a été retiré du voyage ou a quitté le voyage

### 9.2 Effets métier

#### Nouveau / En cours
- visible dans la liste des membres
- non inclus dans les calculs collectifs
- accès en lecture au voyage
- ne peut pas voter
- ne peut pas ajouter à la sélection commune

#### Actif
- inclus dans les calculs collectifs
- peut voter
- peut ajouter une annonce à la sélection commune

#### Parti
- n’est plus inclus dans les calculs
- n’a plus d’action active dans le voyage
- son historique peut être conservé à des fins de traçabilité

---

## 10. Critères personnels

### 10.1 Saisie des critères

Chaque membre renseigne ses critères personnels via un parcours en 2 étapes.

### 10.2 Étape 1 — Disponibilités et destination

Le membre renseigne :

- ses dates disponibles,
- sa ou ses destinations acceptées.

### 10.3 Étape 2 — Budget

Le membre renseigne :

- son budget maximal souhaité.

### 10.4 Validation

Une fois les 2 étapes validées :

- le membre passe au statut **Actif**,
- ses critères sont intégrés aux calculs collectifs.

### 10.5 Modification ultérieure

Un membre actif peut modifier ses critères à tout moment.

Lorsqu’il le fait :
- les calculs collectifs sont mis à jour,
- les annonces devenues incompatibles sont réévaluées,
- le classement peut être recalculé.

---

## 11. Critères collectifs

### 11.1 Principe

Les critères collectifs sont calculés à partir des **membres Actifs** uniquement.

Ils servent à déterminer quelles annonces sont :

- strictement compatibles,
- compatibles avec flexibilité,
- non compatibles.

### 11.2 Dates

#### Compatibilité stricte
Les dates sont compatibles s’il existe une intersection commune des disponibilités des membres actifs.

#### Compatibilité avec flexibilité
S’il n’existe pas d’intersection stricte, Tripr peut élargir la recherche dans une fenêtre de **± 3 jours** autour des disponibilités déclarées afin d’identifier des opportunités de convergence.

Ces résultats doivent être présentés comme :
- **compatibles avec flexibilité**,
- et non comme des dates pleinement validées.

### 11.3 Destinations

Une annonce est strictement compatible si sa destination appartient à l’ensemble des destinations acceptées collectivement.

Si aucune destination commune n’existe, Tripr peut afficher des résultats proches ou alternatifs comme suggestions, mais ils ne sont pas considérés comme strictement compatibles.

### 11.4 Budget

Le budget collectif repose sur la somme des budgets maximaux déclarés par les membres actifs.

\[
Budget\_Collectif = \sum Budget\_max\_des\_membres\_actifs
\]

Une annonce est considérée comme budgétairement compatible si :

\[
Prix\_Total\_Annonce \le Budget\_Collectif
\]

Le prix par personne affiché est indicatif :

\[
Prix\_par\_personne = \frac{Prix\_Total\_Annonce}{Voyageurs\_attendus}
\]

Tripr n’impose pas un partage strictement égalitaire du coût entre les membres.

### 11.5 Capacité

Une annonce est compatible en capacité si :

\[
Capacité\_annonce \ge Voyageurs\_attendus
\]

---

## 12. Catalogue d’annonces

### 12.1 Objectif

Le catalogue regroupe les annonces disponibles pour un voyage donné, selon le cadre du voyage et les critères collectifs.

### 12.2 Contenu d’une carte annonce

Chaque carte affiche :

- photo principale
- titre
- source
- destination
- prix total
- prix indicatif par personne
- capacité
- statut de compatibilité
- bouton d’ouverture de la source
- bouton “Ajouter à la sélection”

### 12.3 Statuts de compatibilité

Une annonce peut être :

- **Compatible strictement**
- **Compatible avec flexibilité**
- **Non compatible**

### 12.4 Annonces non compatibles

Les annonces non compatibles peuvent être visibles dans certaines vues avec indication explicite de la raison :

- budget
- capacité
- dates
- destination

### 12.5 Aucune annonce compatible

Si aucune annonce n’est compatible, l’interface affiche :

- un message explicatif,
- les critères les plus restrictifs,
- une action “Voir les annonces proches”.

Cette action peut :
- ignorer temporairement le budget,
- ou élargir les dates dans la limite définie.

---

## 13. Fiabilité des données d’annonce

### 13.1 Principe

Les annonces proviennent de sources externes. Certaines informations peuvent évoluer ou devenir indisponibles.

### 13.2 Données de fraîcheur

Chaque annonce peut contenir :

- date de dernière vérification,
- statut de disponibilité des données.

### 13.3 Statuts recommandés

- **Fraîche**
- **À vérifier**
- **Indisponible**
- **Supprimée par la source**

### 13.4 Affichage

Si une donnée est partielle ou ancienne, Tripr affiche un message explicite indiquant que :

- les informations sont indicatives,
- la vérification finale se fait sur le site source.

---

## 14. Ajout manuel d’annonce par URL

### 14.1 Règle

Seul l’organisateur peut ajouter manuellement une annonce via URL.

### 14.2 Parcours

1. L’organisateur clique sur “Ajouter manuellement”
2. Il colle une URL supportée
3. Tripr analyse l’URL et tente d’extraire les données
4. Une prévisualisation est affichée
5. L’organisateur confirme l’ajout

### 14.3 Résultat

L’annonce ajoutée :

- rejoint le catalogue du voyage,
- peut être ajoutée à la sélection commune,
- reste soumise aux règles de compatibilité.

### 14.4 Cas d’erreur

Si l’URL n’est pas supportée ou si l’extraction échoue :

- message d’erreur explicite,
- aucune annonce n’est créée,
- l’organisateur est invité à réessayer.

---

## 15. Sélection commune

### 15.1 Objectif

La sélection commune est la shortlist partagée du groupe.

Elle contient les annonces jugées suffisamment intéressantes pour être comparées et votées.

### 15.2 Ajout à la sélection

Un membre **Actif** peut ajouter une annonce compatible à la sélection commune.

L’organisateur peut également ajouter une annonce manuellement.

### 15.3 Retrait de la sélection

- l’organisateur peut retirer n’importe quelle annonce de la sélection,
- un membre peut retirer une annonce qu’il a lui-même proposée si cette règle est retenue,
- une annonce supprimée par la source peut être retirée automatiquement selon les règles définies.

### 15.4 Taille cible

Objectif produit : maintenir une sélection commune resserrée, idéalement entre **3 et 8 annonces**.

---

## 16. Votes et classement

### 16.1 Vote individuel

Chaque membre Actif peut voter sur chaque annonce de la sélection commune.

### 16.2 Échelle de vote

Échelle de 1 à 5 :

- **1** = fortement contre
- **2** = plutôt contre
- **3** = neutre
- **4** = plutôt pour
- **5** = très favorable

### 16.3 Conversion en score

Exemple de conversion possible :

- 1 → -2
- 2 → -1
- 3 → 0
- 4 → +1
- 5 → +2

### 16.4 Score brut

\[
Score\_brut = \sum Scores\_des\_votes
\]

### 16.5 Coefficient de participation

Pour favoriser le consensus collectif, Tripr applique un coefficient de participation :

\[
Coefficient\_participation = \frac{Nombre\_de\_votants}{Nombre\_de\_membres\_actifs}
\]

### 16.6 Score pondéré

\[
Score\_pondéré = Score\_brut \times Coefficient\_participation
\]

### 16.7 Podium

Le podium affiche les annonces les mieux classées selon le score pondéré.

Par défaut :
- Top 3 des annonces,
- mise à jour après chaque vote ou recalcul des critères.

---

## 17. Décision finale

### 17.1 Objectif

Tripr aide le groupe à converger, mais la réservation finale se fait sur le site source.

### 17.2 Marquage du choix final

Seul l’organisateur peut marquer une annonce comme :

- **Choix du groupe**

### 17.3 Effets

Quand une annonce est marquée comme choix du groupe :

- elle est mise en avant dans le voyage,
- le voyage passe en statut **Décision prise**,
- le bouton principal devient “Réserver sur la source”.

### 17.4 Réservation

Le clic sur “Réserver” redirige vers le site source de l’annonce.

Tripr ne gère pas le paiement ni la réservation elle-même.

---

## 18. Statuts du voyage

Chaque voyage dispose d’un statut global.

### 18.1 Statuts

- **Actif** : voyage en cours de construction
- **En décision** : plusieurs annonces sont en sélection et des votes sont en cours
- **Décision prise** : une annonce a été choisie
- **Archivé** : voyage terminé ou fermé
- **Annulé** : voyage abandonné

### 18.2 Transitions

Les transitions peuvent être automatiques ou déclenchées par l’organisateur selon les règles métier retenues.

---

## 19. Notifications

### 19.1 Canaux MVP

Dans le MVP, Tripr utilise uniquement :

- **notifications in-app**
- **emails essentiels**

### 19.2 Notifications in-app

Tripr peut notifier :

- arrivée d’un nouveau membre,
- nouvelle annonce ajoutée à la sélection,
- modification du cadre provisoire,
- changement important du podium,
- annonce devenue incompatible,
- annonce supprimée par la source.

### 19.3 Emails essentiels

Tripr peut envoyer :

- email de validation de compte,
- email d’invitation à rejoindre un voyage,
- relance pour compléter ses critères,
- notification de modification importante du voyage,
- rappel qu’une décision a été prise.

---

## 20. Gestion des annonces supprimées ou indisponibles

### 20.1 Détection

Lors d’un rafraîchissement de données, Tripr peut détecter qu’une annonce :

- n’existe plus,
- n’est plus accessible,
- ou ne renvoie plus suffisamment de données.

### 20.2 Effets

Dans ce cas :

- l’annonce reçoit un badge explicite,
- elle peut rester visible temporairement à titre informatif,
- elle peut être retirée automatiquement de la sélection commune après un délai défini,
- l’organisateur peut la retirer immédiatement.

---

## 21. Cas limites et gestion d’erreurs

### 21.1 Voyage solo

Le voyage fonctionne avec un seul membre actif.

Dans ce cas :
- les critères collectifs sont ceux de l’organisateur,
- la sélection et le vote restent possibles.

### 21.2 Membre dormant

Un membre qui n’a jamais terminé ses critères :

- reste au statut **Nouveau** ou **En cours**,
- n’est pas inclus dans les calculs,
- peut consulter certaines informations en lecture seule,
- ne peut pas voter,
- reçoit une relance automatique à **J + 1** puis **J + 3** après son arrivée.

### 21.3 Aucune annonce compatible

Tripr affiche :

- un écran vide explicatif,
- les causes probables,
- une action de relance vers des annonces proches.

### 21.4 Annonce source supprimée

Tripr affiche :

- un badge d’indisponibilité,
- un message d’explication,
- et permet à l’organisateur de la retirer.

### 21.5 Erreur de synchronisation ou de recalcul

Si un recalcul modifie les résultats pendant qu’un membre consulte le voyage :

- l’interface doit refléter l’état le plus récent,
- les votes et les statuts affichés doivent être rafraîchis proprement,
- un message d’information peut prévenir que certaines données ont été mises à jour.

---

## 22. Parcours clés

### Parcours A — Je cherche, je trouve, je partage

1. Arrivée sur la landing page
2. Clic sur “Trouver un logement”
3. Recherche en mode Explore
4. Consultation du catalogue
5. Ajout d’une annonce en favori
6. Clic sur “Créer un voyage”
7. Préremplissage du cadre
8. Partage du lien d’invitation

### Parcours B — On m’a invité

1. Réception d’un lien d’invitation
2. Création de compte ou connexion
3. Arrivée sur le dashboard du voyage
4. Visualisation du cadre provisoire
5. Complétion du wizard en 2 étapes
6. Passage au statut Actif
7. Consultation du catalogue
8. Ajout d’une annonce à la sélection
9. Vote

### Parcours C — On converge

1. Plusieurs annonces sont en sélection commune
2. Les membres votent
3. Le podium se met à jour
4. Une annonce se détache
5. L’organisateur marque le choix final
6. Le groupe est redirigé vers la réservation sur la source

### Parcours D — Ajout manuel d’une annonce

1. L’organisateur trouve une annonce intéressante hors catalogue
2. Il copie l’URL
3. Il utilise “Ajouter manuellement”
4. Tripr extrait les données
5. Il valide l’ajout
6. L’annonce rejoint le catalogue puis la sélection

---

## 23. Terminologie et lexique

### 23.1 Termes à utiliser

- **Voyage** : projet collaboratif
- **Organisateur** : créateur du voyage
- **Membre** : utilisateur participant au voyage
- **Cadre provisoire** : contraintes initiales définies par l’organisateur
- **Voyageurs attendus** : nombre total de personnes prévues dans le logement
- **Budget collectif** : somme des budgets individuels des membres actifs
- **Catalogue** : liste des annonces affichées
- **Sélection commune** : shortlist d’annonces retenues
- **Podium** : classement des meilleures annonces
- **Critères collectifs** : règles issues des préférences des membres actifs

### 23.2 Distinction importante

- **Membre** = compte utilisateur participant au voyage
- **Voyageur** = personne physique prévue dans le logement

Dans le MVP, sauf indication contraire, Tripr peut fonctionner avec l’hypothèse simplifiée :

\[
1 \, membre = 1 \, voyageur
\]

Si cette hypothèse n’est pas retenue, une évolution fonctionnelle ultérieure devra gérer les voyageurs représentés par un membre.

### 23.3 Termes à éviter

- brouillon
- profils fictifs
- invités fantômes
- places nominatives

---

## 24. KPIs MVP

### 24.1 KPIs d’activation

- Temps moyen de remplissage des étapes 1 + 2 inférieur à 60 secondes
- Taux de complétion des critères parmi les invités supérieur à 70 %

### 24.2 KPIs de conversion

- Taux de conversion Explore → Voyage créé supérieur à 15 %
- Pourcentage de voyages avec au moins 3 membres Actifs
- Pourcentage de voyages avec au moins 1 annonce en sélection commune

### 24.3 KPIs de convergence

- Nombre moyen d’annonces dans la sélection commune au moment de la décision : entre 3 et 8
- Temps médian entre création du voyage et première contribution d’un membre
- Temps médian entre création du voyage et choix final
- Taux de participation au vote des membres Actifs

### 24.4 KPI de performance

- Temps de recalcul des critères collectifs inférieur à 2 secondes perçues côté utilisateur