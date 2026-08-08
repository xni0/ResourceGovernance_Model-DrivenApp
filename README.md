# 🔵 Resource Governance & Request Portal (Model-Driven App)

![Power Apps](https://img.shields.io/badge/Power%20Apps-742774?style=for-the-badge&logo=powerapps&logoColor=white)
![Microsoft Dataverse](https://img.shields.io/badge/Microsoft%20Dataverse-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power%20Automate-0078D4?style=for-the-badge&logo=powerautomate&logoColor=white)
![Microsoft Teams](https://img.shields.io/badge/Microsoft%20Teams-6264A7?style=for-the-badge&logo=microsoftteams&logoColor=white)
![Microsoft Outlook](https://img.shields.io/badge/Microsoft%20Outlook-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)
![Status](https://img.shields.io/badge/Estado-Completado-success?style=for-the-badge)

Sistema corporativo interno desarrollado sobre **Microsoft Power Platform** diseñado para la gestión centralizada, aprobación dinámica, control presupuestario y gobernanza de solicitudes de recursos empresariales (hardware, software y licencias).

---

## 📋 Tabla de Contenidos
- [🔵 Resource Governance \& Request Portal (Model-Driven App)](#-resource-governance--request-portal-model-driven-app)
  - [📋 Tabla de Contenidos](#-tabla-de-contenidos)
  - [🎯 Propósito del Proyecto](#-propósito-del-proyecto)
  - [⚙️ Funcionalidades e Implementación Técnica](#️-funcionalidades-e-implementación-técnica)
    - [1. Base de Datos Relacional y Gobernanza (Dataverse)](#1-base-de-datos-relacional-y-gobernanza-dataverse)
    - [2. Flujo de Proceso de Negocio (BPF)](#2-flujo-de-proceso-de-negocio-bpf)
    - [3. Automatización de Aprobaciones (Power Automate)](#3-automatización-de-aprobaciones-power-automate)
    - [4. Interfaz Corporativa (Model-Driven App)](#4-interfaz-corporativa-model-driven-app)
    - [5. Cuadro de Mando Ejecutivo (Dashboard)](#5-cuadro-de-mando-ejecutivo-dashboard)
  - [📂 Estructura del Repositorio (PAC CLI)](#-estructura-del-repositorio-pac-cli)
  - [🤖 Integración Futura / Asistente IA (Copilot Studio)](#-integración-futura--asistente-ia-copilot-studio)
  - [🚀 Guía de Importación e Instalación](#-guía-de-importación-e-instalación)

---

## 🎯 Propósito del Proyecto
Estandarizar y auditar el flujo de adquisición de activos dentro de la organización. La solución reemplaza procesos manuales o basados en hojas de cálculo por un portal estructurado en **Microsoft Dataverse**, asegurando la trazabilidad de costos por departamento y aplicando reglas de aprobación automáticas según el impacto económico.

---

## ⚙️ Funcionalidades e Implementación Técnica

### 1. Base de Datos Relacional y Gobernanza (Dataverse)
- **Modelo Relacional:** Creación de entidades principales interconectadas:
  - `Solicitud de Recurso` (Tabla transaccional principal).
  - `Departamentos` (Tabla maestra para control de centros de coste).
  - `Recursos` (Catálogo maestro de activos: Hardware, Software, Licencias).
- **Reglas de Negocio (Business Rules - Server Side):** Validación en servidor para la obligatoriedad de campos de justificación de ROI y escalado a Dirección si el coste del recurso excede los umbrales financieros predeterminados.
- **Auditoría de Datos:** Habilitada en Dataverse (*Dataverse Auditing*) para registrar cambios de estado, fechas y modificaciones en cada expediente.

### 2. Flujo de Proceso de Negocio (BPF)
Barra de progreso visual orientada a guiado del usuario (*Business Process Flow*) integrada en la parte superior del formulario, estructurada en 4 fases del ciclo de vida del recurso:

$$\text{Fase 1: Solicitud} \longrightarrow \text{Fase 2: Evaluación} \longrightarrow \text{Fase 3: Aprobación} \longrightarrow \text{Fase 4: Entrega / Asignado}$$

![Flujo de Proceso de Negocio BPF](./img/Screenshot_1.png)

### 3. Automatización de Aprobaciones (Power Automate)
Flujo de trabajo en la nube (*Cloud Flow*) desencadenado automáticamente al crear o actualizar una solicitud:
- **Evaluación Condicional:** Detecta si el coste del recurso solicitado es **$\ge 500$ €**.
- **Aprobación Interactiva:** Si cumple la condición, envía una tarjeta adaptable de aprobación (*Adaptive Card*) al responsable a través de **Microsoft Teams**.
- **Notificación por Correo:** Una vez aprobada o rechazada en Teams, el sistema actualiza el registro en Dataverse y envía automáticamente un correo electrónico vía **Outlook** al solicitante informando de la decisión final y una tarjeta de aprobación en Teams.

![Flujo de Proceso de Negocio BPF](./img/Screenshot_2.png)

### 4. Interfaz Corporativa (Model-Driven App)
- **Formularios Estructurados:** Organizados mediante secciones y pestañas temáticas para optimizar la entrada de datos.
- **Vistas Personalizadas:** Filtros preconfigurados para acelerar la gestión (*"Mis Solicitudes Activas"*, *"Pendientes de Aprobación"*, *"Recursos por Departamento"*).
- **Mapa del Sitio (Site Map):** Menú lateral limpio y desacoplado enfocado en la usabilidad gerencial.

![Flujo de Proceso de Negocio BPF](./img/Screenshot_3.png)

### 5. Cuadro de Mando Ejecutivo (Dashboard)
Panel analítico interactivo integrado directamente como página de inicio en la aplicación:
- **Gráfico de Barras:** Visualización de **Coste Total acumulado por Departamento Solicitante**.
- **Matriz de Datos en Vivo:** Grilla integrada en tiempo real con el listado operativo de solicitudes para permitir acciones rápidas sin cambiar de pantalla.

![Flujo de Proceso de Negocio BPF](./img/Screenshot_4.png)

---

## 📂 Estructura del Repositorio (PAC CLI)

Este proyecto ha sido extraído y preparado utilizando la herramienta oficial **Power Platform CLI (`pac solution unpack`)**, permitiendo el seguimiento de versiones y la revisión de código fuente:

```text
├── ResourceGovernance_1_0_0_1.zip  # Paquete comprimido de solución no administrada
└── src/                            # Código fuente descomprimido para control de versiones
    ├── AppModules/                 # Definición y mapa del sitio de la Model-Driven App
    ├── Dashboards/                 # XML de configuración del Cuadro de Mando Ejecutivo
    ├── Entities/                   # Esquemas de tablas, columnas, formularios y vistas de Dataverse
    ├── Workflows/                  # Definiciones de flujos de Power Automate y Reglas de Negocio
    └── Other/                      # Metadatos del entorno y dependencias del paquete
```

---

## 🤖 Integración Futura / Asistente IA (Copilot Studio)

El diseño de arquitectura conceptual contempla un agente conversacional basado en **Copilot Studio** capaz de interactuar con Dataverse mediante lenguaje natural (ej. consultar *"¿En qué estado se encuentra mi solicitud de portátil?"*). Su despliegue en entorno de pruebas queda documentado como extensión funcional debido a restricciones de licenciamiento en el tenant de desarrollo.

![Flujo de Proceso de Negocio BPF](./img/Screenshot_5.png)

---

## 🚀 Guía de Importación e Instalación

Para desplegar este proyecto en tu propio entorno de Power Platform:

1. Clona o descarga este repositorio en tu equipo.
2. Accede a [Power Apps Maker Portal](https://make.powerapps.com/).
3. Asegúrate de seleccionar un entorno con base de datos **Dataverse** habilitada.
4. En el menú lateral izquierdo, selecciona **Soluciones** $\rightarrow$ **Importar solución**.
5. Selecciona el archivo `ResourceGovernance_1_0_0_1.zip` ubicado en la raíz de este repositorio.
6. Haz clic en **Siguiente**, asigna las conexiones correspondientes para los conectores de **Microsoft Teams** y **Office 365 Outlook**, y haz clic en **Importar**.
7. Una vez importada, haz clic en **Publicar todas las personalizaciones**.