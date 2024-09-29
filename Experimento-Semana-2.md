# Documentación del Proyecto de Seguridad en Microservicios

## Introducción

Este proyecto está diseñado para gestionar los datos personales de usuarios en una arquitectura basada en **microservicios** utilizando **Flask** y **SQLAlchemy**. El objetivo principal es garantizar la **confidencialidad** y **seguridad** de los datos mediante **autenticación JWT**, **control de acceso**, y pruebas de seguridad. Los microservicios interactúan a través de un **API Gateway**, que centraliza todas las solicitudes.

## Índice

1. [Arquitectura General](#arquitectura-general)
2. [Componentes Principales](#componentes-principales)
   - [Base de Datos](#base-de-datos)
   - [Gestor de Autorización](#gestor-de-autorización)
   - [Gestor de Clientes](#gestor-de-clientes)
   - [Orquestador de Seguridad](#orquestador-de-seguridad)
   - [API Gateway](#api-gateway)
3. [Pruebas de Seguridad](#pruebas-de-seguridad)
4. [Video de la presentación del experimento](#video-presentacion)

---

## Arquitectura General

El sistema está dividido en varios microservicios, cada uno encargado de una parte específica de la funcionalidad:
- **Base de datos**: Maneja el almacenamiento de datos de usuarios.
- **Gestor de Autorización**: Gestiona el registro, autenticación y generación de tokens JWT.
- **Gestor de Clientes**: Permite a los usuarios modificar sus datos personales.
- **Orquestador de Seguridad**: Ejecuta diversas pruebas de seguridad para verificar la robustez del sistema.
- **API Gateway**: Centraliza y gestiona las solicitudes entre los microservicios.

---

## Componentes Principales

### Base de Datos

Este componente se encarga de configurar y gestionar la base de datos SQLite, donde se almacenan los datos de los usuarios, como el nombre de usuario, la contraseña cifrada, el nombre y la dirección. Utiliza SQLAlchemy como ORM para manejar las interacciones con la base de datos.

### Gestor de Autorización

Este microservicio maneja la autenticación y autorización de usuarios. Se encarga de:
- **Registro de nuevos usuarios**: Los usuarios pueden registrarse en el sistema.
- **Inicio de sesión**: Los usuarios inician sesión proporcionando credenciales (nombre de usuario y contraseña) y reciben un **token JWT**.
- **Verificación de tokens**: Los tokens generados se validan para autorizar las acciones de los usuarios.

#### Endpoints:
- **POST /api/auth/register**: Registra a un nuevo usuario en el sistema.
- **POST /api/auth/login**: Inicia sesión y genera un token JWT si las credenciales son válidas.
- **POST /api/auth/verify**: Verifica la validez del token JWT recibido.

### Gestor de Clientes

Este microservicio es responsable de permitir a los usuarios autenticados modificar sus datos personales. Se asegura de que solo los usuarios puedan modificar sus propios datos mediante la verificación del token JWT.

#### Endpoints:
- **PUT /api/clients/update**: Permite a los usuarios modificar sus datos personales, como nombre y dirección, siempre que estén autenticados y autorizados para hacerlo.

### Orquestador de Seguridad

El **Orquestador de Seguridad** ejecuta una serie de pruebas para asegurar que el sistema sea resistente a posibles ataques. Las pruebas incluyen la simulación de intentos de modificar datos con tokens manipulados, expirados o interceptados. También se realizan pruebas de resistencia, como modificaciones simultáneas y solicitudes sin conexión segura.

#### Funciones principales:
- **Intento de usar tokens manipulados**: Se simula un ataque en el que se intenta modificar datos con un token interceptado o manipulado.
- **Pruebas con tokens expirados**: Se intenta modificar los datos utilizando un token JWT expirado.
- **Pruebas simultáneas**: Se realizan modificaciones desde varias sesiones simultáneas para verificar la consistencia de los datos.
- **Pruebas de manejo de datos malformados**: Se envían solicitudes con datos malformados para probar la robustez del sistema.

### API Gateway

El **API Gateway** actúa como el punto central de entrada para las solicitudes. Recibe todas las peticiones y las dirige a los microservicios correspondientes, ya sea el **Gestor de Autorización** o el **Gestor de Clientes**. También realiza la verificación del token JWT antes de redirigir las solicitudes.

#### Endpoints:
- **POST /registrar_incidente**: Registra un incidente en caso de que ocurra algún problema.
- **POST /api/auth/login**: Gestiona la autenticación del usuario.
- **PUT /api/clients/update**: Redirige las solicitudes de modificación de datos al **Gestor de Clientes**.

---

## Pruebas de Seguridad

El **Orquestador de Seguridad** realiza una serie de pruebas automatizadas para verificar la robustez del sistema frente a posibles amenazas. Las pruebas incluyen:

- **Intento de usar un token interceptado**: El sistema debe rechazar solicitudes hechas con tokens manipulados.
- **Intento de modificar datos con un token expirado**: El sistema debe bloquear solicitudes hechas con tokens expirados.
- **Modificaciones simultáneas**: Prueba cómo el sistema maneja solicitudes de modificación desde varias sesiones simultáneas.
- **Intento de modificar datos de otro usuario**: El sistema debe asegurar que un usuario no pueda modificar los datos de otro.
- **Pruebas con datos malformados**: Se envían datos malformados para probar la resistencia del sistema frente a solicitudes incorrectas.
- **Pruebas sin conexión segura**: El sistema debe rechazar solicitudes que no se realicen a través de HTTPS.

---

## Video de la presentación del experimento.

[video](https://www.youtube.com/watch?v=5JpyZuYFRxk)