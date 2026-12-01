# Persona : newsletter d'actualités personnalisée

Projet scolaire d'IA et d'automatisation (Epitech Nancy), réalisé en binôme.

## Présentation

L'utilisateur s'inscrit en discutant avec un chatbot **n8n**, choisit ses centres d'intérêt, ses jours et son heure d'envoi, puis reçoit sa newsletter par e-mail.

## Problématique

Recevoir uniquement les actualités qui intéressent chaque personne, au moment voulu, sans envoyer de données à un service d'IA externe.

## Objectif

Automatiser l'inscription, la vérification de l'adresse, la sélection des articles, leur résumé et l'envoi.

## Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| Inscription | E-mail, centres d'intérêt, jours et heure, avec validation des saisies |
| Vérification de l'e-mail | Code à 5 chiffres, 10 minutes, 3 essais |
| Consentement RGPD | Demandé avant tout enregistrement ; date conservée |
| Désabonnement | Après vérification de l'e-mail ; suppression des données |
| Sélection | Flux RSS Le Monde, France 24 et Numerama ; 3 articles au maximum, les plus récents à défaut de correspondance |
| Résumés | Rédigés par Ollama en local ; les liens sont ajoutés par le code |
| Envoi programmé | Vérification chaque minute de l'heure et du jour |

## Technologies

n8n auto-hébergé, Docker Compose, Ollama (`granite3.1-moe:3b`), nœuds de code JavaScript, SMTP.

## Architecture

| Workflow | Rôle |
|---|---|
| `workflows/Persona-Inscription.json` | Chatbot : inscription, vérification, consentement, désabonnement |
| `workflows/Persona-Envoi.json` | Sélection des abonnés, collecte, résumés et envoi |
| `workflows/Persona-Chat.json` | Prototype d'agent pour les messages libres, non nécessaire au fonctionnement |

L'inscription et la vérification reposent sur des nœuds déterministes : un message malveillant ne peut pas amener le modèle à modifier des données.

## Mon rôle

- **Moi :** chatbot d'inscription et de désabonnement, base de données, consentement RGPD, envoi programmé, résumés des articles.
- **Mon binôme :** vérification de l'e-mail par code.

## Difficultés rencontrées et solutions

| Difficulté | Solution |
|---|---|
| n8n tourne dans un conteneur et ne voit pas `localhost` | Accès à Ollama par `host.docker.internal` |
| Filtre d'envoi peu fiable | Heure et jour calculés dans le nœud de code, saisies normalisées |
| Consentement ambigu | Refus par défaut tant que l'accord n'est pas explicite |
| Risque d'adresses web inventées par le modèle | Liens ajoutés par le code, jamais par le modèle |

## Installation

Prérequis : Docker Desktop, Ollama sur la machine hôte et un compte Gmail avec la validation en deux étapes.

1. Copiez `.env.example` en `.env` et remplacez les deux valeurs par de longues chaînes aléatoires. Ne versionnez jamais `.env`.
2. Lancez n8n : `docker compose up -d`, puis ouvrez <http://localhost:5678>. N'utilisez pas `docker compose down -v`, qui supprime les données.
3. Téléchargez le modèle : `ollama pull granite3.1-moe:3b`.
4. Créez deux Data tables :

   **`persona_users`** : `email` (String), `interets` (String), `jour_envoi` (String), `heure_envoi` (String), `fuseau_horaire` (String), `abonne` (Boolean), `date_consentement` (Date).

   **`persona-verifications`** : `email` (String), `status` (String), `code_hash` (String), `expires_at` (Date), `attempts` (Number).

5. Créez les credentials :
   - **Ollama** : URL `http://host.docker.internal:11434` ;
   - **SMTP** : `smtp.gmail.com`, port `465`, SSL/TLS, avec un mot de passe d'application.
6. Importez les fichiers de `workflows/`. Dans chaque nœud **Data Table**, **Send Email** et **Ollama**, resélectionnez la table ou le credential. Remplacez `VOTRE_ADRESSE@gmail.com` dans les nœuds d'envoi.
7. Publiez le workflow `Persona-Envoi` pour activer l'envoi programmé.

## Utilisation

Ouvrez `Persona-Inscription`, cliquez sur **Open chat**, choisissez de vous inscrire ou de vous désabonner et répondez aux questions. Pour une démonstration, choisissez une heure deux minutes plus tard et le jour même.

## Sécurité et RGPD

Codes générés de façon cryptographique et stockés sous forme d'empreinte HMAC, expiration et nombre d'essais limités, collecte minimale, effacement au désabonnement, traitement local du modèle d'IA. L'envoi des e-mails passe par Gmail.

## Captures d'écran

Aucune pour le moment.

## Perspectives d'amélioration

- Fuseau horaire au choix (fixé à `Europe/Paris`) ;
- fixer la version de l'image n8n au lieu de `latest` ;
- ajouter des sources et améliorer la correspondance avec les centres d'intérêt ;
- journaliser les échecs d'envoi.
