## 🚀 Sobre Mí

Soy **estudiante de Ciencia de Datos** en la **Pontificia Universidad Javeriana** (7mo semestre), enfocado en construir sistemas escalables, soluciones impulsadas por datos y aplicaciones basadas en inteligencia artificial.

Mi experiencia abarca **desarrollo de APIs REST, machine learning, procesamiento distribuido, bases de datos vectoriales, pipelines RAG, sistemas agénticos, integración de servidores MCP, gobierno de datos y computación en la nube**.

Me interesa especialmente la intersección entre **backend engineering, datos, inteligencia artificial y arquitecturas cloud-native**, con énfasis en construir sistemas que puedan integrarse con servicios reales y operar de forma confiable.

- 🎓 **Ciencia de Datos** — Pontificia Universidad Javeriana (2022 – Presente)
- ☁️ Explorando **Google Cloud Platform, Kubernetes y arquitecturas cloud-native**
- 🤖 Interesado en **LLMs, RAG, MCP, agentes y sistemas multi-agente**
- ⚙️ Experiencia en **sistemas distribuidos, procesamiento paralelo y arquitecturas escalables**
- 🏆 **2do Puesto — DATAJAM 2026**, competencia nacional de análisis de datos
- 🌎 **Idiomas:** Español (Nativo) · Inglés (Profesional)

---

## 🚀 Proyectos Destacados

### 🤖 Smart Lukas — Copiloto Financiero Agéntico
**Hackathon 30X × Belo · Agentic AI · MCP · OAuth 2.1 · GCP · Streamlit**

**Repo:** [https://lnkd.in/ee-YTm-t](https://lnkd.in/ee-YTm-t)

¿Cómo podemos utilizar inteligencia artificial y sistemas agénticos para mejorar la gestión financiera de freelancers?

Durante el **Hackathon 30X**, en el reto de banca agéntica de **Belo**, desarrollamos **Smart Lukas**, un copiloto financiero orientado a freelancers que reciben ingresos en dólares y administran sus gastos en pesos colombianos.

#### 1. Problema y propuesta de valor

Gestionar ingresos en diferentes monedas implica realizar conversiones, proyectar flujo de caja, reservar dinero para impuestos y hacer seguimiento a cuentas por cobrar.

Smart Lukas centraliza estas tareas y utiliza IA para **interpretar necesidades financieras, consultar información y asistir en la toma de decisiones**, manteniendo las operaciones sensibles bajo control del usuario.

#### 2. Solución desarrollada

La plataforma cuenta con dos canales principales:

- **Telegram:** asistente conversacional para consultar saldos, registrar ingresos pendientes, simular escenarios, preparar pagos y recibir notificaciones.
- **Dashboard Web — Streamlit:** visualización de flujo de caja, proyecciones, calendario de cobros, rutas de conversión y escenarios cambiarios.

#### 3. Arquitectura agéntica

Uno de los principales retos fue diseñar un sistema donde la IA pudiera interactuar con servicios financieros **sin otorgarle control directo sobre los fondos**.

Implementamos una separación entre la inteligencia artificial y la lógica crítica del negocio:

- **Agente de IA** para interpretar solicitudes y coordinar herramientas.
- **Motor determinista** para ejecutar cálculos y aplicar reglas financieras.
- **Herramientas propias** para consultar y gestionar información.
- **Validaciones** para garantizar trazabilidad y consistencia.
- **Aprobación humana** antes de ejecutar operaciones sensibles.

Integramos **Belo mediante un servidor MCP (Model Context Protocol)**, implementando autenticación **OAuth 2.1 con PKCE** para la interacción segura con los servicios.

#### 4. Infraestructura y despliegue

La solución fue desplegada en **Google Cloud Platform (GCP)** utilizando:

- **Cloud Run** para ejecutar los servicios.
- **Cloud SQL** para persistencia.
- **Cloud Scheduler** para tareas programadas.
- **Streamlit** para el dashboard de visualización.

El proyecto cuenta con más de **580 pruebas automatizadas**.

#### 5. Aprendizajes y resultados

El proyecto permitió profundizar en:

- Integración de **MCP** con servicios externos.
- Autenticación **OAuth 2.1 + PKCE**.
- Desarrollo de **agentes con herramientas propias**.
- Arquitecturas híbridas entre **IA y motores deterministas**.
- Integración de APIs y servicios financieros.
- Diseño de sistemas donde la IA **asiste pero no controla directamente operaciones sensibles**.
- Despliegue de aplicaciones sobre **Google Cloud**.

**Smart Lukas representa una aplicación práctica de la banca agéntica: sistemas capaces de interpretar necesidades, utilizar herramientas y asistir en decisiones financieras, manteniendo el control de las operaciones en manos del usuario.**

---

### ⚡ Plataforma de Procesamiento Distribuido y RAG
**Python · Sistemas Distribuidos · Kubernetes · Docker · Bases de Datos Vectoriales · RAG · LLMs**

Proyecto enfocado en el procesamiento distribuido de datos empresariales y la construcción de un sistema de consulta semántica mediante **RAG y LLMs**.

La arquitectura fue diseñada para distribuir la carga de procesamiento entre múltiples nodos y posteriormente exponer la información procesada a través de una capa de búsqueda semántica.

#### Arquitectura distribuida

- Implementación de un clúster distribuido compuesto por **1 nodo master y múltiples workers**.
- Distribución y particionamiento de datasets para paralelizar las etapas de ingesta y transformación.
- Coordinación de tareas y agregación de resultados entre nodos.
- Contenerización de los componentes mediante **Docker**.
- **Orquestación de los servicios mediante Kubernetes**, gestionando despliegue, comunicación y escalabilidad de los componentes.
- Separación entre procesamiento distribuido, generación de embeddings y consulta semántica.

#### Pipeline de IA

- Procesamiento y transformación de datos empresariales.
- Generación de **embeddings**.
- Almacenamiento en una **base de datos vectorial**.
- Implementación de un pipeline **Retrieval-Augmented Generation (RAG)**.
- Integración de un **LLM** para permitir consultas en lenguaje natural sobre los registros procesados.

La arquitectura combina **procesamiento distribuido + orquestación cloud-native + búsqueda semántica + LLMs**, permitiendo transformar grandes volúmenes de datos en información consultable mediante lenguaje natural.

---

### 📊 Análisis Exploratorio de Tendencias de Suicidio en Bogotá
**Python · Pandas · NumPy · Scikit-learn · Matplotlib · Seaborn · Análisis de Datos**

Proyecto de investigación académica enfocado en analizar indicadores relacionados con suicidio en Bogotá.

- Realicé un **EDA de extremo a extremo** integrando datos de múltiples fuentes.
- Analicé ideación suicida, casos consumados, consumo de sustancias psicoactivas y cobertura de servicios institucionales.
- Comparé periodos **pre-pandemia, choque 2020 y post-pandemia**.
- Identifiqué patrones de género y generacionales en diferentes indicadores.
- Analicé brechas territoriales entre cobertura institucional e indicadores de riesgo en localidades de Bogotá.
- Desarrollé un modelo predictivo que proyectó una tasa de suicidio de aproximadamente **5 por cada 100.000 habitantes para 2025**.

> Transformé datasets heterogéneos en insights basados en evidencia para comprender patrones territoriales y demográficos.
