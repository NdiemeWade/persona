# Projet personna 
## Comprendre et cadrer le projet

### A propos
Le projet Persona consiste ├á cr├®er un syst├¿me automatis├® de newsletters personnalis├®es, enti├¿rement pilot├® par un chatbot, gr├óce ├á n8n.

Il faudra construire produit fonctionnel, capable de g├®rer plusieurs utilisateurs, de m├®moriser leurs pr├®f├®rences, de prot├®ger leurs donn├®es et de leur envoyer automatiquement des actualit├®s pertinentes ├á l'heure qu'ils ont choisie.

### Fonctionnalit├®s obligatoires
Fonctionnalit├®s	                           (Ce qu'on doit construire)

- Inscription	                           (Un chatbot permettant de cr├®er un compte)
- V├®rification                             (email	Envoi d'un lien de confirmation avant activation)
- Pr├®f├®rences	                           (Enregistrement et modification des centres d'int├®r├¬t et horaires)
- Actualit├®s	                           (R├®cup├®ration de vraies actualit├®s r├®centes depuis plusieurs sources)
- Newsletter	                           (Envoi automatique d'actualit├®s personnalis├®es)
- S├®curit├®	                               (Chaque utilisateur acc├¿de uniquement ├á ses propres donn├®es)
- D├®sabonnement et suppression	           (Arr├¬t des newsletters et suppression des donn├®es sur demande)

### Parcours utilisateur 

1. D├®couverte du chatbot
L'utilisateur ouvre Persona et clique sur ┬½ S'inscrire ┬╗.
Bonjour ! Je souhaite m'inscrire.

2. Inscription
Persona demande son adresse email et cr├®e un compte en attente de validation.

3. V├®rification de l'email
L'utilisateur re├ºoit un lien par email et clique dessus pour activer son compte.
Votre compte est maintenant activ├® !

4. Personnalisation
L'utilisateur choisit ses centres d'int├®r├¬t et l'horaire de r├®ception.
IA, cybers├®curit├®, sport, chaque jour ├á 8 h.

5. Recherche des actualit├®s
Persona r├®cup├¿re des articles r├®cents de plusieurs sources fiables et s├®lectionne ceux qui correspondent aux pr├®f├®rences.
3 actualit├®s pertinentes s├®lectionn├®es.

6. R├®ception de la newsletter
├Ç l'heure choisie, Persona envoie automatiquement une newsletter personnalis├®e avec les liens des articles.
Votre newsletter du jour est arriv├®e !

7. Gestion du compte
L'utilisateur peut modifier ses pr├®f├®rences, se d├®sabonner ou demander la suppression de ses donn├®es.
Je souhaite recevoir ma newsletter ├á 9 h.


### Fonctionnalit├®s secondaires
- choix du language ou du theme
- faire des resum├®s pour chaque article ├á la demande
- plus d'options sur la reception des newsletters (nombre d'articles min ou max, heures diff├®rentes en fonction de jours,...)
- historiques des newsletters

### Objectif final, produit ├á pr├®senter
un assistant conversationnel qui permet ├á un utilisateur de s'inscrire, de v├®rifier son adresse email, de personnaliser ses centres d'int├®r├¬t et de recevoir automatiquement une newsletter contenant de vraies actualit├®s r├®centes. Il peut g├®rer ses pr├®f├®rences et ses donn├®es en toute s├®curit├®. L'ensemble du processus est automatis├®.


------------------------------------------------------

## D├®couverte technique et installer n8n

### N8N: 
un outil d'automatisation qui permet de connecter plusieurs services et d'ex├®cuter des actions automatiquement.
En creant un workflow, qui fonctionne avec differents nodes ou ├®tapes et avoir des automatisations de taches

### Acces et initialisation :
- creation image docker, fichier docker-compose.yml

services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n_automation
    restart: unless-stopped

    ports:
      - "127.0.0.1:5678:5678"

    volumes:
      - n8n_data:/home/node/.n8n

    environment:
      - GENERIC_TIMEZONE=Europe/Paris
      - TZ=Europe/Paris
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}

volumes:
  n8n_data:


- D├®marrer n8n avec : docker compose up -d
- Acc├®der ├á l'interface via http://localhost:5678
- Cr├®er un compte administrateur lors du premier lancement
- Se connecter et cr├®er un premier workflow
- Configurer les n┼ôuds n├®cessaires aux automatisations de Persona


-----------------------------------------------------------------

## Conception de l'architecture

### Differents workflows importants

1. Workflow d'inscription et de v├®rification email
Permet ├á un nouvel utilisateur de s'inscrire depuis le chatbot. Son compte est cr├®├® avec un statut en attente, puis un email de v├®rification est envoy├®. Le compte est activ├® uniquement apr├¿s validation du lien.
D├®clencheur : demande d'inscription ou clic sur le lien de v├®rification.

2. Workflow de gestion des pr├®f├®rences
Permet ├á l'utilisateur authentifi├® d'enregistrer et de modifier ses centres d'int├®r├¬t, la fr├®quence et l'heure de r├®ception de sa newsletter.
D├®clencheur : message envoy├® au chatbot.

3. Workflow de r├®cup├®ration des actualit├®s
R├®cup├¿re de vrais articles r├®cents depuis plusieurs sources RSS ou API, ├®limine les doublons et conserve les informations utiles : titre, date, source, lien et r├®sum├®.
D├®clencheur : planification automatique.

4. Workflow de g├®n├®ration et d'envoi de newsletter
S├®lectionne les actualit├®s correspondant aux int├®r├¬ts de chaque utilisateur, construit une newsletter personnalis├®e et l'envoie automatiquement ├á l'horaire choisi.
D├®clencheur : Schedule Trigger, avec v├®rification des horaires et abonnements.

5. Workflow de gestion du compte et des donn├®es
Permet ├á l'utilisateur authentifi├® de se d├®sabonner ou de demander la suppression de ses donn├®es. Il v├®rifie son identit├® avant toute op├®ration sensible.
D├®clencheur : demande utilisateur ou lien s├®curis├® de d├®sabonnement.
