# Architecture AWS --- RAG Chatbot

> Documentation de l'architecture AWS conçue avec AWS CloudFormation
> pour le projet **RAG Chatbot**.
>
> **Région cible :** `ca-central-1` (Canada Central)\
> **Application :** Spring Boot, API HTTP sur le port `8080`\
> **Base de données :** Amazon RDS for PostgreSQL 16 avec extension
> `pgvector` prévue/utilisée par l'application\
> **État :** architecture déployée pour l'exercice, puis supprimée. Ce
> document décrit la conception réalisée, pas des ressources
> actuellement actives.

------------------------------------------------------------------------

## 1. Vue d'ensemble

L'application est exécutée dans un conteneur Docker hébergé sur **Amazon
ECS avec AWS Fargate**. L'image est stockée dans **Amazon ECR**. Le
conteneur s'exécute dans des sous-réseaux privés d'un VPC et se connecte
à une base **Amazon RDS for PostgreSQL**, également privée.

Les documents destinés à l'ingestion RAG sont stockés dans **Amazon
S3**. Les secrets applicatifs sont stockés dans **AWS Secrets Manager**.
Les journaux du conteneur sont envoyés vers **Amazon CloudWatch Logs**.

L'architecture ne comporte **pas d'Application Load Balancer (ALB)** :
aucun point d'entrée HTTP public n'a été mis en place pendant
l'exercice. Le service ECS n'a pas d'adresse IP publique.

### Schéma logique

``` mermaid
flowchart TB
    Dev["Développeur / pipeline de déploiement"]
    ECR["Amazon ECR<br/>Image Docker :v1"]

    subgraph AWS["AWS — ca-central-1"]
        subgraph VPC["VPC — 10.0.0.0/16"]
            subgraph AZA["Zone de disponibilité A"]
                PubA["Subnet public A"]
                AppA["Subnet privé applicatif A"]
                DbA["Subnet privé base de données A"]
                NATA["NAT Gateway A"]
            end

            subgraph AZB["Zone de disponibilité B"]
                PubB["Subnet public B"]
                AppB["Subnet privé applicatif B"]
                DbB["Subnet privé base de données B"]
                NATB["NAT Gateway B"]
            end

            ECS["Amazon ECS / AWS Fargate<br/>Service : rag-chatbot-service<br/>1 tâche souhaitée · 0,5 vCPU · 1 Gio"]
            RDS["Amazon RDS PostgreSQL 16<br/>ragchatbot · db.t4g.micro<br/>Privé · non Multi-AZ"]
            SG["Security Groups<br/>ECS sans ingress<br/>RDS : TCP 5432 depuis ECS"]

            VPCE["VPC Interface Endpoints<br/>ECR API · ECR Docker<br/>CloudWatch Logs · Secrets Manager"]
        end

        S3["Amazon S3<br/>Documents RAG"]
        SM["AWS Secrets Manager<br/>Secret applicatif PostgreSQL<br/>Secret maître RDS géré par AWS"]
        CW["Amazon CloudWatch Logs<br/>/ecs/rag-chatbot"]
        IAM["AWS IAM<br/>ECS Task Execution Role<br/>ECS Task Role"]
    end

    Dev -->|"Push de l’image"| ECR
    ECR -->|"Image utilisée par la tâche"| ECS
    ECS -->|"JDBC / PostgreSQL · TCP 5432"| RDS
    ECS -->|"Lecture/écriture selon les accès applicatifs configurés"| S3
    ECS -->|"Secrets injectés au démarrage"| SM
    ECS -->|"stdout / stderr"| CW
    IAM -.->|"Autorisations d’exécution et applicatives"| ECS
    SG -.-> ECS
    SG -.-> RDS
    ECS -.-> VPCE
    AppA --> ECS
    AppB --> ECS
    DbA --> RDS
    DbB --> RDS
    PubA --> NATA
    PubB --> NATB
```

> Le schéma représente les composants et leurs relations fonctionnelles.
> Il ne constitue pas un plan de routage exhaustif. Les adresses CIDR
> détaillées des sous-réseaux applicatifs et publics, ainsi que les
> tables de routage exactes, ne sont pas reprises ici faute de valeurs
> confirmées.

------------------------------------------------------------------------

## 2. Réseau --- Amazon VPC

### 2.1 VPC

