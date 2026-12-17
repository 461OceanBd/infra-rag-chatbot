# Infrastructure AWS --- RAG Chatbot

Documentation de l'infrastructure AWS définie avec AWS CloudFormation
pour le projet **RAG Chatbot**.

> **État du document :** décrit les six templates CloudFormation
> préparés dans `templates/`. Les ressources ne sont
> pas nécessairement déployées.
>
> **Région prévue :** `ca-central-1` (Canada Central / Montréal).
>
> **Important :** cette infrastructure est conçue comme une architecture
> réaliste de production, mais le déploiement actuel est prévu pour un
> test temporaire. Les ressources réseau (notamment les NAT Gateways et
> les VPC Endpoints) sont facturées tant qu'elles existent.

![Diagramme des ressources AWS](docs/resources-diagram.png)

## Structure du dépôt

```
.
├── README.md
├── docs/
│   ├── architecture.md          # Description détaillée de l'architecture
│   └── resources-diagram.png    # Diagramme des ressources
├── templates/                   # Templates CloudFormation (une stack par fichier)
└── single-template/
    └── rag-chatbot.yaml         # Version en un seul template
```

Pour le détail de l'architecture, voir [docs/architecture.md](docs/architecture.md).

------------------------------------------------------------------------

## 1. Vue d'ensemble

L'infrastructure est découpée en six stacks CloudFormation indépendantes
:

  -----------------------------------------------------------------------
  Template                Stack CloudFormation    Rôle
  ----------------------- ----------------------- -----------------------
  `vpc.yaml`              `rag-chatbot-vpc`       Réseau, sous-réseaux,
                                                  routage, NAT et VPC
                                                  Endpoints

  `s3.yaml`               `rag-chatbot-s3`        Stockage des documents

  `ecr.yaml`              `rag-chatbot-ecr`       Registre de l'image
                                                  Docker

  `rds.yaml`              `rag-chatbot-rds`       Base PostgreSQL

  `iam.yaml`              `rag-chatbot-iam`       Rôles et permissions
                                                  IAM

  `ecs.yaml`              `rag-chatbot-ecs`       Cluster ECS, définition
                                                  de tâche et service
                                                  Fargate
  -----------------------------------------------------------------------

Chaque fichier YAML est un **template** : il décrit les ressources à
créer. Lorsqu'un template est déployé, CloudFormation crée une **stack**
qui gère le cycle de vie de ces ressources.

Les stacks sont indépendantes, mais elles communiquent au moyen des
sorties CloudFormation (`Outputs` et `Export`) et des imports
(`!ImportValue`). Elles doivent donc être déployées dans l'ordre indiqué
plus bas.

Le fichier `main.yaml` présent dans le dossier est un placeholder. Il ne
pilote pas les six stacks et ne doit pas être déployé comme s'il
s'agissait d'un template parent.

### Schéma logique

``` text
                         Internet
                            |
                     Internet Gateway
                            |
                 +----------------------+
                 |    Sous-réseaux      |
                 |       publics        |
                 |   NAT Gateway x 2    |
                 +----------------------+
                      |            |
               NAT Gateway A  NAT Gateway B
                      |            |
             +----------------+ +----------------+
             | App privé A    | | App privé B    |
             | ECS Fargate    | | ECS Fargate    |
             +----------------+ +----------------+
                      |            |
                      +-----+------+
                            |
                 PostgreSQL / RDS
                 sous-réseaux DB privés

        S3 : stockage des documents
        ECR : stockage de l'image Docker
        Secrets Manager : identifiants PostgreSQL
        CloudWatch Logs : journaux de l'application
```

Le schéma est conceptuel : les VPC Endpoints donnent aussi un accès
privé à certains services AWS sans passer par les NAT Gateways.

------------------------------------------------------------------------

## 2. Réseau : `vpc.yaml`

Cette stack crée un VPC et sépare les ressources selon leur rôle.

### 2.1 VPC et plage d'adresses

-   VPC : `10.0.0.0/16`
-   DNS resolution et DNS hostnames activés.

