# 🏢 Asistente Virtual Inmobiliario - API

Este proyecto implementa una API REST utilizando **FastAPI** y **Docker**, diseñada para servir como el backend de un asistente virtual inteligente para un sistema de Gestión Inmobiliaria. Utiliza el modelo generativo de Google (Gemini) para guiar a los usuarios finales (Administradores, Propietarios, Inquilinos) en el uso de la plataforma.

## 🚀 Tecnologías utilizadas
* **Python 3.11**
* **FastAPI:** Framework web moderno y rápido para construir APIs.
* **Uvicorn:** Servidor ASGI para producción.
* **Google Generative AI (Gemini 1.5 Flash):** Motor de inteligencia artificial.
* **Docker & Docker Compose:** Contenerización para despliegue ágil e independiente del entorno.

## ⚙️ Características
* Arquitectura basada en un prompt maestro que restringe a la IA para actuar estrictamente como soporte funcional del sistema (sin revelar código ni jerga técnica).
* Soporte para distintos módulos del negocio: Propiedades, Contratos, Pagos, Solicitudes y Usuarios.
* Fácilmente escalable y desplegable en la nube gracias a Docker.