Un VPC dédié isole les ressources du projet dans un réseau virtuel AWS.

-   **Nom logique :** `rag-chatbot-vpc`
-   **CIDR du VPC :** `10.0.0.0/16`
-   **Région :** `ca-central-1`
-   **Disponibilité :** conception répartie sur deux zones de
    disponibilité.

Le bloc `10.0.0.0/16` fournit un espace d'adressage privé dans lequel
sont découpés les sous-réseaux.

### 2.2 Sous-réseaux

Six sous-réseaux ont été prévus, répartis sur deux zones de
disponibilité :

  -----------------------------------------------------------------------
  Type              Zone A            Zone B            Rôle
  ----------------- ----------------- ----------------- -----------------
  Public            1 subnet public   1 subnet public   Héberger les NAT
                                                        Gateways et
                                                        permettre la
                                                        sortie vers
                                                        Internet

  Privé applicatif  1 subnet ECS      1 subnet ECS      Héberger les
                                                        tâches Fargate

  Privé base de     1 subnet RDS      1 subnet RDS      Héberger la base
  données                                               PostgreSQL
  -----------------------------------------------------------------------

Les sous-réseaux publics disposent d'une route vers l'Internet Gateway.
Les sous-réseaux privés applicatifs utilisent une NAT Gateway pour les
accès sortants à Internet lorsque nécessaire. Les sous-réseaux de base
de données restent privés et n'ont pas vocation à être directement
accessibles depuis Internet.

Les CIDR confirmés pour les deux sous-réseaux de base de données sont :

-   DB subnet A : `10.0.21.0/24`
-   DB subnet B : `10.0.22.0/24`

Les CIDR précis des autres sous-réseaux ne sont pas documentés ici.

### 2.3 Internet Gateway et NAT Gateways

-   Une **Internet Gateway (IGW)** est attachée au VPC.
-   Deux **NAT Gateways** sont prévues, une dans chaque zone de
    disponibilité, chacune placée dans un subnet public et associée à
    une Elastic IP.
-   Les subnets privés applicatifs peuvent ainsi initier des connexions
    sortantes sans exposer directement les tâches ECS à Internet.

La présence de deux NAT Gateways améliore la résilience réseau entre
zones, mais augmente le coût par rapport à une seule NAT Gateway. Les
NAT Gateways sont des ressources facturables même lorsque le trafic est
faible.

### 2.4 VPC Interface Endpoints

Des endpoints d'interface ont été prévus pour accéder à certains
services AWS sans faire transiter ces appels par Internet :

  Service AWS        Utilité
  ------------------ ---------------------------------------------
  `ecr.api`          Appels à l'API Amazon ECR
  `ecr.dkr`          Téléchargement des images Docker depuis ECR
  `logs`             Envoi des journaux vers CloudWatch Logs
  `secretsmanager`   Récupération des secrets

Ces quatre endpoints sont déployés dans les deux zones de disponibilité,
soit **huit interfaces réseau d'endpoint** au total.

Les endpoints d'interface reposent sur AWS PrivateLink et sont associés
à un Security Group autorisant les connexions nécessaires depuis le
réseau applicatif.

> Un endpoint Gateway S3 n'est pas décrit ici : sa présence n'a pas été
> confirmée dans les éléments de configuration disponibles.

------------------------------------------------------------------------

## 3. Exécution applicative --- Amazon ECS et AWS Fargate

### 3.1 Cluster et service

  Propriété                   Valeur
  --------------------------- ---------------------------------
  Cluster ECS                 `rag-chatbot-cluster`
  Service ECS                 `rag-chatbot-service`
  Type de lancement           `FARGATE`
  Réseau des tâches           `awsvpc`
  Nombre de tâches souhaité   `1`
  CPU                         `512` unités, soit 0,5 vCPU
  Mémoire                     `1024` Mio, soit 1 Gio
  Port du conteneur           `8080`
  Image                       Image ECR du projet, tag `v1`
  IP publique                 Désactivée
  Sous-réseaux                Deux subnets privés applicatifs

Fargate exécute le conteneur sans qu'il soit nécessaire de gérer des
instances EC2. Chaque tâche reçoit une interface réseau dans un subnet
privé.

Le service a un nombre de tâches souhaité égal à un. Les deux subnets
applicatifs offrent un choix de placement sur deux zones, mais **cela ne
signifie pas que deux tâches sont exécutées**.