La plage `10.0.0.0/16` fournit un espace d'adressage privé. Les
sous-réseaux utilisent chacun un bloc `/24`, soit 256 adresses IPv4 au
total (dont certaines réservées par AWS).

### 2.2 Sous-réseaux

  Sous-réseau                CIDR             AZ     Usage
  -------------------------- ---------------- ------ ---------------
  Public A                   `10.0.1.0/24`    AZ A   NAT Gateway A
  Public B                   `10.0.2.0/24`    AZ B   NAT Gateway B
  Application privé A        `10.0.11.0/24`   AZ A   Tâches ECS
  Application privé B        `10.0.12.0/24`   AZ B   Tâches ECS
  Base de données privée A   `10.0.21.0/24`   AZ A   RDS
  Base de données privée B   `10.0.22.0/24`   AZ B   RDS

Les sous-réseaux publics ont une route vers l'Internet Gateway. Les
sous-réseaux applicatifs privés sortent vers Internet par leur NAT
Gateway située dans la même AZ. Les sous-réseaux DB n'ont pas de route
Internet par défaut.

**Public ne signifie pas qu'une ressource est automatiquement accessible
depuis Internet.** Il faut notamment une route appropriée, une adresse
publique et des règles de sécurité autorisant le trafic. Les tâches ECS
sont configurées sans IP publique.

### 2.3 NAT Gateways

Deux NAT Gateways sont créées, une dans chaque sous-réseau public.

