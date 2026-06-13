# STM Smart Road Transport System

Une solution numérique complète pour moderniser les opérations de transport routier en Mauritanie et en Afrique de l'Ouest.

**English:** A comprehensive digital solution to modernize road transport operations in Mauritania and West Africa.

---

## 📋 Vue d'ensemble | Overview

Le système STM Smart Road Transport comble le fossé entre les passagers et les entreprises de transport, remplaçant les processus de réservation manuels par une plateforme mobile automatisée et conviviale.

*The STM Smart Road Transport System bridges the gap between passengers and transport companies, replacing manual booking processes with an automated, user-friendly mobile platform.*

---

## 🎯 Fonctionnalités clés | Key Features

### 🚌 Application Passager | Passenger App
- 🔍 Recherche de trajets par routes | Search trips by routes
- 🪑 Sélection interactive des sièges | Interactive seat selection
- 📱 Soumission de réservations | Booking submission
- 💳 Upload de reçus de paiement | Payment receipt upload
- 📲 Confirmation via SMS/WhatsApp | SMS/WhatsApp confirmation

### 👨‍💼 Tableau de bord Admin | Admin Dashboard
- ➕ Ajouter/Modifier/Supprimer villes | Add/Edit/Delete cities
- 🚐 Gérer trajets et horaires | Manage trips and schedules
- 💰 Modifier tarifs et services | Update prices and services
- 🖼️ Charger images et arrière-plans | Upload images and backgrounds
- ✅ Vérifier paiements | Verify payments
- 📊 Voir statistiques | View statistics

### 🔐 Flux de Paiement Sécurisé | Secure Payment Workflow
- Multiple plateformes de paiement | Multiple payment platforms
- Vérification du code de référence | Reference code verification
- Confirmation admin requise | Admin confirmation required
- Ticket numérique automatique | Automatic digital ticket

---

## 💻 Stack Technologique | Tech Stack

| Couche | Technologie | Objectif |
|--------|-------------|---------|
| **Frontend** | HTML5, CSS3, JavaScript | Interface responsive, mobile-first |
| **Backend** | Python (Flask) | Serveur léger et scalable |
| **Database** | SQLite | Gestion des données |
| **API** | REST JSON | Communication frontend-backend |
| **i18n** | JavaScript | Support Arabe/Français |

---

## 📁 Structure du Projet | Project Structure

```
stm-booking-system/
├── frontend/
│   ├── index.html              # Interface principale
│   ├── style.css               # Styling (Orange/Bleu)
│   ├── script.js               # Logique frontend
│   ├── i18n.js                 # Support multilingue
│   ├── admin.html              # Tableau de bord admin
│   └── assets/
│       ├── images/             # Logo, bus, etc.
│       └── icons/              # Icônes
│
├── backend/
│   ├── app.py                  # Application Flask
│   ├── models.py               # Modèles de données
│   ├── routes.py               # API endpoints
│   ├── database.py             # Schéma SQLite
│   ├── auth.py                 # Authentification
│   ├── config.py               # Configuration
│   └── requirements.txt        # Dépendances
│
├── docs/
│   ├── API.md                  # Documentation API
│   └── INSTALLATION.md         # Guide d'installation
│
└── README.md                   # Ce fichier
```

---

## 🚀 Démarrage Rapide | Quick Start

### Prérequis | Prerequisites
- Python 3.8+
- Navigateur moderne | Modern browser
- Éditeur de code | Code editor

### Installation

**1. Cloner le repo**
```bash
git clone https://github.com/amoumister-debug/stm-booking-system.git
cd stm-booking-system
```

**2. Installer les dépendances backend**
```bash
cd backend
pip install -r requirements.txt
```

**3. Initialiser la base de données**
```bash
python database.py
```

**4. Démarrer le serveur**
```bash
python app.py
```

Le serveur démarre sur `http://localhost:5000`

**5. Ouvrir l'application**
- Interface passager : `http://localhost:5000`
- Admin panel : `http://localhost:5000/admin`

---

## 🔐 Identifiants Admin | Admin Credentials

```
Username: admin
Password: STM 2026
```

---

## 🌍 Villes Initiales | Default Cities

- Nouakchott (نواكشوط)
- Nema (نيما)
- Kaedi (قايدي)
- Aioun (عيون)
- Kiffa (كيفة)
- Rosso (روصو)
- Atar (آتار)
- Tidjikja (تيجيجة)
- Boutilimit (بوتلميت)
- Chinguetti (شنقيط)

*Modifiables via l'admin panel | Editable via admin panel*

---

## 📱 Flux Utilisateur | User Flow

### Passager | Passenger
```
1. Connexion / Login
2. Recherche de trajets / Search trips
3. Sélection sièges / Select seats
4. Réservation / Booking
5. Paiement / Payment
6. Confirmation / Confirmation
```

### Admin
```
1. Connexion / Login
2. Gestion villes / Manage cities
3. Gestion trajets / Manage trips
4. Vérification paiements / Verify payments
5. Statistiques / Statistics
```

---

## 🎨 Identité Visuelle | Visual Identity

- **Couleurs** | Colors: Orange (#FF6600), Blue (#0099FF), White
- **Design** | Design: Mobile-First, Modern, Responsive
- **Langue** | Languages: Arabe (RTL) + Français (LTR)

---

## 📚 Documentation

- [Installation Guide](docs/INSTALLATION.md)
- [API Documentation](docs/API.md)
- [Database Schema](docs/DATABASE.md)

---

## 🛠️ Développement | Development

### Frontend
```bash
cd frontend
# Éditer index.html, style.css, script.js
# Ouvrir dans le navigateur
```

### Backend
```bash
cd backend
python app.py
# L'API est disponible sur http://localhost:5000/api
```

---

## 📋 Endpoints API

### Authentication
- `POST /api/auth/login` - Connexion
- `POST /api/auth/register` - Inscription
- `POST /api/auth/logout` - Déconnexion

### Trips
- `GET /api/trips` - Lister trajets
- `GET /api/trips/<id>` - Détail trajet
- `POST /api/trips` - Créer trajet (admin)
- `PUT /api/trips/<id>` - Modifier trajet (admin)
- `DELETE /api/trips/<id>` - Supprimer trajet (admin)

### Cities
- `GET /api/cities` - Lister villes
- `POST /api/cities` - Ajouter ville (admin)
- `DELETE /api/cities/<id>` - Supprimer ville (admin)

### Bookings
- `POST /api/bookings` - Créer réservation
- `GET /api/bookings/<id>` - Détail réservation
- `GET /api/my-bookings` - Mes réservations

### Payments
- `POST /api/payments/verify` - Vérifier paiement
- `POST /api/payments/confirm` - Confirmer paiement (admin)

---

## 🔒 Sécurité | Security

- ✅ Authentification JWT
- ✅ Hash des mots de passe
- ✅ Vérification des paiements
- ✅ Rôles et permissions
- ✅ CORS configuration

---

## 📄 Licence | License

À spécifier | To be specified

---

## 👥 Contact

**STM Smart Road Transport System**
- 📧 Email: contact@stmvoyageurs.com
- 🌐 Site: www.stmvoyageurs.com

---

**Dernière mise à jour | Last Updated:** 13 Juin 2026
**Version:** 1.0.0
