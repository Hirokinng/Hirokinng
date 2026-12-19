<div align="center">

# Hiroki Yano Romero

### Desarrollador de Software

**Construyo soluciones que conectan lógica de negocio, datos y experiencias de usuario.**

República Dominicana · Aplicaciones web y de escritorio · Automatización · Sistemas de información

[![GitHub](https://img.shields.io/badge/Explorar%20repositorios-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Hirokinng?tab=repositories)
[![Correo](https://img.shields.io/badge/Contacto%20profesional-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hirokiyanoromero@gmail.com)

</div>

---

## Sobre mí

Soy desarrollador de software y estudiante de Ingeniería de Software en el **Instituto Tecnológico de las Américas (ITLA)**. Me interesa construir productos útiles de principio a fin: desde el análisis de necesidades y el diseño de la arquitectura hasta la implementación, las pruebas y la puesta en funcionamiento.

He participado en el desarrollo de soluciones empresariales con **Microsoft Dynamics 365**, además de trabajar en proyectos personales y colaborativos que involucran aplicaciones web, herramientas de escritorio, APIs, persistencia de datos y procesos automatizados.

No me limito a una tecnología concreta: elijo herramientas según el problema, con especial atención a la **mantenibilidad, la claridad del código y la evolución del producto**.

## Proyectos destacados

### LapRadar · Seguimiento y análisis de precios

**Proyecto personal · Repositorio privado**  
**Tecnologías:** Python · JavaScript · PostgreSQL/Supabase · Cloudflare Workers · GitHub Actions

Sistema de seguimiento de productos con consultas automatizadas, histórico de precios y alertas. Incluye reglas para evaluar los datos observados y una interfaz para consultar productos, actividad y evolución de precios.

**Aspectos técnicos:** automatización de tareas, integración entre servicios, persistencia, autenticación y pruebas automatizadas.

### Agentes de IA con verificación determinista

**Proyectos personales · Repositorios privados**  
**Tecnologías:** C# · .NET / ASP.NET Core · SQLite · LLM compatibles con OpenAI (Groq, Ollama) · Claude Code

Dos agentes construidos sin frameworks de agentes, con el mismo principio: **el modelo propone, el código decide**. Cada respuesta del LLM pasa por un validador determinista y se audita paso a paso.

- **Investigador de pedidos:** analiza reclamos de clientes (doble cobro, reembolsos) consultando pagos, devoluciones y eventos del procesador en modo solo lectura. El veredicto lo calcula el código; importa datos reales desde CSV y Stripe (modo de prueba) y se evalúa contra casos etiquetados y una línea base sin LLM.
- **Agente de tickets:** convierte issues de GitHub escritos por usuarios en cambios de código verificados. Un LLM hace el triaje, Claude Code implementa en una rama aislada y una política fija (pruebas, prueba de regresión, tamaño, secretos) decide si el cambio queda listo como PR en borrador. Nunca fusiona.

**Aspectos técnicos:** bucles de *tool calling* hechos a mano, validación y auditoría, evaluación con datos reales, integración con GitHub y medidas de seguridad frente a texto no confiable.

### Zaiko · Gestión inteligente de inventarios y demanda

**Proyecto colaborativo · Equipo liderado por CEJASS**  
**Tecnologías:** React · TypeScript · Node.js · PostgreSQL · Python

Participación transversal en el desarrollo de una plataforma orientada al control de inventarios, movimientos, análisis de demanda e informes. He contribuido a distintas áreas del proyecto, trabajando con la integración de módulos y la lógica de la aplicación.

**En evolución:** el diseño del sistema contempla un asistente basado en un **LLM local** para facilitar consultas y análisis en lenguaje natural. **Esta integración está planificada; no se presenta como implementada.**

### [Gestor de Tracks](https://github.com/Hirokinng/gestor-de-tracks) · Biblioteca de producción musical

**Proyecto personal · Código público**  
**Tecnologías:** Electron · JavaScript · Express · SQLite · .NET MAUI (Android)

Aplicación de escritorio para Windows destinada a organizar sesiones musicales, asociar archivos de audio, registrar el estado de producción y consultar una biblioteca local sin depender de una conexión permanente a internet. Cuenta con una versión móvil para Android que usa el mismo esquema de biblioteca.

**Aspectos técnicos:** interfaz de escritorio y móvil, API local, persistencia de datos, pruebas y distribución mediante instalador y APK compilado con GitHub Actions.

[Ver código y versiones](https://github.com/Hirokinng/gestor-de-tracks) · [Releases](https://github.com/Hirokinng/gestor-de-tracks/releases)

---

## Tecnologías y herramientas

| Área | Tecnologías |
| :--- | :--- |
| **Lenguajes** | C#, TypeScript, JavaScript, Python, C++ |
| **Backend y APIs** | .NET / ASP.NET Core, Node.js, Express, REST |
| **Frontend, escritorio y móvil** | React, HTML, CSS, Electron, .NET MAUI |
| **Bases de datos** | PostgreSQL, MySQL, SQLite, SQL Server |
| **Cloud y automatización** | Cloudflare Workers, Supabase, GitHub Actions |
| **IA aplicada** | Agentes con *tool calling*, LLM (Groq, Ollama), Claude Code, evaluación y validación de respuestas |
| **Desarrollo** | Git, GitHub, Visual Studio, pruebas automatizadas, diseño por capas |
| **Entorno empresarial** | Microsoft Dynamics 365 |

<details>
<summary><strong>Ver tecnologías principales</strong></summary>

<br />

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111111)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</details>

## Cómo me gusta desarrollar

- **Entender el problema antes de programar:** priorizar requisitos, casos de uso y reglas del negocio.
- **Diseñar para evolucionar:** separar responsabilidades y facilitar cambios sin comprometer otros módulos.
- **Validar con pruebas:** cubrir comportamientos importantes y comprobar integraciones cuando es posible.
- **Trabajar en equipo:** participar en distintas capas del sistema, revisar decisiones y documentar lo necesario para colaborar mejor.

## Experiencia y formación

- **Desarrollador de Software · FL Betances** (junio–octubre de 2026). Participación en el desarrollo y personalización de soluciones CRM con Microsoft Dynamics 365.
- **Ingeniería de Software · ITLA** (en curso).
- **Técnico Medio en Multimedia y Gráfica · Politécnico ITLA** (2023).
- **C++ Essentials 1 · Cisco** (2024).

---

<div align="center">

### ¿Hablamos de software?

Me interesan los proyectos en los que pueda aportar criterio técnico, resolver problemas y seguir aprendiendo junto a otros desarrolladores.

**[Escríbeme por correo](mailto:hirokiyanoromero@gmail.com)** · **[Explora mis repositorios](https://github.com/Hirokinng?tab=repositories)**

<sub>Este perfil muestra una selección de mi trabajo. Algunos proyectos son privados o están desarrollados en colaboración.</sub>

</div>
