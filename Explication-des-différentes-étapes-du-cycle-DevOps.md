# Acquis d'apprentissage visé DEVOPS-2

# Le Cycle DevOps

Le cycle DevOps est une méthodologie qui favorise la collaboration entre les équipes de développement (Dev) et d'exploitation (Ops) pour livrer des logiciels de manière rapide, efficace et fiable. Il s'agit d'un processus continu souvent représenté sous la forme d'une boucle infinie. Voici les étapes principales :

## 1. Planification (Plan)
- **Objectif** : Définir les besoins, établir les priorités et concevoir la feuille de route.
- **Activités** :
  - Analyse des exigences métier et techniques.
  - Création de user stories, tâches et tickets.

## 2. Développement (Develop)
- **Objectif** : Écrire, tester et réviser le code source.
- **Activités** :
  - Écriture de code dans des langages comme Python, Java, ou JavaScript.
  - Gestion de versions avec des outils comme Git.
  - Revue de code pour maintenir la qualité.
- **Outils courants** : Git, GitHub, GitLab, Bitbucket.

## 3. Construction (Build)
- **Objectif** : Compiler le code et générer des artefacts exécutables.
- **Activités** :
  - Automatisation des builds avec des outils CI/CD.
  - Gestion des dépendances et de la compatibilité.
- **Outils courants** : Jenkins, CircleCI, Travis CI, Maven, Gradle.

## 4. Tests (Test)
- **Objectif** : Vérifier la qualité et la fiabilité du code.
- **Activités** :
  - Exécution de tests unitaires, d'intégration, fonctionnels et de performance.
  - Mise en place de pipelines automatisés pour tester en continu.
- **Outils courants** : Selenium, JUnit, TestNG, Cypress.

## 5. Releases (Release)
- **Objectif** : Préparer et déployer une version stable en production.
- **Activités** :
  - Gestion des versions avec des stratégies comme Blue/Green Deployment ou Canary Releases.
  - Coordination avec les équipes pour s'assurer que la livraison est sans interruption.
- **Outils courants** : Jenkins, GitLab CI/CD, Spinnaker.

## 6. Déploiement (Deploy)
- **Objectif** : Mettre le logiciel en production ou dans des environnements intermédiaires.
- **Activités** :
  - Utilisation de l'infrastructure-as-code (IaC) pour garantir des déploiements reproductibles.
  - Surveillance en temps réel après le déploiement pour détecter les anomalies.
- **Outils courants** : Docker, Kubernetes, Terraform, Ansible.

## 7. Exploitation (Operate)
- **Objectif** : Assurer la disponibilité et la performance du logiciel en production.
- **Activités** :
  - Gestion des incidents et des pannes.
  - Surveillance des logs et métriques pour prévenir les problèmes.
- **Outils courants** : Prometheus, Grafana, ELK Stack (Elasticsearch, Logstash, Kibana).

## 8. Surveillance (Monitor)
- **Objectif** : Collecter des données pour l'analyse et l'amélioration continue.
- **Activités** :
  - Surveillance des indicateurs clés (KPIs) comme le temps de réponse ou le taux d'erreur.
  - Feedback aux développeurs pour ajuster et améliorer le produit.
- **Outils courants** : Nagios, Datadog, Splunk.

---

### Itérations et Amélioration Continue
Le cycle DevOps est un processus itératif. Les retours collectés lors des étapes "Operate" et "Monitor" permettent d'alimenter la planification et d'optimiser les étapes futures. L'objectif est de livrer des versions de plus en plus fiables et performantes grâce à des cycles courts et répétés.