### 3.2 Définition du conteneur

L'image est construite à partir de l'application Spring Boot et publiée
dans ECR. Le Dockerfile utilisé pendant l'exercice reposait sur une
image Java 25 JRE et lançait le JAR avec `java -jar`.

Le conteneur expose le port `8080` et utilise notamment le profil Spring
`prod`.

Les paramètres non sensibles sont déclarés dans la définition de tâche
ECS sous forme de variables d'environnement, par exemple :

-   `SPRING_PROFILES_ACTIVE`
-   URL JDBC de PostgreSQL
-   nom d'utilisateur de la base de données

Les valeurs sensibles ne doivent pas être écrites en clair dans le
template CloudFormation ou dans la propriété `Environment` de la
définition de tâche. Elles doivent être référencées via `Secrets`.

### 3.3 Absence d'ALB

Aucun Application Load Balancer n'a été créé pendant l'exercice. Le
service ECS n'a donc pas de point d'entrée HTTP public configuré.

Cette décision était volontaire : l'objectif était d'abord de déployer
et tester l'exécution du conteneur, sans ajouter immédiatement la couche
d'exposition HTTP.

------------------------------------------------------------------------

## 4. Images Docker --- Amazon ECR

Un repository ECR privé stocke l'image Docker de l'application.

-   **Repository :** `rag-chatbot`
-   **Image utilisée par ECS :** tag `v1`
-   **Immutabilité des tags :** activée dans la configuration étudiée.

Le processus logique est :

1.  Construire le JAR Spring Boot.
2.  Construire l'image Docker.
3.  S'authentifier auprès d'ECR.
4.  Taguer l'image.
5.  Pousser l'image dans le repository.
6.  Référencer son URI dans la définition de tâche ECS.

ECR conserve l'image ; ECS/Fargate la télécharge au démarrage de la
tâche.

------------------------------------------------------------------------

## 5. Base de données --- Amazon RDS for PostgreSQL

### 5.1 Instance

  -----------------------------------------------------------------------
  Propriété                           Valeur
  ----------------------------------- -----------------------------------
  Moteur                              PostgreSQL 16

  Identifiant                         `rag-chatbot-db`

  Base                                `ragchatbot`

  Classe                              `db.t4g.micro`

  Stockage initial                    20 Gio gp3

  Chiffrement du stockage             Activé

  Accès public                        Désactivé

  Multi-AZ                            Désactivé

  Rétention des sauvegardes           7 jours
  automatisées                        

  Protection contre la suppression    Activée dans la configuration
                                      étudiée

  Gestion du mot de passe maître      AWS Secrets Manager
  -----------------------------------------------------------------------

La base est placée dans les deux subnets privés dédiés à RDS via un DB
subnet group. Elle n'est pas directement accessible depuis Internet.

`MultiAZ: false` signifie qu'il ne s'agit pas d'un déploiement RDS
Multi-AZ avec instance de secours synchrone. Le fait d'utiliser deux
subnets dans le DB subnet group ne rend pas, à lui seul, l'instance
Multi-AZ.

### 5.2 Contrôle d'accès réseau

Le Security Group de RDS autorise le trafic entrant PostgreSQL sur le
port `5432` **uniquement depuis le Security Group ECS**.

Il n'est donc pas nécessaire d'ouvrir le port PostgreSQL à tout le VPC
ou à Internet.

Le Security Group ECS ne définit pas de règle entrante pour exposer
directement les tâches.

### 5.3 Utilisateur applicatif PostgreSQL

Deux identités PostgreSQL ont été distinguées :

-   L'utilisateur maître, créé et géré par RDS/Secrets Manager.
-   L'utilisateur applicatif `rag_app`, utilisé par Spring Boot.

Le rôle `rag_app` a été créé manuellement après le déploiement de RDS.
Des droits lui ont été accordés sur la base `ragchatbot` et le schéma
`public`, notamment pour lire, insérer, modifier et supprimer les
données applicatives ainsi que pour utiliser les séquences.

**Point d'automatisation restant :** la création de `rag_app` et
l'attribution de ses privilèges n'étaient pas automatisées par les
templates CloudFormation. Elles nécessitaient une intervention SQL
manuelle.

### 5.4 pgvector

