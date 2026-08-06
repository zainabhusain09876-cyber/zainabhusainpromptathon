# 🌍 DisasterAI – AI-Powered Disaster Relief Coordination

> Helping emergency responders make faster, smarter, and more efficient decisions during disasters using AI.

---

## 📖 Overview

DisasterAI is an AI-powered disaster management platform designed to assist rescue teams during natural disasters such as floods, earthquakes, cyclones, and wildfires.

The platform collects disaster information, analyzes available resources, and uses an AI-powered Rescue Coordinator Agent to generate an optimized response plan.

Instead of manually planning rescue operations, emergency teams receive intelligent recommendations within seconds.

---

## 🚨 Problem Statement

During disasters, emergency responders often face:

- Delayed decision making
- Limited rescue resources
- Lack of centralized coordination
- Overloaded hospitals
- Shelter overcrowding
- Poor communication

Our solution leverages AI to improve disaster response by prioritizing affected areas and optimizing resource allocation.

---

## ✨ Features

### 📝 Disaster Reporting
- Report disaster incidents
- Enter disaster type
- Specify location
- Number of affected people
- Severity level
- Optional image upload

---

### 🤖 AI Rescue Coordinator Agent

The AI agent analyzes:

- Disaster type
- Severity
- Population affected
- Rescue teams available
- Hospitals
- Shelters
- Available resources

It generates:

- Priority level
- Rescue team allocation
- Shelter recommendations
- Hospital assignments
- Food & water distribution plan
- Emergency alerts

---

### 📊 Dashboard

Real-time overview including:

- Total affected population
- Active rescue teams
- Available shelters
- Hospital capacity
- Resource inventory
- Critical zones

---

### 🗺️ Interactive Map

Displays:

- Disaster locations
- Shelters
- Hospitals
- Rescue teams

---

### 📦 Resource Management

Track:

- Food
- Water
- Medicine
- Ambulances
- Rescue boats
- Helicopters

---

### 📢 Emergency Alerts

Generate AI-powered emergency announcements for affected citizens.

Example:

> Flood warning issued for Zone A. Residents should evacuate immediately to the nearest shelter.

---

## 🧠 AI Agent Workflow

Input

```
Disaster Type
Location
Affected Population
Available Rescue Teams
Hospitals
Shelters
Resources
```

↓

AI Analysis

↓

Priority Calculation

↓

Resource Allocation

↓

Emergency Response Plan

↓

Actionable Recommendations

---

## 🛠️ Tech Stack

### Frontend
- React
- Tailwind CSS
- Framer Motion
- Recharts
- Leaflet Maps

### Backend
- FastAPI
- Python

### AI
- Gemini API / Groq API / OpenAI API

### Database
- SQLite / Firebase

---

## 📂 Project Structure

```
DisasterAI/
│
├── frontend/
│   ├── components/
│   ├── pages/
│   ├── assets/
│   └── App.jsx
│
├── backend/
│   ├── agents/
│   │     └── rescue_agent.py
│   ├── routes/
│   ├── models/
│   └── main.py
│
├── public/
│
├── requirements.txt
├── package.json
└── README.md
```

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/disaster-ai.git
```

### Frontend

```bash
npm install
npm run dev
```

### Backend

```bash
pip install -r requirements.txt

uvicorn main:app --reload
```

---

## 🎯 Future Scope

- Drone integration
- Satellite image analysis
- Real-time weather API
- IoT flood sensors
- Multi-agent coordination
- Offline disaster response mode
- SMS emergency notifications

---

## 🌟 Why DisasterAI?

✔ AI-assisted rescue planning

✔ Intelligent resource allocation

✔ Faster emergency response

✔ Better coordination

✔ Modern dashboard

✔ Interactive maps

✔ Scalable architecture

---

## 👥 Team

Promptathon Team

Built with ❤️ to improve disaster response through AI.
