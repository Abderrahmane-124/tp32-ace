# TP CI/CD Pipeline pour Microservices

## 📋 Objectifs pédagogiques

- Mettre en place Jenkins et configurer les outils (JDK, Maven, SonarScanner)
- Déployer SonarQube via Docker Compose et créer des projets + tokens par microservice
- Exposer Jenkins avec Ngrok et brancher GitHub via webhooks
- Créer un job Pipeline Jenkins et écrire un script de pipeline multi-stages
- Lancer/valider l'exécution (Jenkins, SonarQube, Docker)

---

## 🛠️ Prérequis

| Outil | Description |
|-------|-------------|
| JDK 17 | + variable JAVA_HOME configurée |
| Maven | Installé localement ou géré par Jenkins |
| Git | Ligne de commande |
| Docker | + Docker Compose |
| Jenkins | Installation locale |
| Ngrok | Compte + authtoken |
| GitHub | Accès au dépôt du projet |

---


## 📁 Structure du projet

```
jenkins2/
├── car/                 # Microservice Car
│   └── pom.xml
├── client/              # Microservice Client
│   └── pom.xml
├── gateway/             # API Gateway
│   └── pom.xml
├── server_eureka/       # Eureka Server
│   └── pom.xml
└── deploy/              # Docker Compose pour déploiement
    └── docker-compose.yml
```

---

## 🚀 Étapes de réalisation

### Étape 1: Récupération du projet GitHub

```bash
# Cloner le dépôt
git clone https://github.com/lachgar/jenkins2.git
cd jenkins2

# Vérifier la structure
ls
# Résultat attendu: car/ client/ gateway/ server_eureka/ deploy/
```

---

### Étape 2: Installation et configuration de Jenkins

#### 2.1 Installation
1. Télécharger Jenkins depuis [jenkins.io](https://www.jenkins.io/download/)
2. Exécuter l'installateur
3. Choisir **LocalSystem** comme type de service
4. Tester et choisir le port (par défaut: 8080)
5. Indiquer le chemin du JDK 17

#### 2.2 Configuration Maven dans Jenkins
1. Aller dans **Administrer Jenkins → Tools**
2. Dans la section Maven, cliquer **Ajouter Maven**
3. Nom: `maven` (⚠️ exactement ce nom!)
4. Chemin d'installation ou installation automatique

---

### Étape 3: Installation et configuration de SonarQube

#### 3.1 Démarrer SonarQube avec Docker Compose

```bash
# Utiliser le fichier sonarqube-compose.yml fourni
docker compose -f sonarqube-compose.yml up -d

# Vérifier les conteneurs
docker ps
# Résultat attendu: sonarqube et sonarqube-db démarrés
```

**Accès SonarQube**: http://localhost:9999  
**Identifiants par défaut**: admin / admin

#### 3.2 Créer les projets SonarQube

Dans SonarQube (http://localhost:9999):

1. **Créer projet "car"**
   - Projects → Create Project manually
   - Project key: `car`
   - Générer un token → Copier le token

2. **Créer projet "client"**
   - Projects → Create Project manually
   - Project key: `client`
   - Générer un token → Copier le token

#### 3.3 Configurer SonarQube dans Jenkins

**A) Installer SonarQube Scanner (Tools)**
1. Administrer Jenkins → Tools
2. SonarQube Scanner → Ajouter SonarQube Scanner
3. Nom: `SonarScanner`
4. Installation automatique

**B) Déclarer les serveurs SonarQube (System)**
1. Administrer Jenkins → System
2. Section **SonarQube servers**
3. Ajouter deux serveurs:

| Nom | URL | Token |
|-----|-----|-------|
| `SonarQube-Car` | http://localhost:9999 | Token du projet car |
| `SonarQube-Client` | http://localhost:9999 | Token du projet client |

> ⚠️ Les noms `SonarQube-Car` et `SonarQube-Client` doivent correspondre exactement au Jenkinsfile!

---

### Étape 4: Exposition Jenkins via Ngrok + Webhooks GitHub

#### 4.1 Configuration Ngrok

