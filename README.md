# TP : JenkinsPipeLine — HOSAYNI Mohamed

## Objectif
Mettre en place un pipeline CI/CD déclaratif sous **Jenkins** (`Pipeline script from SCM`) exécutant la compilation, les tests et l'exécution d'une application Java Maven dans un agent **Docker** dédié.

## Environnement Docker & Jenkins
- **Contrôleur Jenkins** : image personnalisée `myjenkins-blueocean:latest` (basée sur `jenkins/jenkins:lts` avec `docker.io` CLI et l'utilisateur `jenkins` dans le groupe `docker`).
- **Docker-outside-of-Docker** : montage de `/var/run/docker.sock` et persistance de `/var/jenkins_home` (volume `jenkins_home`).
- **Agent de build** : image `my-maven-git:latest` (basée sur `maven:3.9-eclipse-temurin-17` avec `git`).
- **Plugin requis** : `docker-workflow` (Docker Pipeline).

## Étapes du `Jenkinsfile`
Le pipeline utilise `agent { docker { image 'my-maven-git:latest'; args '-v /root/.m2:/root/.m2' } }` et exécute trois étapes dans le dossier `maven/` :
1. **Checkout** : récupération du code source depuis GitHub (`checkout scm`).
2. **Build & Test** : exécution de `mvn clean test package`.
3. **Run** : exécution du JAR généré via `java -jar target/maven-1.1.1-SNAPSHOT.jar`.

## Captures d'exécution

### 1. Configuration du Pipeline SCM
![Configuration du Pipeline SCM](images/01-pipeline-config.png)

### 2. Vue des étapes (Build #1 — SUCCESS)
![Stage View - Build #1 SUCCESS](images/02-stage-view.png)

### 3. Console Output (Build #1)
![Console Output - Build #1](images/03-console-output.png)

## Résultat d'exécution
- **Statut** : `BUILD SUCCESS` (Build `#1` terminé en `1 min 9 s`)
- **Sortie applicative** :
  ```text
  Hello DevOps, Today is Tuesday, 17 Avril 2026, V1
  ```

## Rapport PDF
- [Rapport_TP_JenkinsPipeline_HOSAYNI_MOHAMED.pdf](Rapport_TP_JenkinsPipeline_HOSAYNI_MOHAMED.pdf)