Le projet RAG utilise PostgreSQL avec `pgvector` pour stocker et
rechercher des embeddings. L'extension doit être disponible et activée
dans la base, par exemple avec `CREATE EXTENSION vector;`, sous réserve
des droits et de la version PostgreSQL.

La présence de l'instance RDS ne crée pas automatiquement les tables
métier, les index vectoriels ou le schéma de l'application : ceux-ci
relèvent des migrations et du processus d'initialisation applicatif.

------------------------------------------------------------------------

## 6. Stockage des documents --- Amazon S3

Un bucket S3 dédié est prévu pour les documents utilisés par le pipeline
RAG.

Le bucket constitue un stockage objet durable pour les fichiers sources.
Il est distinct de la base PostgreSQL :

-   S3 stocke les documents originaux.
-   PostgreSQL/pgvector stocke les données applicatives et les
    représentations vectorielles utilisées pour la recherche.

Une Bucket Policy incluait une règle de refus des requêtes non chiffrées
en transit (`aws:SecureTransport` égal à `false`). Cette règle impose
l'utilisation de HTTPS pour accéder au bucket.

Les autorisations effectives de lecture ou d'écriture doivent être
accordées explicitement aux identités IAM qui en ont besoin. La présence
du bucket ne signifie pas que le conteneur dispose automatiquement de
ces droits.

------------------------------------------------------------------------

## 7. Secrets Manager et variables sensibles

AWS Secrets Manager sert à stocker les informations confidentielles
nécessaires à l'application.

Les secrets concernés dans la conception sont :

1.  **Secret maître RDS** : généré et géré par RDS lors de la création
    de l'instance.
2.  **Secret applicatif PostgreSQL** : utilisé pour fournir le mot de
    passe de `rag_app` au conteneur.
3.  **Clé API Anthropic** : intégration envisagée pendant l'exercice,
    mais dont la création et l'injection effective n'ont pas été
    finalisées.

La définition de tâche ECS utilise la propriété `Secrets` pour exposer
au conteneur les valeurs récupérées depuis Secrets Manager au démarrage
de la tâche.

### Rôle IAM chargé de récupérer les secrets

L'**ECS Task Execution Role** est utilisé par l'agent ECS/Fargate pour
effectuer les opérations nécessaires au démarrage du conteneur,
notamment :

-   récupérer l'image depuis ECR ;
-   envoyer les logs vers CloudWatch ;
-   récupérer les secrets référencés dans la définition de tâche.

La permission `secretsmanager:GetSecretValue` doit être accordée sur les
ARN des secrets concernés. Si un secret utilise une clé KMS gérée par le
client, une autorisation `kms:Decrypt` peut également être nécessaire.

Le **ECS Task Role** est différent : il représente l'identité IAM mise à
disposition du code exécuté dans le conteneur lorsqu'il doit appeler
directement des services AWS.

------------------------------------------------------------------------

## 8. IAM --- rôles ECS

Deux rôles IAM sont utilisés pour séparer les responsabilités.

### 8.1 ECS Task Execution Role

Assumé par le service `ecs-tasks.amazonaws.com`.

Il permet à ECS/Fargate de préparer et lancer le conteneur :
téléchargement de l'image, récupération des secrets et publication des
logs, selon les politiques attachées.

### 8.2 ECS Task Role

Assumé dans le contexte de la tâche ECS. Il sert aux appels AWS
effectués par l'application elle-même.

Les permissions de ce rôle doivent suivre le principe du moindre
privilège : n'accorder que les actions et ressources réellement
nécessaires à l'application.

> Les noms précis de toutes les politiques et leur contenu intégral
> doivent être vérifiés dans `iam.yaml` pour une reproduction
> strictement identique. Ce document décrit les responsabilités des
> rôles sans inventer les permissions applicatives qui ne sont pas
> confirmées.

------------------------------------------------------------------------

## 9. Logs et observabilité --- Amazon CloudWatch

Les logs du conteneur sont envoyés vers CloudWatch Logs.

  Propriété        Valeur
  ---------------- --------------------
  Log group        `/ecs/rag-chatbot`
  Rétention        14 jours
  Driver de logs   `awslogs`

CloudWatch permet de consulter les sorties standard et erreurs standard
du conteneur afin de diagnostiquer les problèmes de démarrage ou
d'exécution.