Elles permettent aux ressources privées d'initier des connexions vers
Internet (par exemple pour appeler une API externe de modèle d'IA), sans
accepter directement de connexions entrantes initiées depuis Internet.

Le routage applicatif est réparti par AZ : - App privé A → NAT A. - App
privé B → NAT B.

Les NAT Gateways sont facturées à l'heure et selon le volume de données
traité.

### 2.4 VPC Endpoints

La stack ajoute des endpoints pour éviter de faire transiter certains
échanges AWS par Internet/NAT :

  Endpoint          Type        Utilité
  ----------------- ----------- --------------------------------------
  S3                Gateway     Accès privé au bucket S3
  ECR API           Interface   Appels à l'API ECR
  ECR DKR           Interface   Téléchargement des images depuis ECR
  CloudWatch Logs   Interface   Envoi des logs
  Secrets Manager   Interface   Lecture des secrets

Les endpoints Interface utilisent un groupe de sécurité qui autorise
HTTPS (TCP 443) depuis les plages des sous-réseaux applicatifs.

Le Gateway Endpoint S3 est associé aux tables de routage applicatives.
Il n'a pas de coût horaire, contrairement aux endpoints Interface.

### 2.5 Groupes de sécurité

La stack VPC crée le groupe de sécurité des tâches ECS. Il sert de
référence au groupe de sécurité RDS, qui autorise PostgreSQL (TCP 5432)
uniquement depuis ce groupe ECS.

Cette organisation évite une dépendance circulaire entre les stacks VPC,
RDS et ECS.

### Exports produits par la stack VPC

-   `rag-chatbot-vpc-id`
-   `rag-chatbot-public-subnet-a-id`
-   `rag-chatbot-public-subnet-b-id`
-   `rag-chatbot-app-private-subnet-a-id`
-   `rag-chatbot-app-private-subnet-b-id`
-   `rag-chatbot-db-private-subnet-a-id`
-   `rag-chatbot-db-private-subnet-b-id`
-   `rag-chatbot-ecs-security-group-id`

------------------------------------------------------------------------

## 3. Stockage des documents : `s3.yaml`

Cette stack crée le bucket S3 utilisé par l'application pour stocker les
documents du RAG.

Configuration prévue : - bucket privé ; - blocage des accès publics ; -
chiffrement serveur SSE-S3 (AES-256) ; - versioning activé ; - bucket
policy qui refuse les requêtes non chiffrées en transit
(`aws:SecureTransport = false`).

Le versioning conserve les anciennes versions d'un objet lorsqu'il est
remplacé ou supprimé. C'est utile pour récupérer une version précédente,
mais cela signifie qu'un simple `delete-object` ne suffit pas toujours à
vider le bucket.

Le rôle IAM de l'application reçoit les permissions nécessaires pour : -
lister le bucket ; - lire les objets ; - écrire les objets ; - supprimer
les objets.

**Export :** `rag-chatbot-documents-bucket-arn`.

**Suppression :** la stack est configurée pour supprimer le bucket, mais
CloudFormation ne peut pas supprimer un bucket S3 qui contient encore
des objets. Il faudra supprimer les objets, leurs anciennes versions et
les delete markers avant de supprimer la stack.

------------------------------------------------------------------------

## 4. Registre Docker : `ecr.yaml`

Cette stack crée le repository Amazon ECR :

-   nom : `rag-chatbot` ;
-   tags immuables (`IMMUTABLE`) ;
-   scan Basic à l'envoi de l'image ;
-   `EmptyOnDelete: true` pour permettre de vider le repository lors de
    sa suppression par CloudFormation.

Comme les tags sont immuables, un tag déjà utilisé ne peut pas être
réécrit. Pour une nouvelle version, utiliser un nouveau tag (par exemple
`v2`, puis `v3`).

**Export :** `rag-chatbot-ecr-repository-uri`.

L'image doit être construite et poussée dans ECR **avant** le
déploiement de la stack ECS, car la définition de tâche référence
l'image `:v1`.

------------------------------------------------------------------------

## 5. Base de données : `rds.yaml`

Cette stack crée une instance Amazon RDS PostgreSQL.

Configuration prévue : - PostgreSQL 16 ; - instance `db.t4g.micro` ; -
stockage gp3 de 20 Gio ; - stockage chiffré ; - base initiale
`ragchatbot` ; - accès privé uniquement (`PubliclyAccessible: false`)
; - groupe de sous-réseaux DB réparti sur les deux sous-réseaux privés
; - groupe de sécurité autorisant TCP 5432 depuis le groupe de sécurité
ECS ; - instance non Multi-AZ pour ce test ; - rétention des sauvegardes
configurée à 7 jours.

### 5.1 Deux identités de base de données

La configuration prévoit deux identités distinctes :

1.  **Utilisateur administrateur `rag_admin`** : son mot de passe est
    généré et géré par RDS dans un secret Secrets Manager.
2.  **Utilisateur applicatif `rag_app`** : son mot de passe est généré
    dans le secret `rag-chatbot/database/app`.

Le secret applicatif ne crée pas automatiquement le rôle PostgreSQL
correspondant. Après la création de RDS, il faudra se connecter à la
base avec l'administrateur, récupérer le mot de passe du secret
applicatif, puis créer le rôle PostgreSQL `rag_app` et lui accorder les
droits nécessaires.

Exemple SQL à adapter aux besoins réels de l'application :

``` sql
CREATE ROLE rag_app WITH LOGIN PASSWORD '<mot-de-passe-du-secret-applicatif>';

GRANT CONNECT ON DATABASE ragchatbot TO rag_app;
GRANT USAGE, CREATE ON SCHEMA public TO rag_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO rag_app;
GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA public TO rag_app;

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO rag_app;

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT USAGE, SELECT, UPDATE ON SEQUENCES TO rag_app;
```

Ces permissions sont un point de départ pour une application qui gère
son schéma (par exemple avec Liquibase). Elles sont volontairement plus
larges que des permissions strictement limitées à l'exécution. Pour un
environnement de production, séparer les droits de migration et les
droits runtime est préférable.

### 5.2 Secrets

-   Secret maître : généré et géré par RDS (`MasterUserSecret`).
-   Secret applicatif : `rag-chatbot/database/app`, contenant notamment
    `username` et `password`.

La tâche ECS récupère le mot de passe applicatif depuis Secrets Manager.
Le mot de passe n'est donc pas écrit en clair dans le template ECS.

### Exports produits par RDS

-   `rag-chatbot-db-endpoint-address`
-   `rag-chatbot-db-endpoint-port`
-   `rag-chatbot-db-master-secret-arn`
-   `rag-chatbot-app-db-secret-arn`

------------------------------------------------------------------------

## 6. Permissions : `iam.yaml`

Cette stack crée deux rôles IAM utilisés par ECS.

### 6.1 Rôle d'exécution ECS (`ECSExecutionRole`)

Ce rôle est utilisé par l'agent ECS/Fargate pour les opérations
nécessaires au démarrage du conteneur : - récupérer l'image depuis ECR
; - envoyer les logs vers CloudWatch Logs ; - lire le secret applicatif
dans Secrets Manager.

Il reçoit la policy gérée `AmazonECSTaskExecutionRolePolicy` et une
permission `secretsmanager:GetSecretValue` limitée au secret applicatif.

### 6.2 Rôle applicatif (`SpringBootTaskRole`)

Ce rôle est disponible pour le code de l'application une fois le
conteneur lancé.

Il autorise l'application à lire, écrire et supprimer les objets du
bucket S3, ainsi qu'à lister ce bucket.

**Différence essentielle :** - Execution Role : permissions nécessaires
au démarrage et à l'exécution technique de la tâche par ECS. - Task Role
: permissions AWS utilisées par le code de l'application.

La stack définit explicitement les noms des rôles. Son déploiement doit
donc autoriser la création de ressources IAM nommées avec
`CAPABILITY_NAMED_IAM`.

### Exports produits par IAM

-   `rag-chatbot-springboot-task-role-arn`
-   `rag-chatbot-ecs-execution-role-arn`

------------------------------------------------------------------------

## 7. Exécution de l'application : `ecs.yaml`

Cette stack crée : - un cluster ECS `rag-chatbot-cluster` ; - une
définition de tâche Fargate `rag-chatbot` ; - un service ECS
`rag-chatbot-service` ; - un groupe de logs CloudWatch
`/ecs/rag-chatbot`.

### 7.1 Définition de tâche

Configuration prévue : - lancement Fargate ; - réseau `awsvpc` ; - 0,5
vCPU (`512` CPU units) ; - 1 Gio de mémoire ; - image ECR
`rag-chatbot:v1` ; - port applicatif `8080` ; - profil Spring `prod`.

Les variables d'environnement définissent l'URL JDBC et le nom
d'utilisateur `rag_app`. Le mot de passe est injecté depuis Secrets
Manager dans `SPRING_DATASOURCE_PASSWORD`.

La configuration des logs utilise le driver `awslogs`, avec le groupe
`/ecs/rag-chatbot` et le préfixe `springboot`.

### 7.2 Service ECS

Le service démarre une tâche (`DesiredCount: 1`) dans les sous-réseaux
applicatifs privés A et B. `AssignPublicIp` est désactivé.

Le fait de fournir deux sous-réseaux permet au scheduler ECS de placer
la tâche dans l'un ou l'autre. Cela ne signifie pas que deux tâches sont
lancées.

### 7.3 Accès HTTP à l'application : limite actuelle

**La configuration actuelle ne crée pas d'Application Load Balancer
(ALB), de listener ni de target group.** Les tâches n'ont pas d'adresse
IP publique et le groupe de sécurité ECS n'expose pas de port HTTP à
Internet.

En conséquence, le service peut démarrer et produire des logs, mais
l'API Spring Boot n'est pas encore exposée pour être appelée depuis un
navigateur ou un client externe.

Pour tester les endpoints HTTP depuis l'extérieur, il faudra ajouter un
point d'entrée, généralement un ALB public avec : - un target group
ciblant le port 8080 ; - un listener HTTP ou HTTPS ; - des règles de
sécurité adaptées ; - une règle entrante sur le groupe de sécurité ECS
autorisant le trafic depuis le groupe de sécurité de l'ALB.

Ne pas ouvrir directement le port 8080 à `0.0.0.0/0` sur les tâches
privées comme solution permanente.

------------------------------------------------------------------------

## 8. Dépendances entre stacks et ordre de déploiement

Les exports/imports imposent l'ordre suivant :

``` text
VPC
 ├── S3
 ├── ECR
 ├── RDS
 │    └── IAM (IAM importe le secret applicatif de RDS et l'ARN S3)
 └── IAM
      └── ECS (importe les rôles IAM, ECR, RDS et le réseau VPC)
```

Ordre opérationnel recommandé :

1.  VPC
2.  S3
3.  ECR
4.  RDS
5.  IAM
6.  Construire et pousser l'image Docker `v1` dans ECR
7.  Créer le rôle PostgreSQL `rag_app` dans RDS
8.  ECS

Les stacks S3 et ECR peuvent être déployées après le VPC. L'ordre
ci-dessus est volontairement simple et permet de suivre les dépendances.

CloudFormation ne déploie pas automatiquement ces six fichiers dans le
bon ordre : il faut lancer chaque déploiement séparément.

------------------------------------------------------------------------

## 9. Préparer AWS CLI

Les commandes ci-dessous sont prévues pour Git Bash, depuis la racine du
projet, sauf indication contraire.

Vérifier le compte AWS utilisé :

``` bash
aws sts get-caller-identity
```

Vérifier la région configurée :

``` bash
aws configure get region
```

La région cible de cette documentation est `ca-central-1`. Les commandes
de déploiement la précisent explicitement afin d'éviter toute ambiguïté.

Se placer dans le dossier des templates :

``` bash
cd templates
```

------------------------------------------------------------------------

## 10. Déployer les stacks

Les commandes suivantes créent réellement des ressources AWS et peuvent
déclencher une facturation.

Depuis `templates/` :

``` bash
aws cloudformation deploy --template-file vpc.yaml --stack-name rag-chatbot-vpc --region ca-central-1
```

``` bash
aws cloudformation deploy --template-file s3.yaml --stack-name rag-chatbot-s3 --region ca-central-1
```

``` bash
aws cloudformation deploy --template-file ecr.yaml --stack-name rag-chatbot-ecr --region ca-central-1
```

``` bash
aws cloudformation deploy --template-file rds.yaml --stack-name rag-chatbot-rds --region ca-central-1
```

``` bash
aws cloudformation deploy --template-file iam.yaml --stack-name rag-chatbot-iam --region ca-central-1 --capabilities CAPABILITY_NAMED_IAM
```

La stack ECS ne doit être déployée qu'après la publication de l'image
`v1` dans ECR et la création du rôle PostgreSQL `rag_app` :

``` bash
aws cloudformation deploy --template-file ecs.yaml --stack-name rag-chatbot-ecs --region ca-central-1
```

Pour suivre les stacks :

``` bash
aws cloudformation list-stacks --region ca-central-1 --stack-status-filter CREATE_IN_PROGRESS CREATE_COMPLETE UPDATE_IN_PROGRESS UPDATE_COMPLETE ROLLBACK_IN_PROGRESS ROLLBACK_COMPLETE
```

Pour consulter les événements d'une stack :

``` bash
aws cloudformation describe-stack-events --stack-name rag-chatbot-vpc --region ca-central-1
```

Remplacer le nom de stack selon le composant à diagnostiquer.

------------------------------------------------------------------------

## 11. Construire et publier l'image Docker dans ECR

À effectuer depuis la racine du projet, après la création de la stack
ECR.

Récupérer dynamiquement l'identifiant du compte et l'URI ECR :

``` bash
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
ECR_URI=$(aws cloudformation describe-stacks --stack-name rag-chatbot-ecr --region ca-central-1 --query "Stacks[0].Outputs[?OutputKey=='RagChatbotRepositoryUri'].OutputValue" --output text)
```

S'authentifier auprès d'ECR :

``` bash
aws ecr get-login-password --region ca-central-1 | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.ca-central-1.amazonaws.com
```

Construire l'image :

``` bash
docker build -t rag-chatbot:v1 .
```

Taguer l'image avec l'URI ECR :

``` bash
docker tag rag-chatbot:v1 ${ECR_URI}:v1
```

Pousser l'image :

``` bash
docker push ${ECR_URI}:v1
```

Le tag `v1` est immuable. Pour publier une nouvelle image, choisir un
nouveau tag et mettre à jour la définition de tâche ECS en conséquence.

------------------------------------------------------------------------

## 12. Vérifier ECS et les logs

Lister les services du cluster :

``` bash
aws ecs list-services --cluster rag-chatbot-cluster --region ca-central-1
```

Décrire le service :

``` bash
aws ecs describe-services --cluster rag-chatbot-cluster --services rag-chatbot-service --region ca-central-1
```

Suivre les logs de l'application :

``` bash
aws logs tail /ecs/rag-chatbot --follow --region ca-central-1
```

Si la tâche ne démarre pas, vérifier notamment : - que l'image `v1`
existe dans ECR ; - que les rôles IAM et leurs permissions sont corrects
; - que le secret applicatif existe et contient la clé `password` ; -
que le rôle PostgreSQL `rag_app` a bien été créé ; - que les règles
réseau permettent à ECS de joindre RDS ; - les événements du service ECS
et les logs CloudWatch.

------------------------------------------------------------------------

## 13. Suppression complète de l'infrastructure

La suppression doit se faire dans l'ordre inverse des dépendances :

1.  ECS
2.  IAM
3.  RDS
4.  ECR
5.  S3
6.  VPC

Exemples :

``` bash
aws cloudformation delete-stack --stack-name rag-chatbot-ecs --region ca-central-1
```

``` bash
aws cloudformation delete-stack --stack-name rag-chatbot-iam --region ca-central-1
```

``` bash
aws cloudformation delete-stack --stack-name rag-chatbot-rds --region ca-central-1
```

``` bash
aws cloudformation delete-stack --stack-name rag-chatbot-ecr --region ca-central-1
```

``` bash
aws cloudformation delete-stack --stack-name rag-chatbot-s3 --region ca-central-1
```

``` bash
aws cloudformation delete-stack --stack-name rag-chatbot-vpc --region ca-central-1
```

**Attendre que chaque stack soit effectivement supprimée avant de
supprimer la suivante.** En particulier, les exports d'une stack ne
peuvent pas être supprimés tant qu'une autre stack les importe encore.

### 13.1 Attention au bucket S3 versionné

Avant de supprimer la stack S3, vider le bucket : - supprimer tous les
objets ; - supprimer toutes les anciennes versions ; - supprimer les
delete markers.

Un bucket versionné qui contient encore des versions peut empêcher la
suppression de la stack.

### 13.2 Attention aux secrets et à RDS

La base RDS est configurée avec `DeletionPolicy: Delete` et
`DeletionProtection: false` : sa suppression ne conserve pas de snapshot
final via cette politique.

Les secrets Secrets Manager peuvent être placés en période de
récupération après suppression. Vérifier leur état dans Secrets Manager
si un nom de secret doit être réutilisé immédiatement.

### 13.3 Vérifier la suppression

Consulter les stacks restantes :

``` bash
aws cloudformation list-stacks --region ca-central-1 --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE DELETE_IN_PROGRESS DELETE_FAILED
```

Vérifier également dans la console AWS que les ressources facturables
ont bien disparu, en particulier : - NAT Gateways ; - VPC Interface
Endpoints ; - instance RDS ; - tâches et services ECS ; - volumes ou
ressources résiduelles éventuelles.

Ne pas considérer la suppression terminée tant qu'une stack est en
`DELETE_FAILED` ou qu'une ressource facturable subsiste.

------------------------------------------------------------------------

## 14. Coûts et précautions

Les ressources les plus susceptibles de générer des coûts même lorsque
l'application ne traite aucune requête sont : - les deux NAT Gateways
; - les quatre familles de VPC Interface Endpoints (avec une interface
par AZ, selon la configuration) ; - l'instance RDS et son stockage ; -
les ressources ECS lorsqu'une tâche tourne ; - les secrets Secrets
Manager ; - les logs et le stockage S3/ECR selon leur usage.

Le coût exact dépend de la durée, du volume de données, de la région et
des tarifs AWS en vigueur. Les NAT Gateways et endpoints Interface sont
particulièrement importants à supprimer après le test.

Cette architecture est volontairement conservée dans une forme proche
d'une architecture de production. Pour un simple test, il serait
possible de réduire certains composants, mais ce n'est pas l'objectif de
cette configuration.

------------------------------------------------------------------------

## 15. Points à connaître avant le premier déploiement

-   Les six stacks sont indépendantes : lancer chaque commande
    séparément.
-   `main.yaml` n'est pas un orchestrateur.
-   La stack IAM nécessite `CAPABILITY_NAMED_IAM`.
-   L'image ECR `v1` doit exister avant le déploiement ECS.
-   Le secret applicatif ne crée pas le rôle PostgreSQL `rag_app` : il
    faut le créer dans la base.
-   Aucun ALB n'est encore défini : l'API n'est donc pas exposée à
    Internet.
-   Le bucket S3 versionné doit être vidé de ses objets et versions
    avant suppression.
-   Les ressources réseau sont facturées dès leur création ; supprimer
    les stacks après le test.
-   Les templates ont été acceptés par
    `aws cloudformation validate-template`, mais cette validation
    vérifie principalement la structure du template. Elle ne garantit
    pas que toutes les ressources pourront être créées avec les quotas,
    permissions, paramètres et disponibilités du compte AWS.


## Resumé pour démarrer la stack :

`aws cloudformation deploy --template-file vpc.yaml --stack-name rag-chatbot-vpc --region ca-central-1`

`aws cloudformation deploy --template-file s3.yaml --stack-name rag-chatbot-s3 --region ca-central-1`

`aws cloudformation deploy --template-file ecr.yaml --stack-name rag-chatbot-ecr --region ca-central-1`

`aws cloudformation deploy --template-file rds.yaml --stack-name rag-chatbot-rds --region ca-central-1`

`aws cloudformation deploy --template-file iam.yaml --stack-name rag-chatbot-iam --region ca-central-1 --capabilities CAPABILITY_NAMED_IAM`

- recup l'uri du dépot : `aws ecr describe-repositories --repository-names rag-chatbot --region ca-central-1 --query "repositories[0].repositoryUri" --output text`

- créer le jar du projet puis : `docker build -t rag-chatbot:v1 .`

- authent Docker auprès de ECR : `aws ecr get-login-password --region ca-central-1 | docker login --username AWS --password-stdin TON_URI_ECR`

- tag de l'image pour ECR : `docker tag rag-chatbot:v1 TON_URI_ECR:v1`

- push de l'image vers ECR : `docker push TON_URI_ECR:v1`

- initier un CLoudShell vers le rag (attention bien choisir le security group de l'ecs).
- `psql 'host=<ENDPOINT_RDS> port=5432 user=rag_admin dbname=ragchatbot sslrootcert=/certs/global-bundle.pem sslmode=verify-full'`
-  Puis creer l'utilisateur de db : `CREATE ROLE rag_app WITH LOGIN;`
- `\password rag_app` puis entrer le password du secret manager
- accorder les droit de l'app a se connecter a la bdd : `GRANT CONNECT ON DATABASE ragchatbot TO rag_app;`  puis les droits sur les schémas : `GRANT USAGE, CREATE ON SCHEMA public TO rag_app;` puis pour les tables : `GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO rag_app;` , pour les sequences : `GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA public TO rag_app;`, puis : `ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO rag_app;` puis `ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT USAGE, SELECT, UPDATE ON SEQUENCES TO rag_app;`

`aws cloudformation deploy --template-file ecs.yaml --stack-name rag-chatbot-ecs --region ca-central-1`


-----------------------------------------------------
## Pour supprimer les stacks

- `aws cloudformation list-stacks --region ca-central-1 --query "StackSummaries[?StackStatus!='DELETE_COMPLETE'].[StackName,StackStatus]" --output table` pour voir les stacks existantes

puis :
`aws cloudformation delete-stack --stack-name rag-chatbot-ecs --region ca-central-1`
`aws cloudformation delete-stack --stack-name rag-chatbot-iam --region ca-central-1`
`aws cloudformation delete-stack --stack-name rag-chatbot-rds --region ca-central-1`
`aws cloudformation delete-stack --stack-name rag-chatbot-ecr --region ca-central-1`
`aws cloudformation delete-stack --stack-name rag-chatbot-s3 --region ca-central-1`
`aws cloudformation delete-stack --stack-name rag-chatbot-vpc --region ca-central-1`

verif finale :
`aws cloudformation list-stacks --region ca-central-1 --query "StackSummaries[?contains(StackName, 'rag-chatbot') && StackStatus!='DELETE_COMPLETE'].[StackName,StackStatus]" --output table`