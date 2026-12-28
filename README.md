# 🧠 Argumentation-Based Decision Support System for Cloud Service Deployment

This is the official repository for my thesis project at the Technical University of Crete.

## 📚 Description

The project implements a decision support system that helps public sector organizations choose the appropriate cloud service deployment option based on various parameters (e.g. urgency, type of request, agency category).

It uses **argumentation-based reasoning** to explain decisions in a transparent and explainable way, using technologies like:

- ✅ Java (Spring Boot)
- ✅ Raison AI (Explainable AI)
- ✅ Thymeleaf (UI)
- ✅ Docker
- ✅ Maven
- ✅ GitHub Actions
- ✅ Gorgias Cloud

## 🚀 Live Demo

You can try the app here:  
👉 [michalakis-thesis-v13-0vli.onrender.com](https://michalakis-thesis-v13-0vli.onrender.com)

## 📂 Structure

- `backend/` - Java Spring Boot API and logic
- `frontend/` - Thymeleaf templates + JS
- `docker/` - Docker & deployment config
- `docs/` - Thesis document and references

## 📜 Thesis Document

📝 Full thesis (PDF):  
[Read on TUC Library](https://dias.library.tuc.gr/view/104026)

## ⚙️ How to Run Locally

```bash
git clone https://github.com/imichalakis/michalakis-thesis-code.git
cd michalakis-thesis-code
docker-compose up --build