Le groupe de logs est créé par l'infrastructure. L'option
`awslogs-create-group` a été retirée de la configuration du conteneur,
car le groupe était déjà créé par CloudFormation.

------------------------------------------------------------------------

## 10. Flux principaux

### 10.1 Démarrage d'une tâche ECS

1.  ECS demande à Fargate de démarrer une tâche dans un subnet privé
    applicatif.
2.  L'agent ECS utilise le Task Execution Role.
3.  L'image est téléchargée depuis ECR, via les endpoints privés
    configurés.
4.  Les secrets déclarés dans la définition de tâche sont récupérés
    depuis Secrets Manager.
5.  Le conteneur Spring Boot démarre.
6.  Les logs sont envoyés vers CloudWatch Logs.

### 10.2 Accès à PostgreSQL

1.  L'application Spring Boot ouvre une connexion JDBC vers l'endpoint
    RDS.
2.  Le trafic utilise le port TCP `5432`.
3.  Le Security Group RDS n'autorise cette connexion que si elle
    provient du Security Group ECS.
4.  PostgreSQL authentifie l'application avec l'utilisateur `rag_app`.

### 10.3 Accès aux documents

L'application utilise le bucket S3 pour les opérations de stockage ou de
lecture des documents prévues par le code applicatif. Les permissions
doivent être portées par le rôle IAM adapté à la manière dont
l'application accède à S3.

------------------------------------------------------------------------

## 11. Organisation des stacks CloudFormation

Les ressources ont été déployées dans **six stacks CloudFormation
indépendantes**, et non sous forme de stacks imbriquées.

  -----------------------------------------------------------------------
  Stack                   Responsabilité          Dépendances
                                                  fonctionnelles
  ----------------------- ----------------------- -----------------------
  `rag-chatbot-vpc`       VPC, subnets, routage,  Aucune dépendance
                          passerelles, endpoints  applicative
                          et Security Groups      

  `rag-chatbot-s3`        Bucket des documents et Aucune dépendance
                          sa politique            applicative

  `rag-chatbot-ecr`       Repository d'images     Aucune dépendance
                          Docker                  applicative

  `rag-chatbot-rds`       Instance PostgreSQL, DB VPC
                          subnet group, secret    
                          maître et Security      
                          Group DB                

  `rag-chatbot-iam`       Rôles d'exécution et de Références aux
                          tâche ECS, politiques   ressources/secrets
                                                  nécessaires selon le
                                                  template

  `rag-chatbot-ecs`       Cluster, Task           VPC, IAM, ECR, RDS et
                          Definition, service     secret applicatif
                          Fargate et groupe de    
                          logs                    
  -----------------------------------------------------------------------

Les stacks communiquent au moyen d'exports/imports CloudFormation
(`Outputs` avec `Export` et `Fn::ImportValue`) pour partager les
identifiants et valeurs nécessaires, par exemple les identifiants de
subnets, Security Groups, URI ECR, endpoint/port RDS et ARN de secrets.

### Ordre logique de création

``` mermaid
flowchart TD
    VPC["rag-chatbot-vpc"]
    S3["rag-chatbot-s3"]
    ECR["rag-chatbot-ecr"]
    RDS["rag-chatbot-rds"]
    IAM["rag-chatbot-iam"]
    ECS["rag-chatbot-ecs"]

    VPC --> RDS
    VPC --> IAM
    VPC --> ECS
    ECR --> ECS
    RDS --> IAM
    RDS --> ECS
    IAM --> ECS
    S3 -.->|"Accès applicatif selon les permissions IAM"| ECS
```

Les relations exactes d'import/export sont à confirmer dans les
templates finaux. Le diagramme présente les dépendances fonctionnelles
connues, pas nécessairement chaque `ImportValue` individuel.

### Ordre logique de suppression

La suppression doit se faire dans l'ordre inverse des dépendances :

1.  `rag-chatbot-ecs`
2.  `rag-chatbot-iam` (une fois que les ressources ECS ne l'utilisent
    plus)
3.  `rag-chatbot-rds`
4.  `rag-chatbot-ecr`
5.  `rag-chatbot-s3` (le bucket doit être vide)
6.  `rag-chatbot-vpc` (en dernier)

CloudFormation peut refuser de supprimer une stack si une ressource est
encore référencée par une autre stack ou si une ressource protégée/non
vide ne peut pas être supprimée.

