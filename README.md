# 📝 **EXERCICE FIL ROUGE – “Café Campus Connecté”**

L’Université souhaite moderniser la gestion de son espace de coworking, **Café Campus Connecté**, un lieu où les étudiants peuvent réserver des salles, commander des boissons et participer à des événements (ateliers, clubs, révisions collectives).

Tu dois modéliser une partie du système d’information à partir de l’expression de besoins suivante.

---

# 📌 **1. Expression de besoins**

Le Café Campus Connecté propose trois services principaux :

### **A. Réservation de salles de travail**

* Un étudiant authentifié peut consulter les salles disponibles.
* Il peut réserver une salle pour un créneau précis.
* Le système doit vérifier les disponibilités avant de valider la réservation.
* L’étudiant reçoit une confirmation.
* Un administrateur peut annuler une réservation.

### **B. Commande de boissons en ligne**

* Les étudiants peuvent consulter le menu.
* Ils peuvent ajouter des boissons à leur panier et passer commande.
* Une fois la commande validée, le barista reçoit la demande.
* Le barista prépare la commande et notifie l’étudiant lorsqu’elle est prête.
* L’étudiant vient récupérer sa boisson.

### **C. Inscription à des événements**

* Les étudiants peuvent consulter la liste des événements à venir.
* Ils peuvent s’inscrire s’il reste des places.
* L’organisateur de l’événement reçoit la liste des participants.

### Contraintes générales :

* L’accès aux fonctionnalités nécessite une authentification.
* Le système doit tenir un historique des réservations, commandes et inscriptions.
* Les opérations doivent rester simples, rapides et compréhensibles.

---

# 🎯 **Travail demandé**

Vous allez étudiants doivent produire **4 diagrammes**, chacun centré sur une seule fonctionnalité choisie parmi les trois.

Ci-dessous la **consigne pédagogique complète** :

---

## **1. Diagramme de cas d’utilisation**

**Objectif pédagogique :** identifier clairement acteurs + fonctionnalités.

Travail demandé :

* Identifier tous les acteurs (Étudiant, Administrateur, Barista, Organisateur).
* Définir les cas d’utilisation pour *une fonctionnalité principale* (au choix) :

  * réserver une salle
  * passer une commande
  * s’inscrire à un événement
* Délimiter le système (rectangle).
* Utiliser include/extend si pertinent (ex : *S’authentifier* peut être un include).

Critères importants :

* lisible en < 20 secondes
* pas de détails techniques
* acteurs = rôles, pas personnes

---

## **2. Diagramme d’activité**

**Objectif pédagogique :** décrire un processus fonctionnel étape par étape.

Travail demandé :

* Décrire le déroulement complet d’une action clé, par exemple :

  * “Réserver une salle”
  * “Passer une commande de boisson”
  * “S’inscrire à un événement”
* Inclure :

  * 1 décision
  * 1 fork + join pour du parallélisme si cohérent
    (ex : sur une commande : préparation boisson // notification)

Exemple attendu :

* début → authentification → choix → validation → confirmation → fin

---

## **3. Diagramme de séquence**

**Objectif pédagogique :** représenter les échanges entre objets/systèmes.

Travail demandé :

* Séquence correspondant au même cas que l'activité
* Inclure au minimum :

  * 4 lifelines (ex : Étudiant, Système, ServiceCommande, Barista)
  * 5 messages dans l’ordre logique
* Messages simples et fonctionnels (pas de JWT, pas de DB).

---

## **4. Diagramme de classes**

**Objectif pédagogique :** structurer le domaine métier.

Travail demandé :

* Définir les classes nécessaires pour *l’ensemble du domaine*, ou au minimum pour la fonctionnalité choisie.
* Classes minimales possibles :

  * Étudiant
  * Salle / Réservation
  * Boisson / Commande / LigneCommande
  * Événement / Inscription
  * Utilisateur (si héritage pertinent)

Inclure :

* au moins 5 classes
* au moins 4 associations
* une composition ou agrégation
* cardinalités obligatoires (1..*, 0..1, …)


