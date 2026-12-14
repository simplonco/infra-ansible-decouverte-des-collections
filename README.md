---
title: "Ansible : découverte des collections"
description: "Découvrir les collections Ansible : structure, création et build avec ansible-galaxy, distribution sur Ansible Galaxy et installation de collections communautaires."
show_toc: true
---

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Ansible : découverte des rôles et de la plateforme communautaire Ansible Galaxy"](https://simplonco.github.io/infra-ansible-decouverte-des-roles-et-de-la-plateforme-communautaire-ansible-galaxy/)

Il est donc préférable de savoir déjà :

- Utiliser Ansible
- Créer / utiliser un playbook Ansible
- Créer / utiliser un rôle Ansible

## Introduction

Introduites dans la version 2.8 d'Ansible, les collections apportent une solution efficace à la distribution de contenu Ansible.

Elles offrent la possibilité d'installer en une seule action des modules, rôles, plugins et même des playbooks.

Cette fonctionnalité simplifie significativement la gestion et le déploiement de ressources Ansible, permettant une automatisation plus cohérente et robuste.

---

![](images/logo-ansible.png)

---

## 📖 Les Collections

Alors que les rôles sont parfaits pour encapsuler et réutiliser des configurations, les collections Ansible vont plus loin en regroupant des rôles, des modules, des plugins, et de la documentation dans une seule entité partageable et réutilisable.

### 🔍 Mise en situation

Supposons maintenant que tu dois déployer non pas un mais plusieurs types d'applications web, chacune avec sa propre configuration de serveur, base de données et logiciels. Les ajustements sont mineurs, mais les similitudes sont suffisantes pour justifier une approche plus unifiée.

### 😔 Problématique

Comment gérer de manière efficace et élégante la réutilisation et le partage de plusieurs rôles, modules, et configurations, tout en conservant une organisation cohérente et maintenable ?

### 🎊 Solution : Les Collections

Une collection est un format de distribution pour les rôles, modules, plugins, et documentation d'Ansible.

Elle permet de regrouper, versionner et distribuer un ensemble de ressources Ansible.

#### 📙 Présentation / Constitution

Une collection Ansible est une structure de distribution pour regrouper, organiser, et partager une multitude de ressources d'automatisation.

Une collection encapsule différents types d'éléments Ansible comme des rôles, des modules, des plugins et de la documentation dans un format unifié et réutilisable.

Le but principal d'une collection est de permettre aux utilisateurs d'Ansible de regrouper logiquement et de gérer des ensembles complets de fonctionnalités ou de logiciels.

Une collection Ansible comprend :

- Un ou plusieurs rôles
- Des modules et plugins pour étendre les capacités d'Ansible
- Des documents et guides
- Des tests pour assurer la qualité et la fiabilité des composants

Les collections sont structurées de manière spécifique et sont facilement partageables via Ansible Galaxy ou directement entre utilisateurs et équipes.

Une collection Ansible suit une structure spécifique. Voici un aperçu de la disposition générale des fichiers dans une collection :

```text
.
└── collection
    ├── docs/
    ├── galaxy.yml
    ├── plugins/
    ├── roles/
    │   ├── role1/
    │   └── role2/
    ├── playbooks/
    └── ...
```

Voici quelques indications sur cette structure :

- `docs/` : Contient la documentation de la collection
- `galaxy.yml` : Fichier de métadonnées décrivant la collection
- `plugins/` : Répertoire pour les plugins spécifiques à la collection
- `roles/` : Répertoire pour les rôles inclus dans la collection
- `playbooks/` : Répertoire pour les playbooks inclus dans la collection

Les collections sont particulièrement utiles dans des scénarios où la modularité, la réutilisation et la distribution sont essentielles :

