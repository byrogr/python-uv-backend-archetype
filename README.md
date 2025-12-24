# 🐍 Python UV Backend Archetype

Arquetipo backend en Python basado en **uv + Docker**, diseñado como **esqueleto reutilizable** para construir APIs, workers y servicios backend con una arquitectura limpia y escalable.

Inspirado en principios de **Spring Boot / monolito modular**, pero adaptado al ecosistema Python moderno.

---

## 🚀 Características

- ⚡ Gestión de dependencias ultra rápida con **uv**
- 🐳 Docker listo para **desarrollo y producción**
- 🔁 Hot reload en entorno DEV
- 🧱 Arquitectura modular (monolito modular)
- 🧪 Preparado para testing (unit / integration)
- 📦 Reproducible vía `uv.lock`
- 🔌 Fácil integración con PostgreSQL, Redis, etc.

---

## 🧰 Stack tecnológico

- Python 3.11+
- uv (Astral)
- FastAPI (opcional, recomendado)
- Docker / Docker Compose

---

## 📁 Estructura del proyecto

```text
app/
├── core/        # Infraestructura transversal
├── modules/     # Módulos de negocio
├── shared/      # Código compartido
└── main.py      # Bootstrap de la aplicación
