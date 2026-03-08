# Spécification Fonctionnelle — Tripr

---

## 1. Vision produit

Application permettant à un groupe d'amis d'organiser un voyage ensemble en centralisant les critères de chacun, en proposant des annonces compatibles, et en facilitant le choix collectif par un système de votes et de discussions.

---

## 2. Utilisateurs et rôles

### 2.1 Organisateur
- Crée le voyage
- Génère le lien d'invitation
- Peut inviter directement des membres existants depuis l'app
- A le pouvoir de décision finale (valider le logement choisi)

### 2.2 Membre
- Rejoint via le lien d'invitation ou via une invitation in-app
- Remplit ses critères personnels
- Vote, propose des annonces, participe aux discussions

### 2.3 Guest (visiteur)
- Accède au voyage via le lien d'invitation
- Pseudo aléatoire généré automatiquement (ex: "Voyageur_42")
- **Consultation uniquement** : voit les annonces, votes, discussions
- **Pour agir** (voter, proposer, remplir critères) → création de compte obligatoire
- Bandeau persistant : "Crée ton compte pour participer"

### 2.4 Visibilité pour l'organisateur
- Voir combien de personnes ont ouvert le lien vs créé un compte (pour relancer les traînards)

---

## 3. Parcours de création d'un voyage

### 3.1 Création
- Champs : titre du voyage, description (optionnelle)
- Génération d'un lien d'invitation unique et partageable

### 3.2 Invitation

| Méthode | Fonctionnement |
|---------|----------------|
| **Lien partageable** | L'organisateur copie le lien et le partage par ses propres moyens (SMS, WhatsApp, etc.) |
| **Invitation in-app** | Recherche d'un utilisateur existant dans l'application → invitation directe avec notification |

---

## 4. Critères personnels (flow conversationnel)

Format **un écran par question** façon Typeform. Une question, un champ, plein écran, indicateur de progression.

### 4.1 Étapes du flow

| Étape | Question | Format | Obligatoire |
|-------|----------|--------|-------------|
| 1 | Ville(s) souhaitée(s) | Sélection de villes (multi-choix) | Non (skip possible) |
| 2 | Budget max par nuit | Montant en € | Oui |
| 3 | Disponibilités | Plages date début → date fin (multi-lignes) | Oui |
| 4 | Durée souhaitée | Min nuits → Max nuits | Oui |

### 4.2 Règles
- Chaque membre remplit ses propres critères
- **Modifiables à tout moment**
- Toute modification déclenche un **recalcul du catalogue d'annonces compatibles**
- Si la modification impacte une annonce déjà sélectionnée par le groupe → changement d'état de l'annonce (voir section 7)

---

## 5. Critères collectifs (calcul automatique)

Le système croise les critères de tous les membres pour déterminer :

| Critère | Logique de calcul |
|---------|-------------------|
| Villes possibles | Intersection des villes choisies. Si un membre skip → il accepte toutes les villes |
| Budget collectif par nuit | Le minimum des budgets max de chaque membre |
| Dates possibles | Intersection des disponibilités de tous les membres |
| Durée possible | Intersection des fourchettes de durée |

### 5.1 Affichage
- Les critères collectifs sont affichés de manière transparente à tous les membres
- Chaque membre voit ce qui bloque et pourquoi (ex: "Budget limité à 120€/nuit à cause de Thomas")

---

## 6. Catalogue d'annonces compatibles

### 6.1 Source
- Scraping ou API des plateformes (Airbnb, Booking, etc.)
- Filtrage automatique selon les critères collectifs calculés

### 6.2 Affichage
- Liste de cards avec : photo, titre, prix/nuit, localisation, note, lien source
- Filtres et tri disponibles

### 6.3 Actions par annonce

| Action | Comportement |
|--------|-------------|
| **Voir l'annonce** | Ouvre le lien externe vers le site source (nouvel onglet) |
| **Proposer au groupe** | Déplace l'annonce dans la liste des annonces sélectionnées par le groupe |

