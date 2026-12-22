# Analyse de fichiers Logs avec la stack ELK

## 1. Présentation du projet

Ce mini-projet consiste à mettre en place une solution d'analyse et de visualisation de fichiers Logs d'une application de gestion des ressources humaines (RH), en utilisant la stack ELK (Elasticsearch, Logstash et Kibana).

Les fichiers Logs contiennent des informations importantes sur l'activité de l'application, telles que les événements, les messages d'information, les erreurs et les requêtes SQL.

L'objectif est d'automatiser la collecte, le traitement, le stockage et l'analyse de ces données afin de faciliter la surveillance de l'application et la détection des erreurs.

## 2. Objectifs

- Collecter les fichiers Logs de l'application RH.
- Analyser et structurer les informations contenues dans les Logs.
- Extraire les dates, les applications, les niveaux de messages, les utilisateurs, les threads et les modules.
- Gérer différents formats de dates présents dans les fichiers Logs.
- Détecter les erreurs de niveau ERROR.
- Extraire les requêtes SQL présentes dans les messages.
- Stocker les données traitées dans Elasticsearch.
- Créer des recherches, des visualisations et un Dashboard avec Kibana.

## 3. Technologies utilisées

- **Elasticsearch 8.15.5 :** stockage, indexation et recherche des données.
- **Logstash 8.15.5 :** collecte, traitement et transformation des fichiers Logs.
- **Kibana 8.15.5 :** recherche, analyse et visualisation des données.
- **Docker Compose :** lancement et gestion des différents services.
- **Grok :** extraction des informations à partir des lignes Logs.
- **Ruby :** conversion et normalisation des dates.
- **Kibana Lens :** création des visualisations et du Dashboard.

## 4. Architecture du projet

Le projet repose sur un pipeline de traitement composé de trois étapes :

1. **Input :** lecture des fichiers Logs à partir du répertoire dédié et regroupement des messages multilignes.
2. **Filter :** analyse, extraction et nettoyage des informations avec Grok, Ruby, Date et Mutate.
3. **Output :** envoi des données structurées vers Elasticsearch dans l'index `hr-logs`.

### Flux de traitement

Fichiers Logs → Logstash → Elasticsearch → Kibana

## 5. Traitement des Logs

Le fichier `logstash.conf` contient la configuration du pipeline Logstash.

Les principales opérations réalisées sont :

- Lecture des fichiers Logs de l'application RH.
- Regroupement des lignes appartenant à un même événement avec le codec Multiline.
- Extraction des champs avec Grok : date, application, niveau, thread, utilisateur, module et message.
- Prise en charge de deux formats de dates différents.
- Conversion des dates au format reconnu par Elasticsearch grâce au filtre Date.
- Conversion des mois français en valeurs numériques avec Ruby.
- Nettoyage et normalisation des champs avec Mutate.
- Détection des erreurs lorsque le niveau est ERROR, avec ajout du tag `error_log`.
- Extraction des requêtes SQL : SELECT, INSERT, UPDATE et DELETE, avec ajout du tag `sql_query`.

Les données traitées sont envoyées vers Elasticsearch dans l'index `hr-logs`.

## 6. Lancement du projet

### Prérequis

- Docker Desktop installé et démarré.
- Docker Compose disponible.
- Fichiers Logs placés dans le répertoire `logs`.

### Démarrer les services

À partir du répertoire du projet, exécuter :

```bash
docker compose up -d
```

### Vérifier les services

Elasticsearch :

```text
http://localhost:9200
```

Kibana :

```text
http://localhost:5601
```

### Consulter les conteneurs

```bash
docker compose ps
```

### Consulter les logs de Logstash

```bash
docker compose logs -f logstash
```

### Arrêter les services

```bash
docker compose down
```

## 7. Analyse et visualisation avec Kibana

Après l'indexation des données dans Elasticsearch, une Data View nommée `hr-logs` a été créée dans Kibana, en utilisant le champ temporel `@timestamp`.

Deux recherches principales ont été enregistrées dans Discover :

- **Liste des erreurs :** affichage des Logs dont le niveau est ERROR.
- **Liste des requêtes SQL :** affichage des requêtes SQL extraites à partir des messages.

Quatre visualisations ont été réalisées avec Kibana Lens :

- **Logs par niveau :** répartition des Logs selon leur niveau (INFO, TRACE, DEBUG, FINE et ERROR).
- **Nombre total des erreurs :** affichage du nombre d'erreurs détectées.
- **Évolution des erreurs :** représentation de l'évolution des erreurs dans le temps.
- **Top modules :** identification des modules générant le plus de Logs.

Ces visualisations, accompagnées des deux listes détaillées des erreurs et des requêtes SQL, ont été regroupées dans un Dashboard nommé **HR Application Logs Monitoring**, composé de six panneaux.

## 8. Résultats obtenus

L'analyse des fichiers Logs a permis de :

- Centraliser les données de l'application RH dans Elasticsearch.
- Identifier les différents niveaux de messages et leur répartition.
- Détecter les erreurs de l'application, notamment `NoClassDefFoundError` et `NullPointerException`.
- Suivre l'évolution des erreurs dans le temps.
- Identifier les modules générant le plus de Logs.
- Extraire et consulter les requêtes SQL présentes dans les fichiers Logs.
- Regrouper les principales informations dans un Dashboard interactif pour faciliter la surveillance de l'application.

## 9. Captures d'écran du projet

## 9.1 Dashbord du projet

Le Dashboard présente une vue globale de l'activité de l'application RH, avec les principales statistiques et visualisations.

![alt text](screenshots/Dashbord.png)

## 9. Auteur

Projet académique réalisé dans le cadre de l'atelier Bases de Données Avancées.