- `Standardisation des Déploiements` : Les collections permettent de créer des standards à travers une organisation pour le déploiement d'applications et la configuration de systèmes, garantissant ainsi que chaque équipe utilise les mêmes outils et pratiques
- `Gestion de Composants Complexes` : Pour des logiciels ou des systèmes avec de multiples composants interdépendants, une collection peut encapsuler toute la logique nécessaire pour leur déploiement et gestion, simplifiant ainsi les processus complexes
- `Partage et Collaboration` : Les collections peuvent être facilement partagées entre les équipes ou avec la communauté plus large via Ansible Galaxy ou d'autres dépôts, favorisant la collaboration et la réutilisation des meilleures pratiques
- `Scalabilité et Maintenance` : En regroupant les ressources liées, les collections facilitent la mise à jour et la maintenance de grands ensembles de playbooks, de rôles, et d'autres composants, rendant la gestion de code Ansible plus scalable et maintenable

#### 🐚 Créer une collection avec ansible-galaxy

Pour créer une collection, tu peux utiliser l'outil `ansible-galaxy` qui est automatiquement installé avec ansible :

```bash
ansible-galaxy collection init <namespace>.<collection_name>
```

Tu remarqueras que c'est le même principe que pour les rôles au niveau du nommage.
{:.alert-info}

Il faut ensuite passer à l'étape de `build` pour créer une archive au format `tar.gz` que tu pourras ensuite réinstaller au besoin ou diffuser.

```bash
ansible-galaxy collection build
```

Pour que cette commande fonctionne, il est nécessaire de l'exécuter depuis la racine de la collection, là où se trouve le fichier `galaxy.yml`.
{:.alert-warning}