```bash
# Ajouter l'authtoken (une seule fois)
ngrok config add-authtoken <VOTRE_TOKEN>

# Lancer le tunnel
ngrok http http://localhost:8080
```

Copier l'URL publique affichée (ex: `https://xxxx.ngrok-free.app`)

#### 4.2 Configurer le Webhook GitHub

1. Ouvrir le dépôt GitHub → **Settings → Webhooks**
2. Cliquer **Add webhook**
3. Configuration:
   - **Payload URL**: `https://<URL_NGROK>/github-webhook/`
   - **Content type**: `application/json`
   - **Which events**: Just the push event
4. **Add webhook**

#### 4.3 Configurer GitHub dans Jenkins

1. Administrer Jenkins → System
2. Section GitHub → Ajouter l'URL du dépôt

---

### Étape 5: Création du Job Pipeline Jenkins

1. **Tableau de bord → Nouveau Item**
2. Nom: `cicd-microservices`
3. Type: **Pipeline**
4. **OK**

#### Configuration du job:
1. ✅ **GitHub project** → URL du dépôt
2. **Build Triggers** → ✅ **GitHub hook trigger for GITScm polling**
3. **Pipeline** → Definition: **Pipeline script**
4. Coller le contenu du fichier `Jenkinsfile`
5. **Sauvegarder**

---

### Étape 6: Script de Pipeline Jenkins

Le fichier `Jenkinsfile` fourni contient:

```groovy
pipeline {
    agent any
    
    tools {
        maven 'maven'
    }
    
    stages {
        stage('Cloner le dépôt') { ... }
        
        stage('Build and SonarQube Analysis') {
            parallel {
                stage('Car Service') { ... }      // Build + SonarQube
                stage('Client Service') { ... }   // Build + SonarQube
                stage('Gateway Service') { ... }  // Build seulement
                stage('Eureka Server') { ... }    // Build seulement
            }
        }
        
        stage('Docker Compose') { ... }  // Déploiement
    }
}
```

**Points clés:**
- `tools { maven 'maven' }` → Utilise Maven configuré à l'étape 2
- `parallel { ... }` → Exécution parallèle pour gagner du temps
- `withSonarQubeEnv('SonarQube-Car')` → Analyse car dans SonarQube
- `docker-compose up -d --build` → Déploiement des conteneurs

---

### Étape 7: Exécution et vérifications

#### 7.1 Lancer un build manuel
- Jenkins → Ouvrir le job → **Build Now**

#### 7.2 Vérifier les résultats

**Jenkins Console Output:**
- ✅ Clone du dépôt réussi
- ✅ Build Maven car/client/gateway/server_eureka
- ✅ Analyse SonarQube car et client
- ✅ Docker Compose exécuté

**SonarQube (http://localhost:9999):**
- Ouvrir projet `car` → Vérifier les métriques
- Ouvrir projet `client` → Vérifier les métriques

**Docker:**
```bash
docker ps
# Vérifier les conteneurs déployés
```

#### 7.3 Tester le déclenchement automatique

```bash
# Faire une modification
echo "# Test webhook" >> README.md
git add README.md
git commit -m "test: déclenchement webhook"
git push
```

Vérifier que Jenkins lance automatiquement un nouveau build.

---

## 🔧 Dépannage rapide

| Problème | Solution |
|----------|----------|
| Jenkins ne démarre pas | Port occupé → Changer le port |
| SonarQube inaccessible | Vérifier `docker ps` et port 9999 |
| Analyse SonarQube échoue | Vérifier le nom dans `withSonarQubeEnv()` correspond à Jenkins System |
| Webhook GitHub "failed" | URL Ngrok changée → Mettre à jour Payload URL |
| Docker Compose échoue | Jenkins n'a pas accès au daemon Docker |

---

## 📚 Fichiers du TP

| Fichier | Description |
|---------|-------------|
| `sonarqube-compose.yml` | Docker Compose pour SonarQube + PostgreSQL |
| `Jenkinsfile` | Script de pipeline Jenkins complet |
| `README.md` | Ce fichier de documentation |

