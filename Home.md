# Proyecto RFID IoT

Este proyecto tiene como objetivo controlar el acceso a una puerta utilizando un sistema RFID, un ESP8266 y una arquitectura en la nube a través de AWS IoT Core. Inicialmente, el proyecto se configura para conectar con un broker MQTT (Mosquitto) en una Raspberry Pi para realizar pruebas locales. Posteriormente, se implementa en la nube de AWS.

## Objetivos:
- **Control de acceso seguro**: Implementar un sistema de control de acceso utilizando tecnología RFID y ESP8266.
- **Arquitectura escalable**: Migrar de un broker MQTT local (Mosquitto) a AWS IoT Core para mejorar la escalabilidad y gestión del sistema.
- **Automatización y eficiencia**: Utilizar el Internet de las Cosas (IoT) para automatizar y mejorar la eficiencia en el control de acceso.

## Componentes Principales
- **Raspberry Pi**: Actúa como un broker MQTT local para pruebas iniciales (Pruebas). 
- **ESP8266**: Microcontrolador utilizado para leer tarjetas RFID y controlar el acceso a la puerta.
- **Módulo RFID (MFRC522)**: Utilizado para leer las tarjetas RFID.
- **AWS IoT Core**: Plataforma en la nube para gestionar los dispositivos IoT y asegurar la comunicación.


## Funcionalidades:

Estas se encuentran definidas en la sección de historias de usuario.

## Mejoras

- [ ] Ampliar el sistema con características adicionales, como la gestión de usuarios y la analítica de acceso.
- [ ] Automatización de creación de objetos para desplegar
- [ ] Control global del estado de todos los dispositivos
- [ ] Sitio Web Administrativo para gestión de usuarios

Documentación

Esta wiki contiene toda la información necesaria para entender, configurar y utilizar el sistema de control de acceso RFID IoT. Puedes navegar por los distintos apartados para encontrar guías detalladas, instrucciones de instalación, ejemplos de código y más.

