# Analyse de fichiers Logs avec la stack ELK

## 1. Présentation du projet

Ce mini-projet consiste à mettre en place une solution d'analyse et de visualisation des fichiers Logs d'une application de gestion des ressources humaines (RH), en utilisant la stack **ELK (Elasticsearch, Logstash et Kibana)**.

Les fichiers Logs contiennent des informations importantes sur l'activité de l'application, notamment les événements, les messages d'information, les erreurs et les requêtes SQL.

L'objectif principal est d'automatiser la collecte, le traitement, le stockage et l'analyse de ces données afin de faciliter la surveillance de l'application et la détection des erreurs.

## 2. Objectifs du projet

- Collecter les fichiers Logs de l'application RH.
- Analyser et structurer les informations contenues dans les Logs.
- Extraire les dates, les applications, les niveaux de messages, les utilisateurs, les threads et les modules.
- Gérer les différents formats de dates présents dans les fichiers Logs.
- Détecter les erreurs de niveau `ERROR`.
- Extraire les requêtes SQL présentes dans les messages.
- Stocker les données traitées dans Elasticsearch.
- Créer des recherches, des visualisations et un Dashboard interactif avec Kibana.

## 3. Technologies utilisées

| Technologie | Version | Description |
|---|---|---|
| **Elasticsearch** | 8.15.5 | Stockage, indexation et recherche des données. |
| **Logstash** | 8.15.5 | Collecte, traitement et transformation des fichiers Logs. |
| **Kibana** | 8.15.5 | Recherche, analyse et visualisation des données. |
| **Docker Compose** | — | Lancement et gestion des différents services. |
| **Grok** | — | Extraction des informations à partir des lignes Logs. |
| **Ruby** | — | Conversion et normalisation des dates. |
| **Kibana Lens** | — | Création des visualisations et du Dashboard. |

## 4. Architecture du projet

Le projet repose sur un pipeline de traitement composé de trois étapes principales :

1. **Input :** lecture des fichiers Logs à partir du répertoire dédié et regroupement des messages multilignes.
2. **Filter :** analyse, extraction et nettoyage des informations à l'aide de Grok, Ruby, Date et Mutate.
3. **Output :** envoi des données structurées vers Elasticsearch dans l'index `hr-logs`.

### Flux de traitement

```text
Fichiers Logs
     |
     v
  Logstash
     |
     v
Elasticsearch
     |
     v
   Kibana
     |
     v
Visualisations et Dashboard
```

## 5. Collecte et traitement des Logs

Le fichier `logstash.conf` contient la configuration du pipeline Logstash.

Les principales opérations réalisées sont :

- **Collecte :** lecture des fichiers Logs de l'application RH.
- **Multiline :** regroupement des lignes appartenant à un même événement.
- **Extraction avec Grok :** récupération des informations telles que la date, l'application, le niveau, le thread, l'utilisateur, le module et le message.
- **Gestion des dates :** prise en charge de deux formats de dates différents.
- **Conversion avec Ruby :** transformation des noms des mois français en valeurs numériques.
- **Filtre Date :** conversion des dates au format reconnu par Elasticsearch.
- **Nettoyage avec Mutate :** nettoyage et normalisation des champs.
- **Détection des erreurs :** ajout du tag `error_log` lorsque le niveau du message est `ERROR`.
- **Extraction SQL :** identification des requêtes `SELECT`, `INSERT`, `UPDATE` et `DELETE`, avec ajout du tag `sql_query`.

Les données traitées sont ensuite envoyées vers Elasticsearch et enregistrées dans l'index `hr-logs`.

## 6. Installation et lancement du projet

### Prérequis

- Docker Desktop installé et démarré.
- Docker Compose disponible.
- Fichiers Logs placés dans le répertoire `logs`.

### Démarrage des services

À partir du répertoire principal du projet, exécuter la commande suivante :

```bash
docker compose up -d
```

### Vérification des services

Les interfaces sont accessibles aux adresses suivantes :

- **Elasticsearch :** http://localhost:9200
- **Kibana :** http://localhost:5601

### Vérification des conteneurs

```bash
docker compose ps
```

### Consultation des logs de Logstash

```bash
docker compose logs -f logstash
```

### Arrêt des services

```bash
docker compose down
```

## 7. Analyse et visualisation avec Kibana

Après l'indexation des données dans Elasticsearch, une **Data View** nommée `hr-logs` a été créée dans Kibana, en utilisant le champ temporel `@timestamp`.

### 7.1. Recherches dans Discover

Deux recherches principales ont été enregistrées :

- **Liste des erreurs :** affichage des Logs dont le niveau est `ERROR`.
- **Liste des requêtes SQL :** affichage des requêtes SQL extraites à partir des messages.

### 7.2. Visualisations avec Kibana Lens

Quatre visualisations ont été réalisées :

| Visualisation | Type | Objectif |
|---|---|---|
| Logs par niveau | Donut | Répartition des Logs selon leur niveau (`INFO`, `TRACE`, `DEBUG`, `FINE`, `ERROR`). |
| Nombre total des erreurs | Metric | Affichage du nombre d'erreurs détectées. |
| Évolution des erreurs | Histogramme | Suivi de l'évolution des erreurs dans le temps. |
| Top modules | Barres horizontales | Identification des modules générant le plus de Logs. |

### 7.3. Dashboard final

Les quatre visualisations et les deux recherches détaillées ont été regroupées dans un Dashboard nommé :

**HR Application Logs Monitoring**

Ce Dashboard contient six panneaux permettant de suivre l'activité de l'application, de consulter les erreurs et d'analyser les requêtes SQL.

## 8. Résultats obtenus

La mise en place de cette solution a permis de :

- Centraliser les fichiers Logs de l'application RH dans Elasticsearch.
- Identifier et analyser les différents niveaux de messages.
- Détecter les erreurs de l'application, notamment `NoClassDefFoundError` et `NullPointerException`.
- Suivre l'évolution des erreurs dans le temps.
- Identifier les modules générant le plus de Logs.
- Extraire et consulter les requêtes SQL présentes dans les fichiers Logs.
- Regrouper les principales informations dans un Dashboard interactif facilitant la surveillance de l'application.

## 9. Auteur

Projet académique réalisé dans le cadre de l'atelier **Bases de Données Avancées**.

- **Établissement :** ISET Béja
- **Encadrante :** Madame Olfa DEROUICHE
- **Année universitaire :** 2026–2027