**Building your collection tarball**  
[https://docs.ansible.com/ansible/latest/dev_guide/developing_collections_distributing.html#building-collections](https://docs.ansible.com/ansible/latest/dev_guide/developing_collections_distributing.html#building-collections)

#### 🚀 Distribution d'une collection

La distribution de collections Ansible peut se faire à travers différentes plateformes, chacune offrant des fonctionnalités uniques pour le partage et la gestion de contenu Ansible.

Les principales plateformes incluent :

1. **Ansible Galaxy** - La plateforme officielle de partage et de gestion de collections Ansible, offrant une vaste bibliothèque de contenus créés par la communauté.
2. **Automation Hub** - Une plateforme proposée par Red Hat, ciblant les entreprises avec des collections certifiées et supportées.
3. **GitHub** - Les collections peuvent également être distribuées en utilisant des dépôts Git, permettant une collaboration et un versionnage simplifiés.

**Developing collections distributing**  
[https://docs.ansible.com/ansible/latest/dev_guide/developing_collections_distributing.html](https://docs.ansible.com/ansible/latest/dev_guide/developing_collections_distributing.html)
{:.alert-info}

Ansible Galaxy est la méthode la plus populaire pour distribuer des collections. Pour publier une collection sur Ansible Galaxy, suis les étapes suivantes :

1. **Préparer la Collection :**  
   Assure-toi que ta collection contient un fichier `galaxy.yml` bien formé. Ce fichier doit inclure des informations essentielles comme le nom de la collection, la version, les auteurs, ainsi que les dépendances éventuelles.

   ```yaml
   name: ma_collection
   version: 1.0.0
   authors:
     - Mon Nom <monemail@example.com>
   dependencies:
     "autre_namespace.autre_collection": ">=1.0.0"
   ```

2. **Construire la Collection :**  
   Avant de la publier, tu dois créer un paquet de ta collection. Utilise la commande suivante dans ton terminal :

   ```bash
   ansible-galaxy collection build
   ```

   Cette commande générera un fichier `.tar.gz` dans le répertoire de travail.

3. **Publier la Collection :**  
   Une fois le paquet construit, tu peux le publier sur Ansible Galaxy avec cette commande :

   ```bash
   ansible-galaxy collection publish ./ma_collection-1.0.0.tar.gz --api-key TA_CLE_API
   ```

   Remplace `TA_CLE_API` par ta clé API personnelle d'Ansible Galaxy, que tu peux obtenir sur ton profil Galaxy.

Ces étapes permettent de rendre ta collection accessible à la communauté, permettant ainsi de faciliter le partage et la collaboration, comme indiqué plus haut.

#### 🐚 Installer une collection communautaire avec ansible-galaxy

L'installation d'une collection existante n'est pas l'étape la plus compliquée.

Cela se déroule ainsi sur ton terminal :

```bash
ansible-galaxy collection install <namespace>.<collection_name>
```

Le nom des collections que tu peux installer se retrouve directement depuis la rubrique [collections](https://galaxy.ansible.com/ui/collections) de la plateforme `ansible galaxy`.

Si tu navigues dans une collection depuis cette plateforme, tu remarqueras qu'elles possèdent toutes une partie `documentation` qui te guide quant à l'utilisation et une partie `contents` dans laquelle tu retrouves la liste de toutes les ressources.
{:.alert-info}

## ☝️ Résumé

Les collections Ansible, introduites dans la version 2.8, offrent une solution structurée pour la distribution de contenu automatisé comprenant modules, rôles, plugins et playbooks.

Cette fonctionnalité clé simplifie la gestion et le déploiement des ressources, favorisant une automatisation robuste et cohérente.

Les collections permettent de regrouper divers éléments d'Ansible dans un format unifié, facilitant ainsi leur réutilisation et partage.

Elles sont particulièrement utiles pour standardiser les déploiements à travers les organisations, gérer des composants complexes, et soutenir la collaboration à grande échelle.

Elles peuvent être facilement distribuées via des plateformes comme Ansible Galaxy, Automation Hub, ou même GitHub, rendant ainsi les meilleures pratiques et outils facilement accessibles à la communauté Ansible.

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quelle commande est utilisée pour initialiser une nouvelle collection Ansible ?", "options": ["ansible-galaxy collection start", "ansible-galaxy collection init", "ansible-collection new", "ansible-galaxy create collection"], "correct": 1}, {"question": "Quel fichier spécifique est nécessaire pour la construction d'une collection Ansible ?", "options": ["galaxy.yml", "ansible.cfg", "build.yml", "collection.json"], "correct": 0}, {"question": "Quel est le principal avantage d'utiliser des collections dans Ansible ?", "options": ["Augmente la complexité des scripts", "Facilite la réutilisation et le partage de contenu", "Permet uniquement la personnalisation des scripts", "Réduit la flexibilité des playbooks"], "correct": 1}, {"question": "Quelle commande permet de publier une collection construite sur Ansible Galaxy ?", "options": ["ansible-galaxy upload", "ansible-galaxy deploy", "ansible-galaxy collection publish", "ansible-galaxy push"], "correct": 2}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 💪 Challenge

Le challenge consiste à créer une collection Ansible qui automatisera la configuration d'un serveur web Nginx et le déploiement d'un site web statique sur un serveur distant.

Voici les objectifs à atteindre :

1. **Création de la Collection `web_server` :**
   - Utilise la commande `ansible-galaxy collection init mon_namespace.web_server` pour initialiser une nouvelle collection sous ton propre namespace.
   - La collection doit inclure deux rôles distincts : `nginx` et `static_site`.

2. **Configuration du rôle `nginx` :**
   - Crée un rôle dans ta collection pour installer et configurer Nginx.
   - Ce rôle doit comporter des tâches pour installer Nginx, configurer un site virtuel par défaut, et s'assurer que le service Nginx est actif et fonctionne correctement.

3. **Déploiement du rôle `static_site` :**
   - Écris un rôle pour déployer un site web statique. Ce rôle doit inclure des tâches pour transférer des fichiers HTML statiques dans le répertoire racine du serveur web Nginx.
   - Assure-toi que les fichiers statiques sont correctement servis par Nginx.

4. **Création d'un Playbook `deploy_static_site.yml` :**
   - Développe un playbook principal qui utilise ces deux rôles pour configurer un serveur Nginx et déployer un site web statique.
   - Le playbook doit orchestrer l'installation et la configuration de manière séquentielle, en assurant que Nginx est configuré pour servir le contenu statique.

### 🧐 Critères d'acceptation

- Le playbook doit être pleinement fonctionnel et testé sur une machine cible.
- La structure de la collection doit être claire, avec des rôles bien organisés et des tâches clairement documentées.
- Les configurations et les scripts Ansible doivent suivre les meilleures pratiques de sécurité et de performance.
