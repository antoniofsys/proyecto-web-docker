# 🚀 Infraestructura Web Dockerizada | Proyecto ASIR

## 👨‍💻 Descripción del proyecto

Este proyecto consiste en el despliegue de una **infraestructura web completa basada en contenedores Docker**, simulando un entorno real de producción.

El objetivo es aplicar conceptos de **administración de sistemas, redes, virtualización ligera y automatización**, integrando múltiples servicios web mediante Docker Compose.

---

## 🧱 Arquitectura del sistema

La infraestructura está compuesta por varios contenedores Docker interconectados mediante redes internas y gestionados a través de un **proxy inverso Nginx**.

### 🔹 Servicios desplegados:

- **Nginx** → Proxy inverso y gestión de subdominios  
- **WordPress** → Plataforma web principal  
- **MySQL** → Base de datos relacional  
- **phpMyAdmin** → Gestión de base de datos  
- **Portainer** → Administración de contenedores Docker  
- **cAdvisor** → Monitorización de recursos del sistema  

---

## 🌐 Acceso a servicios

Los servicios se exponen mediante subdominios gestionados por Nginx:

- 🌍 WordPress → http://wordpress.localhost  
- 🗄️ phpMyAdmin → http://phpmyadmin.localhost  
- 🐳 Portainer → http://portainer.localhost  
- 📊 cAdvisor → http://cadvisor.localhost  

---

## ⚙️ Tecnologías utilizadas

- Docker / Docker Compose  
- Nginx (Reverse Proxy)  
- MySQL  
- WordPress  
- phpMyAdmin  
- Portainer  
- cAdvisor  
- Linux (Ubuntu Server)  
- Git / GitHub  
- Cron (automatización de tareas)  

---

## 🔐 Seguridad implementada

- Uso de variables de entorno (.env) para credenciales  
- Red interna Docker aislada entre servicios  
- Exposición controlada de puertos  
- Arquitectura preparada para uso de SSL  
- Separación lógica de servicios en contenedores  

---

## 🔄 Automatización

- Despliegue completo mediante Docker Compose  
- Backups automatizados mediante Cron  
- Gestión centralizada de servicios  

---

## 📊 Monitorización

Se implementa monitorización del sistema mediante:

- cAdvisor → métricas en tiempo real de contenedores (CPU, RAM, red)

---

## 🟢 Estado del proyecto

✔ Infraestructura completamente desplegada  
✔ Servicios funcionando correctamente  
✔ Integración mediante proxy inverso  
✔ Acceso mediante subdominios locales  
✔ Entorno estable y listo para demostración  

---

## 🛠️ Instalación

```bash
git clone https://github.com/antoniofsys/proyecto-web-docker.git
cd proyecto-web-docker
docker-compose up -d

## Autor
Antonio Fernández Sánchez
