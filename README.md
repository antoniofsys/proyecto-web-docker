#Infraestructura Docker - Proyecto ASIR#

##Descripción
Proyecto de despliegue de infraestructura web mediante Docker Compose, integrando servicios como Nginx, MySQL, Wordpress, phpMyAdmin, Portainer y cAdvisor,
junto con automatización de tareas y medidas de seguridad.

##Tecnologías utilizadas
-Docker/Docker Compose
-Nginx (reverse proxy)
-MySQL
-phpMyAdmin
-Wordpress
-Portainer
-cAdvisor
-Cron (automatización de backups)
-Certificados SSL

##Arquitectura
El sistema está compuesto por varios contenedores conectado por una red interna:

-Nginx como proxy inverso
-Wordpress como servicio web
-MySQL como base de datos
-phpMyAdmin para administración de la base de datos
-Portainer para gestión de contenedores
-cAdvisor para monitorización del sistema

##Seguridad y automatización
-Configuración de certificados SSL para conexciones seguras
-Uso de variables de entorno (.env) para credenciales
-Automatización de copias de seguridad mediante cron
-Gestión de servicios en red interna para reducir exposición

##Estado actual del proyecto
Durante el desarrollo del proyecto se han implementado correctamente los servicios principales de la infraestructura. Sin embargo, la integración de algunos
servicios con el proxy inverso (Wordpress y cAdvisor) presenta problemas de configuración que están en proceso de análisis y mejora.

Estas incidencias forman parte del proceso habitual de aprendizaje en administración de sistemas y resolución de problemas en entornos reales.

##Funcionalidades implementadas correctamente
-Despliegue completo de Docker Compose
-Configuración de Nginx base
-Base de datos MySQL operativa
-Automatización de backups con cron
-Configuración de certificados SSL

##Instalación

git clone
https://github.com/antoniofsys/proyecto-web-docker.git
cd proyecto-web-docker
docker-compose up -d

##Seguridad
-Uso de variables de entorno (.env)
-No exposición innecesaria de puertos
-Configuración de firewall (UFW)

##Problemas y soluciones

-Conflictos de puertos -> solucionado cambiando mapeo
-Error en nginx -> revisión de configuración
-Contenedores huérfanos-> docker-compose down --remove-orphans

##Capturas

###Nginx
![Nginx](img/Nginx.png)

###phpMyAdmin
![phpMyAdmin](img/phpmyadmin.png)

###Portainer
![Portainer](img/portainer.png)

###cAdvisor
![cAdvisor](img/cAdvisor.png)

###Wordpress
![Wordpress](img/wordpress.png)

##Autor
Antonio Fernández Sánchez