------------------------------------------------------------------------

## 12. Limites et points d'amélioration identifiés

Cette architecture constitue une base pédagogique fonctionnelle, mais
plusieurs éléments resteraient à traiter pour une mise en production.

### Exposition HTTP

-   Aucun ALB n'a été créé.
-   Aucun certificat TLS ou nom de domaine n'a été configuré.
-   L'accès public à l'API n'est donc pas fourni par cette architecture.

### Haute disponibilité

-   Le réseau est réparti sur deux zones.
-   Deux NAT Gateways sont prévues.
-   Le service ECS a un desired count de `1`.
-   RDS est configuré avec `MultiAZ: false`.

La répartition réseau sur deux zones ne suffit donc pas à rendre
l'application et la base hautement disponibles.

### Sécurité

-   Vérifier que chaque rôle IAM respecte le moindre privilège.
-   Garder les secrets hors du dépôt Git et hors des variables
    d'environnement CloudFormation en clair.
-   Vérifier les règles des Security Groups et les politiques S3.
-   Utiliser une clé KMS adaptée si les exigences de chiffrement le
    nécessitent.
-   Ajouter des mécanismes de rotation des secrets si nécessaire.

### Exploitation

-   Définir une stratégie de sauvegarde et de restauration RDS adaptée.
-   Ajouter des alarmes CloudWatch (erreurs, CPU, mémoire via métriques
    adaptées, état des tâches).
-   Définir une stratégie de déploiement et de rollback ECS.
-   Automatiser la création du rôle PostgreSQL `rag_app` et ses
    privilèges.
-   Définir une politique de cycle de vie ECR pour maîtriser le stockage
    des anciennes images.
-   Évaluer le coût des NAT Gateways, endpoints PrivateLink, RDS,
    stockage et logs.

### Coûts

Les deux NAT Gateways, les endpoints d'interface, RDS et les ressources
de stockage peuvent générer des coûts même avec peu de trafic. Pour un
environnement de test, il faut prévoir une procédure de suppression et
vérifier les ressources résiduelles après chaque exercice.

------------------------------------------------------------------------

## 13. État final de l'exercice

L'infrastructure a été déployée puis supprimée après les tests afin
d'éviter de laisser des ressources facturables actives.

Pendant le test ECS, le conteneur n'a pas démarré correctement car la
variable `ANTHROPIC_API_KEY` était absente. L'ajout de la permission IAM
et l'injection de cette clé depuis Secrets Manager ont été étudiés dans
les templates, mais la création du secret Anthropic et la validation
complète de ce flux n'ont pas été réalisées.

La suppression des six stacks a ensuite été effectuée. Les vérifications
réalisées ont également indiqué l'absence des secrets du projet,
snapshots RDS, groupes de logs ciblés, repository ECR, bucket S3,
interfaces réseau et Elastic IP dans la région contrôlée.

**Ce document décrit donc l'architecture conçue et testée pendant
l'exercice ; il ne signifie pas que les ressources AWS existent
encore.**

------------------------------------------------------------------------

## 14. Glossaire rapide

  -----------------------------------------------------------------------
  Terme                               Rôle
  ----------------------------------- -----------------------------------
  VPC                                 Réseau privé logique AWS

  Subnet public                       Sous-réseau dont la table de
                                      routage permet une route vers
                                      l'Internet Gateway

  Subnet privé                        Sous-réseau sans route entrante
                                      directe depuis Internet

  Internet Gateway                    Passerelle entre le VPC et Internet

  NAT Gateway                         Permet aux ressources privées
                                      d'initier des connexions vers
                                      l'extérieur

  Security Group                      Pare-feu stateful associé aux
                                      interfaces réseau

  ECS                                 Service d'orchestration de
                                      conteneurs AWS

  Fargate                             Exécution de conteneurs sans
                                      gestion de serveurs EC2

  ECR                                 Registre privé d'images Docker

  RDS                                 Service de bases de données
                                      relationnelles managé

  Secrets Manager                     Stockage sécurisé des secrets

  IAM                                 Gestion des identités et
                                      permissions AWS

  VPC Endpoint                        Accès privé depuis un VPC à un
                                      service AWS

  CloudFormation                      Infrastructure as Code AWS
  -----------------------------------------------------------------------
