# RoomBook API — TP CI/CD Maven et Azure Pipelines

Projet Java 17 de réservation de salles fourni pour le TP DevOps. Une réservation est refusée si le créneau chevauche une réservation existante pour la même salle ou si le nombre de participants dépasse la capacité.

## Prérequis
- JDK 17 ou plus récent
- Maven 3.9.x (ou Maven Wrapper après sa génération)
- Git

## Commandes Maven (à exécuter à la racine du projet)
```bash
java -version
mvn -version
mvn compile
mvn test
mvn package
java -jar target/roombook-api-1.0.0-SNAPSHOT.jar
mvn clean
mvn dependency:tree
mvn clean verify
```

Les rapports de tests sont dans `target/surefire-reports/`. Le rapport JaCoCo HTML est dans `target/site/jacoco/index.html` et le rapport XML dans `target/site/jacoco/jacoco.xml`.

## Maven Wrapper
Générer et versionner le wrapper demandé dans le TP :
```bash
mvn wrapper:wrapper -Dmaven=3.9.9
git add mvnw mvnw.cmd .mvn
```
Sous Windows, utiliser `mvnw.cmd` à la place de `mvn`.

## Azure DevOps
1. Créer un projet Azure DevOps et un dépôt Azure Repos nommé `roombook-api`.
2. Pousser le contenu de ce dossier sur la branche `main`.
3. Créer un pipeline à partir du fichier `azure-pipelines.yml` (Existing Azure Pipelines YAML file).
4. Créer l'environnement `recette` dans Pipelines → Environments.
5. Dans Approvals and checks de `recette`, ajouter une approbation et choisir l'approbateur.
6. Dans Repos → Branches → main → Branch policies, exiger au moins un reviewer et ajouter la validation du pipeline comme Required.

Le pipeline construit, teste, publie la couverture JaCoCo et le JAR, puis attend l'approbation avant le stage de recette. Le stage de recette ne s'exécute que depuis `main`.

## Docker (bonus du sujet)
Le `Dockerfile` fourni permet de construire l'image avec :
```bash
docker build -t roombook-api:latest .
docker run --rm roombook-api:latest
```
La publication sur Docker Hub nécessite une connexion de service Docker Registry configurée dans Azure DevOps et un compte Docker Hub.

## GitHub Actions (facultatif)
Un workflow de comparaison est fourni dans `.github/workflows/ci.yml`.
