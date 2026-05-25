# ☁️ Introduction à la Sécurité Cloud

<div align="center">

![Cloud Security](https://img.shields.io/badge/Cloud-Security-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=FF9900)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Zero Trust](https://img.shields.io/badge/Zero_Trust-Architecture-red?style=for-the-badge)
![Niveau](https://img.shields.io/badge/Niveau-Débutant_→_Intermédiaire-green?style=for-the-badge)

**Un guide pédagogique complet sur la sécurité cloud — AWS, Azure, IAM, S3, Zero Trust et bien plus.**

*Par [Maxime288](https://github.com/Maxime288)*

</div>

---

## 📋 Table des Matières

- [Pourquoi la sécurité cloud ?](#-pourquoi-la-sécurité-cloud-)
- [Les grands fournisseurs Cloud](#-les-grands-fournisseurs-cloud)
  - [Amazon Web Services (AWS)](#-amazon-web-services-aws)
  - [Microsoft Azure](#-microsoft-azure)
- [IAM — Gestion des Identités et Accès](#-iam--gestion-des-identités-et-accès)
- [Buckets S3 mal configurés](#-buckets-s3-mal-configurés)
- [Sécurité Cloud — Bonnes Pratiques](#-sécurité-cloud--bonnes-pratiques)
- [Zero Trust Architecture](#-zero-trust-architecture)
- [Labs & Exercices Pratiques](#-labs--exercices-pratiques)
- [Ressources & Outils](#-ressources--outils)
- [Lexique](#-lexique)

---

## 🌐 Pourquoi la sécurité cloud ?

Le cloud computing a révolutionné l'infrastructure informatique. Aujourd'hui, la majorité des entreprises hébergent leurs données, applications et services sur des plateformes cloud comme **AWS**, **Azure** ou **Google Cloud Platform (GCP)**.

Mais avec cette migration massive vient une surface d'attaque tout aussi massive. Les erreurs de configuration cloud sont la **première cause de fuites de données** dans les entreprises modernes.

> 📊 **Chiffres clés :**
> - 80% des entreprises du Fortune 500 utilisent AWS
> - Plus de **200 milliards** d'objets stockés dans S3
> - En 2023, les mauvaises configurations cloud ont exposé des **milliards de données sensibles**

**Ce guide t'apprend à :**
- Comprendre comment fonctionnent les grands clouds
- Identifier les erreurs de configuration courantes
- Appliquer les bonnes pratiques de sécurité
- Penser en mode **Zero Trust**

---

## 🏗️ Les grands fournisseurs Cloud

### ☁️ Amazon Web Services (AWS)

AWS est le leader mondial du cloud. Il propose plus de **200 services** allant du stockage à l'intelligence artificielle.

**Services essentiels à connaître :**

| Service | Description | Risque sécurité |
|---------|-------------|-----------------|
| **EC2** | Machines virtuelles | Ports ouverts, accès SSH exposé |
| **S3** | Stockage objet | Buckets publics, données exposées |
| **IAM** | Gestion des accès | Permissions trop larges |
| **RDS** | Bases de données | Instances exposées sur Internet |
| **Lambda** | Fonctions serverless | Variables d'environnement sensibles |
| **CloudTrail** | Journaux d'audit | Désactivé = pas de trace |
| **VPC** | Réseau virtuel privé | Règles de sécurité permissives |

**Modèle de responsabilité partagée AWS :**
```
┌─────────────────────────────────────────┐
│            RESPONSABILITÉ CLIENT        │
│  Données / IAM / Applications / OS      │
├─────────────────────────────────────────┤
│          RESPONSABILITÉ AWS             │
│  Hardware / Datacenters / Réseau physique│
└─────────────────────────────────────────┘
```
> ⚠️ AWS sécurise **l'infrastructure**. Toi, tu sécurises **ce que tu mets dedans**.

---

### 🔵 Microsoft Azure

Azure est le cloud de Microsoft, très utilisé en entreprise notamment grâce à son intégration avec Active Directory et les produits Microsoft 365.

**Services essentiels à connaître :**

| Service | Équivalent AWS | Description |
|---------|---------------|-------------|
| **Azure AD** | AWS IAM | Gestion des identités |
| **Blob Storage** | S3 | Stockage objet |
| **Azure VM** | EC2 | Machines virtuelles |
| **Azure Key Vault** | AWS Secrets Manager | Stockage de secrets |
| **Defender for Cloud** | AWS Security Hub | Posture de sécurité |
| **NSG** | Security Groups | Pare-feu réseau |

**Concept clé Azure : les Tenants**
Un **tenant** est une instance dédiée d'Azure AD pour ton organisation. C'est la frontière principale d'isolation dans Azure.

```
Tenant (Organisation)
    └── Subscriptions (Abonnements)
            └── Resource Groups
                    └── Resources (VMs, Storage, etc.)
```

---

## 🔑 IAM — Gestion des Identités et Accès

**IAM (Identity and Access Management)** est probablement le composant **le plus critique** de la sécurité cloud. La majorité des attaques cloud exploitent des configurations IAM défaillantes.

### Concepts fondamentaux

**Les 4 éléments clés IAM :**

```
👤 UTILISATEURS      →  Comptes individuels (humains)
👥 GROUPES           →  Regroupement d'utilisateurs
🤖 RÔLES             →  Identités temporaires pour services
📜 POLITIQUES        →  Règles qui définissent les permissions
```

### Le Principe du Moindre Privilège

> **Règle d'or :** Accorder **uniquement** les permissions nécessaires pour accomplir une tâche spécifique. Pas plus.

```json
// ❌ MAUVAIS — Accès total
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
}

// ✅ BON — Accès limité au strict nécessaire
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject"
  ],
  "Resource": "arn:aws:s3:::mon-bucket-specifique/*"
}
```

### Erreurs IAM les plus courantes

| Erreur | Risque | Solution |
|--------|--------|----------|
| Clés d'accès dans le code | ⚠️ CRITIQUE | Utiliser des rôles IAM |
| Politiques `AdministratorAccess` sur tout | ⚠️ CRITIQUE | Moindre privilège |
| Pas de MFA activé | 🔴 ÉLEVÉ | Activer MFA partout |
| Clés jamais rotation | 🔴 ÉLEVÉ | Rotation automatique |
| Comptes inactifs non supprimés | 🟡 MOYEN | Audit régulier |

### Détection de clés AWS exposées

Les clés AWS ont un format reconnaissable. Elles sont souvent accidentellement poussées sur GitHub :

```bash
# Format d'une clé d'accès AWS
AKIAIOSFODNN7EXAMPLE          # Access Key ID (commence par AKIA)
wJalrXUtnFEMI/K7MDENG/bPxRfi  # Secret Access Key

# Recherche dans un repo git
git log --all -p | grep -E "AKIA[0-9A-Z]{16}"
```

> 🔧 **Outil :** [truffleHog](https://github.com/trufflesecurity/trufflehog) — Scanne automatiquement les repos à la recherche de secrets.

---

## 🪣 Buckets S3 mal configurés

Les buckets S3 (Simple Storage Service) mal configurés sont **l'une des causes les plus fréquentes de fuites de données** dans le monde.

### Qu'est-ce qu'un bucket S3 ?

Un bucket S3 est un espace de stockage dans AWS. Les entreprises y stockent :
- Sauvegardes de bases de données
- Fichiers clients
- Logs d'applications
- Documents internes
- Images et médias

### Types de mauvaises configurations

#### 1. Bucket entièrement public
```
Accès public activé → N'importe qui sur Internet peut lire/écrire
```

#### 2. ACL (Access Control List) permissive
```
AllUsers:READ  → Tout le monde peut télécharger
AllUsers:WRITE → Tout le monde peut uploader des fichiers !
```

#### 3. Politique de bucket trop ouverte
```json
// ❌ DANGEREUX
{
  "Principal": "*",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::bucket-confidentiel/*"
}
```

### Découverte de buckets exposés

```bash
# Enumération de buckets S3
# Tester si un bucket existe et est public
curl -I https://BUCKET-NAME.s3.amazonaws.com/

# Lister le contenu d'un bucket public
aws s3 ls s3://nom-du-bucket --no-sign-request

# Outils spécialisés
# S3Scanner — Scan de buckets publics
python3 s3scanner.py --bucket nom-du-bucket
```

### Fuites célèbres liées à S3

| Incident | Données exposées | Cause |
|----------|-----------------|-------|
| Capital One (2019) | 100M+ clients | SSRF + rôle IAM mal configuré |
| Twitch (2021) | Code source complet | Mauvais contrôle d'accès |
| GoDaddy | 1.2M clients WordPress | Bucket accessible |

### Sécuriser un bucket S3

```bash
# Bloquer tout accès public (à faire systématiquement)
aws s3api put-public-access-block \
  --bucket MON-BUCKET \
  --public-access-block-configuration \
  "BlockPublicAcls=true,IgnorePublicAcls=true,\
   BlockPublicPolicy=true,RestrictPublicBuckets=true"

# Activer le chiffrement par défaut
aws s3api put-bucket-encryption \
  --bucket MON-BUCKET \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'

# Activer le versioning (protection contre les suppressions)
aws s3api put-bucket-versioning \
  --bucket MON-BUCKET \
  --versioning-configuration Status=Enabled
```

---

## 🛡️ Sécurité Cloud — Bonnes Pratiques

### Framework de sécurité : le CIS Benchmark

Le **CIS (Center for Internet Security)** publie des benchmarks de sécurité pour AWS et Azure. Ce sont les références de l'industrie.

### Les 10 commandements de la sécurité cloud

```
1.  🔐  Activer le MFA sur tous les comptes (surtout root/admin)
2.  🔑  Ne jamais coder des clés en dur dans le code
3.  📏  Appliquer le principe du moindre privilège
4.  📝  Logger TOUT (CloudTrail, Azure Monitor)
5.  🔒  Chiffrer les données au repos et en transit
6.  🌐  Isoler les ressources dans des réseaux privés (VPC/VNet)
7.  🔄  Faire une rotation régulière des clés et secrets
8.  👁️  Monitorer les comportements anormaux (GuardDuty)
9.  🗄️  Sauvegarder et tester les restaurations
10. 🔍  Auditer régulièrement les accès et configurations
```

### Outils de sécurité natifs

**AWS :**
| Outil | Rôle |
|-------|------|
| **AWS GuardDuty** | Détection de menaces (ML) |
| **AWS Security Hub** | Tableau de bord sécurité centralisé |
| **AWS Config** | Conformité des configurations |
| **AWS CloudTrail** | Journaux de tous les appels API |
| **AWS Macie** | Détection de données sensibles dans S3 |

**Azure :**
| Outil | Rôle |
|-------|------|
| **Microsoft Defender for Cloud** | CSPM + protection workloads |
| **Azure Sentinel** | SIEM cloud-native |
| **Azure Monitor** | Logs et métriques |
| **Azure Policy** | Conformité à grande échelle |

### CSPM — Cloud Security Posture Management

Les outils CSPM scannent ton environnement cloud en permanence pour détecter les mauvaises configurations.

```bash
# ScoutSuite — Audit multi-cloud open source
pip install scoutsuite
scout aws  # Audit complet AWS
scout azure --tenant TENANT-ID  # Audit Azure

# Prowler — Outil d'audit AWS
pip install prowler
prowler aws -M csv,json,html
```

---

## 🏰 Zero Trust Architecture

### Le vieux modèle : "Castle and Moat"

Pendant longtemps, la sécurité reposait sur le modèle **périmétrique** :
```
🏰 Internet → [Firewall] → Réseau interne "de confiance"
"Si tu es à l'intérieur, tu es sûr"
```

**Problèmes :**
- Un attaquant qui passe le firewall a accès à tout
- Les employés malveillants sont déjà "à l'intérieur"
- Le travail à distance casse le périmètre
- Le cloud n'a pas de périmètre physique

### Zero Trust : "Never Trust, Always Verify"

```
🔒 PRINCIPE FONDAMENTAL :
Ne faire confiance à PERSONNE et à RIEN par défaut.
Vérifier systématiquement CHAQUE accès, CHAQUE fois.
```

### Les 5 piliers du Zero Trust

```
┌──────────────────────────────────────────────────────┐
│                    ZERO TRUST                        │
├──────────────┬──────────────┬───────────────────────┤
│  IDENTITÉ    │   DEVICE     │      RÉSEAU           │
│  Qui es-tu ? │  Est-il sain?│  Accès minimal        │
├──────────────┴──────────────┴───────────────────────┤
│  APPLICATION          │      DONNÉES               │
│  Accès par session    │  Classifiées & chiffrées   │
└───────────────────────┴────────────────────────────┘
```

**Pilier 1 — Identité :**
- MFA obligatoire sur tout
- Authentification continue (pas juste à la connexion)
- Analyse comportementale (UEBA)

**Pilier 2 — Device :**
- Vérifier l'état du device à chaque connexion
- MDM (Mobile Device Management)
- Posture check (antivirus à jour ? OS patché ?)

**Pilier 3 — Réseau :**
- Micro-segmentation
- Accès réseau basé sur l'identité, pas l'IP
- Chiffrement de bout en bout

**Pilier 4 — Application :**
- Accès par application, pas par réseau
- SDP (Software Defined Perimeter)
- Vérification à chaque requête

**Pilier 5 — Données :**
- Classification des données
- DLP (Data Loss Prevention)
- Chiffrement + contrôle d'accès granulaire

### Zero Trust en pratique dans le Cloud

```
Ancien modèle :
Développeur → VPN → Accès à tout l'environnement AWS

Zero Trust :
Développeur → MFA → Vérification device → Rôle IAM limité
            → Accès uniquement à l'app spécifique
            → Session avec durée limitée
            → Logs de chaque action
```

**Frameworks de référence :**
- **NIST SP 800-207** — La référence officielle Zero Trust
- **BeyondCorp** (Google) — L'implémentation qui a popularisé le concept
- **CISA Zero Trust Maturity Model** — Pour les organisations gouvernementales

---

## 🧪 Labs & Exercices Pratiques

### Lab 1 — Audit d'un bucket S3

```bash
# 1. Créer un compte AWS Free Tier
# 2. Installer AWS CLI
pip install awscli
aws configure

# 3. Créer un bucket de test
aws s3 mb s3://mon-bucket-test-securite

# 4. Simuler une mauvaise configuration (à but pédagogique)
aws s3api put-bucket-acl --bucket mon-bucket-test-securite --acl public-read

# 5. Vérifier la configuration
aws s3api get-bucket-acl --bucket mon-bucket-test-securite

# 6. Corriger la configuration
aws s3api put-public-access-block \
  --bucket mon-bucket-test-securite \
  --public-access-block-configuration \
  "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

### Lab 2 — Analyse IAM avec IAM Access Analyzer

```bash
# Activer IAM Access Analyzer
aws accessanalyzer create-analyzer \
  --analyzer-name mon-analyzer \
  --type ACCOUNT

# Lister les findings (ressources exposées)
aws accessanalyzer list-findings \
  --analyzer-arn arn:aws:access-analyzer:eu-west-1:123456789:analyzer/mon-analyzer
```

### Lab 3 — Enumération avec ScoutSuite (environnement de test)

```bash
# Installation
pip install scoutsuite

# Audit AWS (nécessite des credentials configurés)
scout aws --report-name audit-securite

# Ouvre le rapport HTML généré
open scoutsuite-report/scoutsuite-results/scoutsuite_results.html
```

### Plateformes d'entraînement Cloud Security

| Plateforme | Description | Coût |
|------------|-------------|------|
| [CloudGoat (Rhino Security)](https://github.com/RhinoSecurityLabs/cloudgoat) | Environnement AWS vulnérable | Gratuit |
| [flaws.cloud](http://flaws.cloud) | CTF S3 et IAM | Gratuit |
| [flaws2.cloud](http://flaws2.cloud) | CTF cloud niveau avancé | Gratuit |
| [HackTheBox Cloud](https://hackthebox.com) | Labs cloud | Freemium |
| [TryHackMe AWS](https://tryhackme.com) | Parcours cloud sécurité | Freemium |

---

## 📚 Ressources & Outils

### Outils open source

| Outil | Usage | Lien |
|-------|-------|------|
| **ScoutSuite** | Audit multi-cloud | [GitHub](https://github.com/nccgroup/ScoutSuite) |
| **Prowler** | Audit AWS/Azure/GCP | [GitHub](https://github.com/prowler-cloud/prowler) |
| **Pacu** | Framework pentest AWS | [GitHub](https://github.com/RhinoSecurityLabs/pacu) |
| **CloudMapper** | Visualisation réseau AWS | [GitHub](https://github.com/duo-labs/cloudmapper) |
| **TruffleHog** | Détection de secrets | [GitHub](https://github.com/trufflesecurity/trufflehog) |
| **Steampipe** | Requêtes SQL sur le cloud | [Site](https://steampipe.io) |

### Certifications recommandées

```
Débutant :
├── AWS Cloud Practitioner (CLF-C02)
└── AZ-900 Microsoft Azure Fundamentals

Intermédiaire :
├── AWS Security Specialty (SCS-C02)
├── AZ-500 Azure Security Engineer
└── Google Professional Cloud Security Engineer

Expert :
└── CCSP (Certified Cloud Security Professional)
```

### Lectures recommandées

- 📖 [AWS Security Best Practices](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/)
- 📖 [NIST SP 800-207 — Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final)
- 📖 [CIS Benchmarks pour AWS et Azure](https://www.cisecurity.org/cis-benchmarks)
- 📖 [OWASP Cloud-Native Application Security Top 10](https://owasp.org/www-project-cloud-native-application-security-top-10/)

---

## 📖 Lexique

| Terme | Définition |
|-------|-----------|
| **IAM** | Identity and Access Management — gestion des identités et accès |
| **MFA** | Multi-Factor Authentication — double (ou triple) authentification |
| **S3** | Simple Storage Service — service de stockage objet d'AWS |
| **ACL** | Access Control List — liste de règles d'accès |
| **VPC** | Virtual Private Cloud — réseau virtuel isolé dans AWS |
| **Zero Trust** | Architecture où aucun acteur n'est considéré de confiance par défaut |
| **CSPM** | Cloud Security Posture Management — outil de gestion de la posture de sécurité cloud |
| **SIEM** | Security Information and Event Management — corrélation et analyse de logs |
| **Tenant** | Instance isolée dans Azure AD correspondant à une organisation |
| **Pentest** | Test d'intrusion — simulation d'attaque autorisée |
| **Moindre privilège** | Accorder uniquement les droits minimum nécessaires |
| **Rotation des clés** | Renouvellement régulier des clés d'accès |
| **SSRF** | Server-Side Request Forgery — attaque forçant le serveur à faire des requêtes internes |

---

## ⚠️ Disclaimer

> Ce guide est **strictement éducatif**. Les techniques présentées doivent uniquement être utilisées sur des environnements dont tu as l'autorisation explicite de tester.
>
> Toute utilisation non autorisée de ces connaissances peut être illégale et est contraire à l'éthique.

---

## 🤝 Contribution

Les contributions sont les bienvenues !

1. Fork le projet
2. Crée ta branche (`git checkout -b feature/ajout-contenu`)
3. Commit tes changements (`git commit -m 'Ajout section GCP'`)
4. Push (`git push origin feature/ajout-contenu`)
5. Ouvre une Pull Request

---

<div align="center">

**⭐ Si ce guide t'a été utile, laisse une étoile !**

[![GitHub](https://img.shields.io/badge/GitHub-Maxime288-181717?style=for-the-badge&logo=github)](https://github.com/Maxime288)

*Made with ❤️ for the cybersecurity community*

</div>
