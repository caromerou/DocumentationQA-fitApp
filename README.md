# 🚀 Desarrollo de Aplicación Web para la Promoción de Actividad Física — FIT APP

Repositorio oficial del proyecto de grado enfocado en el desarrollo de un prototipo de aplicación web para la divulgación y consulta de un protocolo de promoción de la actividad física dirigido a estudiantes de educación superior (Universidad de Santander).

---

## 📋 Descripción del Proyecto
Este proyecto surge como respuesta a la necesidad de ofrecer un medio tecnológico digital que facilite el acceso de los estudiantes universitarios a las orientaciones de actividad física recopiladas por el programa de Fisioterapia. El alcance se limita al diseño, construcción y evaluación de la solución tecnológica (arquitectura de tres capas, interfaz web responsiva y cumplimiento de pautas de accesibilidad WCAG 2.1), sin modificar el contenido base del protocolo ni evaluar directamente cambios en los hábitos de actividad física.

* **Desarrolladores:** Mauricio Portilla Sierra y Cristian Misse Colmenares.
* **QA:** Carolina Romero
* **Director:** Ing. Jorge Eliécer Galvis Velandia.
* **Institución:** Universidad de Santander (UDES) - Campus Cúcuta | Facultad de Ingenierías | Programa de Ingeniería de Sistemas.

---

## 🔗 Repositorios Relacionados del Proyecto

Este repositorio forma parte del ecosistema del sistema **FIT APP (SPAFEU)** y trabaja en conjunto con los siguientes módulos de código fuente y base de datos:

| Componente del Sistema | Repositorio Oficial |
| :--- | :--- |
| **Base de Datos** | 🗄️ [spafeu-bd](https://github.com/CristianMisse96/spafeu-bd) |
| **Backend (API / Servicios)** | ⚙️ [spafeu-backend](https://github.com/CristianMisse96/spafeu-backend.git) |
| **Frontend (Interfaz Web)** | 🖥️ [spafeu-frontend](https://github.com/CristianMisse96/spafeu-frontend.git) |

---

## 🗂️ Estructura del Repositorio y Contenido de Carpetas

A continuación se detalla el contenido de los archivos y carpetas organizados en este repositorio:

| Carpeta / Directorio | Descripción del Contenido |
| :--- | :--- |
| **`Automation (propuesta)`** ⚠️ | Carpeta que contiene archivos preliminares de automatización. **Nota importante:** Actualmente es solo una propuesta conceptual y **no es funcional** dentro de la fase actual del prototipo. |
| **`EVIDENCIAS`** | Contiene las **evidencias de ejecución** por módulo (`EVID_01` a `EVID_06`) y las **pruebas de regresión / Smoke Test** que respaldan el funcionamiento de los flujos críticos de la aplicación. |
| **`Historias_Usuario`** | Contiene la especificación detallada de las Historias de Usuario bajo el marco Scrum (como la *HU-01: Registrar una cuenta* y la *HU-02: Activar la cuenta después del registro*), incluyendo criterios de aceptación, campos de entrada/salida y control de cambios. |
| **`Manual_Usuario`** | Documentación de la guía de usuario final que explica paso a paso la navegación y consulta de los módulos de actividad física dentro de la aplicación. |
| **`Plan_Pruebas`** | Matriz y plan completo de pruebas de software (*Plan_de_Pruebas_FIT_APP_Completo_v5.xlsx*) para la verificación de requerimientos funcionales, flujos de navegación (como el Home/Landing Page y autenticación), mensajes del Anexo 5 y control de calidad. |
| **`Plantillas_Evidencia&Bugs`** | Formatos y plantillas estandarizadas para el registro de evidencias de ejecución de pruebas y el reporte de defectos/bugs detectados durante la evaluación del prototipo. |
| **`REPORTES`** | Reúne los **reportes de hallazgos (`HAL-01` a `HAL-15`) y métricas de calidad del proyecto**, junto con la matriz de trazabilidad, el acta de cierre, el seguimiento de correcciones (retest) y los demás documentos de soporte ejecutivo. |

---

## 🧪 Documentación de Aseguramiento de Calidad (QA) — Propósito y Función

Para respaldar formalmente el proceso de pruebas, garantizar la trazabilidad del proyecto y facilitar el seguimiento de las correcciones antes de la entrega final, se incorporaron los siguientes documentos complementarios al Plan de Pruebas:

| Documento | ¿Por qué se creó? | Función Principal |
| :--- | :--- | :--- |
| **Plan de Pruebas (`v5`)** | Para consolidar en un único lugar la verificación de todas las Historias de Usuario (EP-01, EP-02, EP-03) y los mensajes oficiales del Anexo 5. | Define **83 casos de prueba** (`CP-01` a `CP-83`) con precondiciones, pasos y resultados esperados exitosos y no exitosos. |
| **Matriz de Trazabilidad** | Para demostrar que ningún requisito quedó sin validar y conectar los hallazgos con su origen funcional. | Vincula bidireccionalmente cada **Épica / Historia de Usuario** con sus **Casos de Prueba** y los **Hallazgos** reportados (`HAL-01` a `HAL-15`). |
| **Reporte de Hallazgos y Métricas** | Para ofrecer una vista gerencial y objetiva del estado de calidad del prototipo. | Clasifica los **15 hallazgos** detectados por **severidad** (Alta, Media, Baja, Informativa), módulo y tipo, con recomendaciones de mejora y gráficos. |
| **Acta de Cierre de Pruebas** | Para formalizar el cierre del ciclo de pruebas y dejar constancia de riesgos conocidos antes de la entrega. | Resume el alcance probado, las métricas finales, las decisiones pendientes con negocio y los bloques de firma de aprobación. |
| **Log de Evidencias de Ejecución** | Para respaldar de forma verificable que cada escenario del plan fue realmente ejecutado. | Permite registrar el estado (`Pass`, `Fail`, `Blocked`, `Not Run`), fecha, responsable, captura de pantalla y respuesta HTTP por caso. |
| **Set de Datos de Prueba** | Para que cualquier integrante del equipo pueda reproducir las pruebas sin improvisar datos. | Documenta las cuentas de prueba, valores límite/inválidos y combinaciones de historial que activan los niveles `NIVEL_1` a `NIVEL_4`. |
| **Checklist de Smoke Test** | Para evitar ejecutar los 83 casos en cada cambio menor o nuevo despliegue. | Reúne los **15 casos críticos** esenciales para validar rápidamente que el sistema siga operando tras una actualización o corrección. |
| **Bug Tracker y Ciclo de Retest** | Para controlar el ciclo de vida de los defectos una vez el equipo de desarrollo inicie las correcciones. | Da seguimiento a cada hallazgo (`HAL-01` a `HAL-15`) con responsable asignado, fecha de corrección, versión/commit, resultado de retest y estado final. |

---

## 🛠️ Marco Tecnológico y Metodología
* **Arquitectura:** Arquitectura de tres capas (Presentación, Lógica/Negocio y Acceso a Datos).
* **Metodología de Desarrollo:** Enfoque ágil basado en Scrum (Product Backlog y Sprints).
* **Evaluación de Calidad:** Adaptación de la escala MARS y criterios del estándar ISO/IEC 25010:2023 (adecuación funcional y mantenibilidad).
