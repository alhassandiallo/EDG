# 🔌 EDG Transformer Monitoring System - Conakry

**Real-time IoT Monitoring + Predictive Maintenance for Electrical Transformers**

[![Java](https://img.shields.io/badge/Java-17-%23007ACC?style=for-the-badge&logo=java)](https://www.java.com)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-%236DB33F?style=for-the-badge&logo=spring)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-%234479A1?style=for-the-badge&logo=mysql)](https://www.mysql.com)
[![React](https://img.shields.io/badge/React-18-%2361DAFB?style=for-the-badge&logo=react)](https://react.dev)
[![Python](https://img.shields.io/badge/Python-3.11-%233776AB?style=for-the-badge&logo=python)](https://www.python.org)
[![MQTT](https://img.shields.io/badge/MQTT-3.1.1-%2300A2ED?style=for-the-badge&logo=mqtt)](https://mqtt.org)

**EDG Kaloum – Guinée** | **MVP Hackathon 2024** | **Production Ready**

---

## 📌 Project Description

The **EDG Transformer Monitoring System** is an intelligent IoT platform designed to monitor, alert, and predict failures of electrical transformers in real time across Kaloum, Conakry.

It combines **industrial-grade sensors**, **dual-mode transmission (MQTT + SMS fallback)**, **advanced AI predictive models (LSTM + Isolation Forest)**, and a modern **React dashboard** with interactive maps, digital twins, and 7-day forecasts.

**Goal**: Reduce unplanned outages, optimize maintenance, and improve the reliability of the EDG electricity network in Guinea.

---

## ✨ Key Features

### 👤 For Administrators & Supervisors
- Complete RBAC system (ADMIN, SUPERVISOR, TECHNICIAN, ANALYST)
- Real-time interactive map of all 20 transformers
- Global network health dashboard
- AI model management & training interface
- Automated PDF/Excel reports
- System logs & audit trail

### 👷 For Technicians
- Mobile-friendly alerts with GPS location
- Work order generation & maintenance history
- Digital twin view (thermal + phasor diagram)
- One-click anomaly investigation

### 📊 For Analysts
- 7-day multi-horizon forecasts (temperature, vibration, load, imbalance)
- Anomaly detection with confidence scores
- Historical trend analysis (24h / 30 days)
- Predictive maintenance recommendations

### 🔬 Technical Highlights
- **Real-time sensor data** (temperature, vibration 3-axis, acoustic, 4-phase currents, voltage, oil level/quality, humidity)
- **Dual transmission**: MQTT (primary) + SMS fallback
- **AI-powered predictions**: LSTM multivariate + Isolation Forest anomaly detection
- **Full simulator** included (20 realistic transformers)
- **WebSocket** live updates
- **Graceful shutdown** & production-ready configuration

---

## 🛠️ Technologies Used

### Backend
- **Java 17** + **Spring Boot 3.2**
- Spring Security + JWT authentication
- Spring Data JPA + Hibernate
- MySQL 8
- MQTT (Eclipse Paho)
- WebSocket + STOMP
- Actuator + Prometheus metrics

### AI Module
- **Python 3.11** + **TensorFlow/Keras**
- LSTM multivariate forecasting (1/3/7 days)
- Isolation Forest anomaly detection
- Fast training with transfer learning
- Model versioning & incremental learning

### Frontend
- **React 18** + Vite
- React Leaflet (interactive map)
- Recharts + Tailwind CSS
- Lucide React icons
- Real-time WebSocket integration

### IoT Simulator
- Standalone Java simulator (20 transformers)
- Realistic physics engine (thermal inertia, Arrhenius degradation, cascading failures)
- MQTT + internal SMS gateway

---

## 📂 Project Structure

```bash
EDG/
├── edg-mysql-schema-complete.sql          # Complete production database
├── edg-spring-boot-main.java              # Spring Boot backend (controllers, services, config)
├── MQTTPublisher.java + Simulator         # Full IoT simulator (20 transformers)
├── anomaly_detector.py + api_server.py    # Python AI microservice
├── train_all_models.py                    # Pre-training script
├── Dashboard.jsx + frontend components    # Modern React dashboard
├── pom.xml                                # Maven configuration
└── README.md
