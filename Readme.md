# InduTechData — Architecture Cloud Hybride AWS & Pipeline Streaming (Redpanda / PySpark)

## 1. Présentation du Cas Métier

Ce projet accompagne la modernisation du système d'information industriel **InduTechData** vers une architecture Cloud hybride (On-Premise vers AWS) et s'articule autour de deux volets complémentaires :
1. **Architecture Cloud Hybride :** Conception du schéma cible (Data Lake Amazon S3, Redshift, EventBridge, Lambda, réplication CDC et chiffrement TLS) accompagnée d'une étude de compatibilité technique et de chiffrage financier AWS.
2. **Prototype Streaming Temps Réel :** Pipeline entièrement conteneurisé de traitement en continu de tickets de support client associant un producteur Python, **Redpanda** (protocole Kafka) et **PySpark Structured Streaming**.

## 2. Dépôt Source

L'intégralité du code, des schémas d'architecture et des métriques est versionnée dans ce dépôt :
- [https://github.com/mahmoudaminfr-dotcom/indutechdata-hybrid-cloud-streaming](https://github.com/mahmoudaminfr-dotcom/indutechdata-hybrid-cloud-streaming)

## 3. Architecture et Flux du Pipeline Streaming

Le diagramme suivant illustre les flux temps réel mis en place pour l'ingestion et l'agrégation continue des tickets clients :

```mermaid
graph TD
    A[Script: producer.py<br>Conteneur: python_producer] -->|Produit des tickets JSON| B(Broker: Redpanda<br>Topic: client_tickets)
    B -->|Consomme le flux Streaming| C{Script: spark_processor.py<br>Conteneur: pyspark_processor}
    C -->|Exporte les tickets qualifiés| D[(Chemin: /spark_etl/output/tickets_parquet/)]
    C -->|Exporte le comptage par équipe| E[(Chemin: /spark_etl/output/team_counts.csv)]
```

## 4. Prérequis & Démarrage Rapide

Prérequis : **Docker** et **Docker Compose**.

L'ensemble du pipeline streaming est automatisé sous Docker Compose, avec persistance des messages Redpanda sur volume dédié :

1. Clonez le dépôt et ouvrez un terminal à la racine du répertoire :
   ```bash
   git clone [https://github.com/mahmoudaminfr-dotcom/indutechdata-hybrid-cloud-streaming.git](https://github.com/mahmoudaminfr-dotcom/indutechdata-hybrid-cloud-streaming.git)
   cd indutechdata-hybrid-cloud-streaming
   ```
2. Construisez les images et démarrez les conteneurs en arrière-plan :
   ```bash
   docker compose up --build -d
   ```
3. Suivez l'exécution du processeur PySpark Structured Streaming dans les journaux :
   ```bash
   docker compose logs -f spark_etl
   ```
4. Pour arrêter proprement l'infrastructure :
   ```bash
   docker compose down
   ```

## 5. Interfaces Web de Supervision Locale

Lorsque les conteneurs sont actifs :
- **Redpanda Console :** `http://localhost:8080` (supervision du broker et inspection du topic `client_tickets`).
- **Spark UI :** `http://localhost:4040` (onglet *Streaming* pour contrôler la latence des micro-lots).

## 6. Structure du Dépôt & Preuves Livrées

- `Mahmoud_Amin_1_Schéma de l’infrastructure hybride_102026.png` : Schéma complet de l'infrastructure Cloud hybride On-Premise vers AWS.
- `Mahmoud_Amin_2_evaluation_compatibilite_102026.docx` : Étude d'architecture, sécurité, interopérabilité et arbitrages techniques.
- `metrique AWS.xlsx` : Modèle de dimensionnement et d'estimation des coûts Cloud AWS.
- `Mahmoud_Amin_3_Démo streaming données Redpanda et Spark_102026.mp4` : Capture vidéo complète de l'exécution du pipeline Redpanda & PySpark.
- `producer/` : Générateur événementiel Python de tickets clients et son `Dockerfile`.
- `spark_etl/` : Job PySpark Structured Streaming (`spark_processor.py`, exports Parquet et CSV) et son `Dockerfile`.
- `docker-compose.yml` : Orchestration locale des conteneurs Redpanda, producteur Python et moteur PySpark.