---

## 7. Annonces sélectionnées par le groupe

### 7.1 Définition
- Annonces qu'un membre a proposées au groupe depuis le catalogue
- Espace dédié, distinct du catalogue

### 7.2 Fiche annonce détaillée

| Élément | Détail |
|---------|--------|
| Infos logement | Photo(s), titre, prix, capacité, note, localisation |
| Lien source | Vers le site original |
| Proposée par | Pseudo du membre |
| Statut | Disponible / Indisponible / Compromise |
| Conversation | Fil de messages dédié à cette annonce |
| Mon classement | Niveau tier list actuel (si classée) |

### 7.3 Statuts

| Statut | Signification | Qui peut changer |
|--------|--------------|-----------------|
| **Disponible** | Par défaut | — |
| **Indisponible** | Plus disponible sur la plateforme source | Organisateur ou membre qui a proposé |
| **Compromise** | Problème signalé (avis négatifs, doute…) | Tout membre |

Un statut dégradé (indisponible, compromise) est définitif — pas de retour en arrière.

### 7.4 Conversation

Popin de messagerie simple rattachée à l'annonce. Chaque membre peut envoyer un message. Fil chronologique.

### 7.5 Action tier list

Depuis la liste des annonces sélectionnées, chaque annonce a un **bouton d'action** permettant de l'envoyer dans un des 5 niveaux de la tier list personnelle. Si l'annonce est déjà classée, le bouton affiche son niveau actuel.

---

## 8. Tier list & Podium

### 8.1 Tier list personnelle

Chaque membre dispose de sa propre tier list avec 5 niveaux :

| Niveau | Signification |
|--------|--------------|
| 🤩 | Coup de cœur |
| 😊 | Très bien |
| 😐 | Pourquoi pas |
| 😕 | Bof |
| 👎 | Non merci |

**Interactions :**

- **Depuis les annonces sélectionnées** : bouton d'action → choisir un niveau → l'annonce est envoyée dans la tier list
- **Depuis la vue tier list** : drag & drop entre niveaux pour réorganiser
- Une annonce peut être retirée de la tier list (retour à l'état non classé)
- **Aucune obligation** de classer toutes les annonces — seules les annonces classées comptent dans le score

### 8.2 Calcul du score collectif

Chaque niveau donne des points :

| Niveau | Points |
|--------|--------|
| 🤩 | 5 |
| 😊 | 4 |
| 😐 | 3 |
| 😕 | 2 |
| 👎 | 1 |

Le score d'une annonce = somme des points de tous les membres qui l'ont classée.

### 8.3 Podium collectif

Vue résultat visible par tous les membres :

```
🥇 Annonce A — score 42
🥈 Annonce B — score 38
🥉 Annonce C — score 31
─────────────────────────
4. Annonce D — score 25
5. Annonce E — score 18
6. Annonce F — score 12
```

- **Top 3** : mis en avant visuellement (podium)
- **Le reste** : liste ordonnée par score décroissant en dessous
- Les annonces non classées par personne n'apparaissent pas au podium
- **Visibilité des tier lists individuelles** : privées. Seul le podium collectif est visible.

---

## 9. Notifications

### 9.1 Canaux
- **Email**
- **Push notification**

### 9.2 Événements déclencheurs

- Un membre a rejoint le voyage
- Un membre a été invité (invitation in-app)
- Un membre a proposé une annonce
- Un membre a voté
- Une annonce a changé de statut (compromise / indisponible)
- Un critère a été modifié par un membre
- L'organisateur a validé le choix final

---

## 10. Batch de vérification

### 10.1 Rôle
- Vérifier régulièrement la **disponibilité** et le **prix** des annonces sélectionnées par le groupe
- Mettre à jour les statuts en conséquence
- Déclencher les notifications si changement