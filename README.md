# ⚡ Système de Surveillance Intelligente des Transformateurs — EDG Kaloum

![Java](https://img.shields.io/badge/Java-17-007396.svg?style=for-the-badge&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F.svg?style=for-the-badge&logo=spring)
![Python](https://img.shields.io/badge/Python-3.11-3776AB.svg?style=for-the-badge&logo=python)
![React](https://img.shields.io/badge/React-18.x-61DAFB.svg?style=for-the-badge&logo=react)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1.svg?style=for-the-badge&logo=mysql)
![MQTT](https://img.shields.io/badge/MQTT-3.1.1-00A2ED.svg?style=for-the-badge&logo=mqtt)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00.svg?style=for-the-badge&logo=tensorflow)
![Maven](https://img.shields.io/badge/Maven-3.8.6-C71A36.svg?style=for-the-badge&logo=apache-maven)

> **Maintenance Prédictive 4.0** — Plateforme IoT intelligente de surveillance en temps réel des transformateurs de distribution HTA/BT du réseau EDG de la commune de Kaloum, Conakry, Guinée.

---

## 📌 Description du Projet

Le **Système de Surveillance EDG** est une plateforme IoT industrielle conçue pour monitorer, alerter et prédire les défaillances des transformateurs électriques en temps réel sur l'ensemble de la commune de Kaloum à Conakry.

La plateforme intègre des **capteurs industriels multi-paramètres** (température, vibrations, courants de phase, qualité d'huile, humidité), une **transmission MQTT** fiable, des **modèles d'IA prédictive avancés** (LSTM + Isolation Forest), et un **tableau de bord React moderne** avec carte interactive, jumeaux numériques et prévisions sur 7 jours.

**Objectif** : Réduire les pannes non planifiées, optimiser la maintenance préventive et améliorer la fiabilité du réseau électrique de l'EDG en Guinée.

Ce système a été présenté à la **Direction Générale d'Électricité de Guinée (EDG)** en janvier 2026 dans le cadre d'un projet de déploiement sur 20 transformateurs de la commune de Kaloum.

---

## 💡 Fonctionnalités Clés

### 👤 Pour les Administrateurs & Superviseurs
- Gestion complète RBAC (ADMIN, SUPERVISEUR, TECHNICIEN, ANALYSTE)
- Carte interactive en temps réel des 20 transformateurs (GPS + code couleur par statut)
- Tableau de bord de santé globale du réseau
- Interface de gestion et d'entraînement des modèles IA
- Génération automatique de rapports PDF/Excel
- Journal d'audit et traçabilité des événements

### 👷 Pour les Techniciens
- Alertes mobiles géolocalisées avec priorité de criticité
- Génération automatique d'ordres de travail
- Historique complet de maintenance par transformateur
- Vue jumeau numérique (diagramme thermique + phaseur)
- Investigation d'anomalie en un clic

### 📊 Pour les Analystes
- Prévisions multi-horizons sur 1, 3 et 7 jours (température, vibration, charge, déséquilibre)
- Détection d'anomalies avec score de confiance (Isolation Forest)
- Analyse des tendances historiques (24h / 30 jours)
- Recommandations de maintenance prédictive
- Intervalles de confiance (Monte Carlo Dropout)

### 🔬 Points Techniques Forts
- **Données capteurs en temps réel** : température huile/enroulement, vibrations 3 axes, bruit acoustique, courants 3 phases + neutre, tension, niveau/qualité/quantité d'huile, humidité
- **Transmission MQTT** via broker Mosquitto (protocole publish/subscribe léger et fiable)
- **IA embarquée** : LSTM multivariable + Isolation Forest, entraînement incrémental, transfer learning
- **Simulateur complet** de 20 transformateurs avec physique réaliste (inertie thermique, dégradation Arrhenius, pannes en cascade)
- **Mises à jour WebSocket** en temps réel côté frontend
- **Connection pool MySQL** (10 connexions simultanées) pour la performance sous charge

---

## 🛠️ Technologies Utilisées

### 🔷 Module Backend (Java / Spring Boot)
| Technologie | Version | Usage |
|---|---|---|
| Java | 17 | Langage principal |
| Spring Boot | 3.2 | Framework applicatif |
| Spring Security + JWT | 6.x | Authentification et autorisation RBAC |
| Spring Data JPA + Hibernate | 3.x | Accès base de données |
| Eclipse Paho (MQTT) | 1.2.5 | Client MQTT pour consommation des capteurs |
| WebSocket + STOMP | — | Mises à jour temps réel vers le frontend |
| MySQL | 8.0 | Base de données relationnelle |
| Maven | 3.8.6 | Gestion des dépendances et build |

### 🤖 Module IA (Python / TensorFlow)
| Technologie | Version | Usage |
|---|---|---|
| Python | 3.11 | Langage du service IA |
| TensorFlow / Keras | 2.x | Modèles LSTM de prédiction |
| Scikit-learn | 1.x | Isolation Forest (détection d'anomalies) |
| Flask + Flask-CORS | 3.x | API REST du microservice IA |
| MySQL Connector | 8.x | Accès base de données depuis Python |
| NumPy / Pandas | — | Ingénierie des features et preprocessing |

### ⚛️ Module Frontend (React / Vite)
| Technologie | Version | Usage |
|---|---|---|
| React | 18.x | Framework UI |
| Vite | 5.x | Bundler et serveur de développement |
| React Leaflet | 4.x | Carte interactive avec positions GPS |
| Recharts | 2.x | Graphiques et visualisations de données |
| Tailwind CSS | 3.x | Styles et composants UI |
| Lucide React | 0.383 | Bibliothèque d'icônes |
| Axios | 1.x | Appels HTTP vers l'API REST |

### 📡 Module Simulateur (Java)
| Technologie | Usage |
|---|---|
| Java 17 | Simulateur autonome de 20 transformateurs |
| Eclipse Paho (MQTT) | Publication des données capteurs vers le broker |
| Physique réaliste | Inertie thermique, dégradation Arrhenius, déséquilibre de charge |

---

## 🗂️ Structure du Projet

```
EDG/
├── README.md
├── LICENSE
├── .gitignore
├── docker-compose.yml                 # Lancement full-stack simplifié (optionnel)
├── .github/
│   └── workflows/
│       └── ci-cd.yml                  # GitHub Actions (build + tests)
│
├── database/                          # Module 0 — Base de données partagée
│   ├── edg-mysql-schema-complete.sql  # Schéma complet + 20 transformateurs + users + vues
│   ├── init-data.sql                  # Données d'initialisation supplémentaires
│   └── migrations/                    # Dossier Flyway/Liquibase (futur)
│
├── simulator/                         # ==================== MODULE 1 : SIMULATEUR ====================
│   ├── pom.xml
│   └── src/main/java/com/edg/iot/simulator/
│       ├── SimulatorMain.java                    # Point d'entrée (20 transformateurs)
│       ├── MQTTPublisher.java                    # Publication MQTT
│       ├── TransformerSensor.java
│       ├── scenarios/
│       │   └── RealisticScenarioManager.java     # Scénarios de pannes réalistes
│       └── physics/
│           └── TransformerPhysicsEngine.java     # Moteur physique (Arrhenius, inertie thermique)
│
├── backend/                           # ==================== MODULE 2 : BACKEND SPRING BOOT ====================
│   ├── pom.xml
│   └── src/main/java/com/edg/monitoring/
│       ├── TransformerMonitoringApplication.java
│       ├── config/                    # WebSocket, Cache, Async, Seuils
│       ├── controller/                # REST Controllers (Transformer, Auth, Prediction, Admin...)
│       ├── service/                   # Services métier (IA, Rapports, Email, PDF...)
│       ├── repository/                # Interfaces JPA
│       ├── model/                     # Entités JPA (Transformer, SensorReading, Alert...)
│       ├── dto/                       # Objets de transfert (TransformerDTO, ForecastDTO...)
│       ├── security/                  # JWT (JwtUtils, CustomUserDetailsService)
│       └── util/
│
├── ai-service/                        # ==================== MODULE 3 : SERVICE IA ====================
│   ├── requirements.txt
│   ├── anomaly_detector.py            # Classe principale EnhancedAIPredictor (LSTM + Isolation Forest)
│   ├── api_server.py                  # Endpoints Flask
│   ├── train_all_models.py            # Script d'entraînement en batch (parallèle)
│   └── models/                        # Modèles sauvegardés (*.h5, *.pkl, registry.json)
│
├── frontend/                          # ==================== MODULE 4 : FRONTEND REACT ====================
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── src/
│       ├── components/
│       │   ├── EDGKaloumDashboard.jsx          # Dashboard principal
│       │   ├── TransformerTable.jsx
│       │   ├── PredictionDashboard.jsx
│       │   ├── AnomalyScoreDisplay.jsx
│       │   ├── TransformerThermalView.jsx      # Jumeau numérique thermique
│       │   ├── PhasorDiagram.jsx               # Diagramme phaseur
│       │   ├── HealthRadar.jsx
│       │   └── InteractiveAIPanel.jsx
│       ├── services/                            # api.js, websocket.js
│       ├── hooks/                               # useAuth.js
│       └── utils/                               # formatters.js
│
├── docs/
│   ├── architecture.md
│   ├── api-endpoints.md
│   ├── deployment-guide.md
│   └── database-schema-diagram.png
│
└── scripts/
    ├── start-all.sh                   # Démarrage de tous les modules
    └── backup-db.sh                   # Sauvegarde automatique MySQL
```

---

## ⚙️ Installation & Configuration

### Prérequis
- Java 17+
- Maven 3.8.6+
- Python 3.11+
- Node.js 18.x+
- MySQL 8.x
- Broker MQTT Mosquitto (local ou cloud)

---

### 🗄️ 1. Base de Données

```bash
# Créer la base de données et importer le schéma
mysql -u root -p -e "CREATE DATABASE edg_monitoringss;"
mysql -u root -p edg_monitoringss < edg-mysql-schema-complete.sql
```

Vérifier que les 20 transformateurs de Kaloum sont bien importés :
```sql
SELECT transformer_id, name, latitude, longitude, status FROM transformers;
```

---

### 🔷 2. Module Backend (Spring Boot)

```bash
# Cloner le dépôt
git clone https://github.com/alhassandiallo/EDG.git
cd EDG
```

Configurer les identifiants de base de données dans `application.properties` :
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/edg_monitoringss
spring.datasource.username=root
spring.datasource.password=votre_mot_de_passe

# Configuration MQTT
mqtt.broker.url=tcp://localhost:1883
mqtt.client.id=edg-backend

# Port du backend
server.port=8088
```

Lancer le backend :
```bash
mvn clean install
mvn spring-boot:run
```

Le backend sera accessible à `http://localhost:8088`

---

### 🤖 3. Module IA (Flask / Python)

```bash
# Créer un environnement virtuel et installer les dépendances
python -m venv venv
source venv/bin/activate        # Linux/macOS
# venv\Scripts\activate         # Windows

pip install flask flask-cors tensorflow scikit-learn \
            mysql-connector-python numpy pandas requests
```

Lancer le service IA :
```bash
python api_server.py
```

Le service IA sera accessible à `http://localhost:5000`

Pré-entraîner tous les modèles LSTM (recommandé avant la première utilisation) :
```bash
python train_all_models.py
```

Vérifier l'état du service :
```bash
curl http://localhost:5000/health
```

---

### ⚛️ 4. Module Frontend (React)

```bash
cd frontend
npm install
npm run dev
```

Le dashboard sera accessible à `http://localhost:5173`

> Pour un build de production :
> ```bash
> npm run build
> npm run preview
> ```

---

### 📡 5. Module Simulateur (Java)

Le simulateur génère des données réalistes pour les 20 transformateurs de Kaloum et les publie via MQTT.

```bash
# S'assurer que le broker Mosquitto est actif
mosquitto -d

# Compiler et lancer le simulateur
javac -cp .:paho-mqtt-*.jar edg_simulator_main_complete.java
java -cp .:paho-mqtt-*.jar SimulatorMain
```

---

## 🌐 Endpoints API Principaux

### Backend REST (port 8088)

| Méthode | Endpoint | Description |
|---|---|---|
| `GET` | `/api/transformers` | Liste des 20 transformateurs |
| `GET` | `/api/transformers/{id}/readings` | Dernières lectures capteurs |
| `GET` | `/api/transformers/{id}/alerts` | Historique des alertes |
| `POST` | `/api/auth/login` | Authentification JWT |
| `GET` | `/api/dashboard/summary` | Résumé global du réseau |

### Service IA REST (port 5000)

| Méthode | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Statut du service et des modèles |
| `GET` | `/predict/7days/{id}` | Prévisions multi-horizons (1/3/7 jours) |
| `POST` | `/predict/anomaly/{id}` | Score d'anomalie temps réel |
| `POST` | `/predict/simulate/{id}` | Simulation avec facteurs personnalisés |
| `POST` | `/train/lstm/{id}` | Entraîner le modèle d'un transformateur |
| `POST` | `/train/all` | Entraîner tous les modèles |
| `POST` | `/models/save` | Sauvegarder tous les modèles sur disque |

---

## 🧪 Tests

### Tests Backend
```bash
mvn test
```

### Tests du Service IA
```bash
# Tester la prédiction pour TRF-001
curl http://localhost:5000/predict/7days/TRF-001

# Tester la santé du service
curl http://localhost:5000/health
```

### Tests Frontend
```bash
cd frontend
npm test
```

---

## 📊 Architecture Globale

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (React)                     │
│         Dashboard  •  Carte Leaflet  •  Graphiques      │
└───────────────────────┬─────────────────────────────────┘
                        │ HTTP REST / WebSocket
┌───────────────────────▼─────────────────────────────────┐
│              BACKEND (Spring Boot :8088)                │
│    Controllers  •  Services  •  Security JWT            │
│              Spring Data JPA  •  MySQL                  │
└──────┬────────────────────────────────┬─────────────────┘
       │ MQTT (subscribe)               │ HTTP REST
       │                    ┌───────────▼──────────────┐
┌──────▼──────────┐         │  SERVICE IA (Flask :5000) │
│ BROKER MOSQUITTO│         │  LSTM  •  Isolation Forest│
└──────┬──────────┘         │  Prédictions  •  Anomalies│
       │ MQTT (publish)     └──────────────────────────┘
┌──────▼──────────────────────────────────────────────────┐
│            SIMULATEUR IoT (Java)                        │
│   20 Transformateurs  •  Physique réaliste  •  MQTT     │
└─────────────────────────────────────────────────────────┘
```

---

## 🗺️ Couverture Géographique

Le système surveille **20 transformateurs** répartis sur la commune de **Kaloum**, le centre administratif et économique de Conakry, Guinée. Chaque transformateur est géolocalisé (latitude/longitude) et affiché sur la carte interactive avec un code couleur selon son statut :

| Couleur | Statut | Signification |
|---|---|---|
| 🟢 Vert | `NORMAL` | Tous les paramètres dans les limites normales |
| 🟡 Jaune | `WARNING` | Paramètre(s) en approche des seuils critiques |
| 🔴 Rouge | `CRITICAL` | Intervention requise immédiatement |
| ⚫ Gris | `OFFLINE` | Transformateur hors ligne / capteurs déconnectés |

---

## 🤝 Contribution

Les contributions sont les bienvenues et grandement appréciées !

1. Forker le projet
2. Créer une branche pour votre fonctionnalité :
   ```bash
   git checkout -b feature/NomDeLaFonctionnalite
   ```
3. Commiter vos changements :
   ```bash
   git commit -m 'feat: ajout de la fonctionnalité X'
   ```
4. Pousser la branche :
   ```bash
   git push origin feature/NomDeLaFonctionnalite
   ```
5. Ouvrir une Pull Request

> Conventions de commits : ce projet suit le standard [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `refactor:`).

---

## 📄 Licence

Distribué sous licence MIT. Voir `LICENSE` pour plus d'informations.

---

## 📚 Ressources Complémentaires

- [Documentation API Backend](http://localhost:8088/swagger-ui.html) — Disponible lorsque le backend est en cours d'exécution
- [Documentation API IA](http://localhost:5000/health) — Statut et endpoints du service IA
- [Wiki du Projet](https://github.com/alhassandiallo/EDG/wiki) — Documentation technique détaillée

---

## 👤 Auteur

**Alhassan Boner Diallo**

Ingénieur Logiciel Full-Stack | Java · Spring Boot · React · IoT · IA

[![LinkedIn](https://img.shields.io/badge/LinkedIn-alhassandiallo-0077B5.svg?style=flat&logo=linkedin)](https://linkedin.com/in/alhassandiallo)
[![GitHub](https://img.shields.io/badge/GitHub-alhassandiallo-181717.svg?style=flat&logo=github)](https://github.com/alhassandiallo)

---

<div align="center">

**Système de Surveillance EDG** — Améliorer la fiabilité du réseau électrique guinéen grâce à l'intelligence artificielle et à l'IoT ⚡🇬🇳

*Présenté à la Direction Générale d'Électricité de Guinée — Janvier 2026*

</div>
