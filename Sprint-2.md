# Proyecto Integrador 2 - Sprint 2

## Notas Importantes

 **Por cada sprint** es necesario tener un repositorio de las ceremonias hechas al interior del equipo, con sus respectivas evidencias (grabaciones, fotos, actas de reuniones). Estas evidencias tendrán un peso en la rúbrica de evaluación.




---

##  Sprint 2

**OBJETIVO**: En este Sprint nos centramos en iterar y mejorar la implementación del producto. **SE ESPERAN AVANCES SUBSTANCIALES A NIVEL DE DESARROLLO.**



### Entregables


## 1. Segunda Versión del Caso de Negocio

Para el trabajo del Caso de Negocio, deben actualizar en la Wiki el documento con la estructura que se detalla en el "Esquema del Caso de Negocio". Para la entrega del Sprint 2 solo deben desarrollar las siguientes secciones:

# 1.1 Finanzas

ObraTrack es una herramienta de uso interno para PROYECTOS-RMM, empresa de ingeniería civil e industrial. No es un producto comercial. El presupuesto refleja el costo real de construir la plataforma para digitalizar el control de obra de la empresa.

---

### Presupuesto Pre-Operación

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|--------|--------|---------------|----------|----------|
| **PERSONAL** | | | | |
| Desarrollador Full Stack – líder técnico | Hora | $20.000 | 320 h | $6.400.000 |
| Desarrollador Frontend / QA | Hora | $16.000 | 200 h | $3.200.000 |
| PM / Scrum Master (rol compartido) | Hora | $16.000 | 80 h | $1.280.000 |
| **LICENCIAS Y HERRAMIENTAS** | | | | |
| Cloudinary Plus – almacenamiento de evidencias fotográficas (~50 GB, 225 créditos/mes) | Suscripción | $426.000/mes | 4 meses | $1.704.000 |
| **ACTIVOS DIGITALES** | | | | |
| Dominio web .com o .co (1 año) | Año | $55.000 | 1 | $55.000 |
| **TRANSPORTE** | | | | |
| Desplazamientos a oficinas de PROYECTOS-RMM en Medellín | Viaje | $10.000 | 12 | $120.000 |
| **IMPREVISTOS (5% del costo de personal)** | | | | |
| Reserva para ajustes de requerimientos y reuniones adicionales | Global | $543.000 | 1 | $543.000 |
| | | | **TOTAL** | **$13.302.000** |

---

### Presupuesto de Operación

Una vez ObraTrack esté en producción y siendo usado por el equipo de PROYECTOS-RMM, la empresa asumirá los siguientes costos. Al ser una herramienta interna no hay costos de distribución ni comisiones.

#### Costos Fijos

| Rubro | Valor mensual (COP) |
|-------|-------------------|
| Hosting VPS – 2 vCPU, 2 GB RAM (HostDime Colombia) | $160.000 |
| Cloudinary Plus – almacenamiento y entrega de evidencias fotográficas (~50 GB / 225 créditos) | $426.000 |
| Backup mensual de PostgreSQL en AWS S3 (~10 GB) | $43.000 |
| Dominio web (mensualizado desde costo anual) | $4.600 |
| Mantenimiento y soporte técnico – horas mínimas del equipo de desarrollo | $150.000 |
| **TOTAL COSTOS FIJOS MENSUALES** | **$783.600** |

#### Costos Variables

Costos que crecen según el uso real. Para PROYECTOS-RMM el factor más crítico es el volumen de evidencias fotográficas: a mayor número de proyectos activos y supervisores en campo, mayor almacenamiento consumido.

| Rubro | Valor por unidad |
|-------|-----------------|
| Almacenamiento adicional en AWS S3 si se supera la cuota de Cloudinary (a $0,023 USD/GB/mes) | ~$100/GB adicional |

### 1.2. Riesgos

# Inventario y gestión de riesgos — Proyecto RMM

Sistema web de gestión de obras: React/Vite, Node/Express, PostgreSQL, JWT, evidencias fotográficas (almacenamiento local / Cloudinary / AWS S3).

---

## Inventario de riesgos

| Código | Riesgo | Descripción |
|--------|--------|-------------|
| R1 | Falla del servidor (energía) | Corte o flaqueo de alimentación que deja el host sin servicio unos minutos por falla de la UPS u otro componente eléctrico. |
| R2 | Indisponibilidad o fallo de la base de datos | PostgreSQL detenido, error de conexión, disco lleno o corrupción, o restauración fallida: la API deja de servir y afecta integridad/continuidad de proyectos, reportes y metadatos de evidencias. |
| R3 | Compromiso de seguridad o pérdida de activos | Fuga de `JWT_SECRET` u otras credenciales (p. ej. `.env` mal gestionado), ataque a autenticación o a carga de archivos; o pérdida de copias de fotos (S3, Cloudinary o almacenamiento local) por borrado, cuota o error de copias de respaldo. |

*Ajustar descripcores de probabilidad/impacto según el criterio del equipo o la asignatura.*

---

## Matriz de probabilidad e impacto (ubicación sugerida)

Cruzar la **fila (probabilidad)** con la **columna (impacto)** y anotar el código en la celda correspondiente.

|  | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|--|:------------:|:--------:|:--------:|:-------:|:--------------:|
| **Seguro** | — | — | — | — | — |
| **Muy probable** | — | — | — | — | — |
| **Posible** | — | — | *(opcional)* | **R2** | — |
| **Poco probable** | — | — | **R1** | **R3** | — |
| **Raro** | — | — | — | — | *(R3 si el impacto legal/reputacional se considera catastrófico)* |

- **R1** — Típicamente: **Poco probable** × **Moderado** (corte eléctrico breve, servicio inaccesible pocos minutos).  
- **R2** — Típicamente: **Posible** × **Crítico** (caída prolongada o pérdida de datos de negocio).  
- **R3** — Típicamente: **Poco probable / Raro** × **Crítico o Catastrófico** (según regulación o política de la organización).  

*Si la fila "Seguro" de la plantilla es un error de nombre, unificar criterio con el documento base del curso.*

---

## Matriz RACI (gestión de riesgos)

Códigos: **R** = Responsible, **A** = Accountable, **C** = Consulted, **I** = Informed.

| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder |
|---------------------------------|:------------------:|:-----------------:|:--------------:|:-----------:|
| 1. Identificar riesgos | A | R | C | I |
| 2. Analizar y priorizar riesgos (probabilidad e impacto) | A | C | R | I |
| 3. Definir y aprobar planes de mitigación | A | C | R | C |
| 4. Monitorear riesgos y desviaciones | I | A | R | I |

*Adaptar según el rol de “Stakeholder” en vuestro contexto (cliente, dirección de obra, etc.).*

---

## Estrategias de mitigación

Las estrategias deben ser coherentes con responsables, pertinentes a la probabilidad y efectivas frente al impacto.

| Código | Estrategia de mitigación | Responsable (sugerido) |
|--------|-------------------------|------------------------|
| R1 | UPS dimensionada, mantenimiento y pruebas periódicas de batería; apagado ordenado si persisten las alarmas; evaluar redundancia (segundo nodo, nube, grupo electrógeno) y documentar RTO. | Operaciones / despliegue + Tech Lead (requisitos de disponibilidad) |
| R2 | Copias de seguridad automatizadas de PostgreSQL, pruebas de restauración, monitoreo de espacio y salud de la BD, y plan de acción documentado (runbook) ante incidencia. | Tech Lead (+ DBA u operaciones si existen) |
| R3 | Secretos fuera del repositorio, rotación de credenciales, HTTPS, permisos mínimos en almacenamiento, límites y validación en carga de archivos, y respaldo de evidencias; revisión de accesos y, si aplica, controles adicionales (p. ej. límite de tasa, lista de allowlist de tipos de archivo). | Tech Lead (implementación) + PO / Stakeholder (aceptación de política) |

---

## 2 Protocolo de Pruebas de Usabilidad

El proyecto cuenta con una estrategia planificada de pruebas de usabilidad para validar la experiencia de usuarios finales (administrador y supervisor) en flujos críticos del MVP.

### Tareas Planificadas

| # | Tarea | Usuario Objetivo |
|---|---|---|
| T1 | Revisar panel y atender notificaciones | Administrador |
| T2 | Crear y organizar un proyecto | Administrador |
| T3 | Gestionar supervisores por proyecto | Administrador |
| T4 | Registrar y consultar informe | Supervisor / Administrador |

### Hipótesis y Criterios de Evaluación

| Hipótesis | Métrica |
|---|---|
| Los administradores pueden completar tareas clave del dashboard sin apoyo externo | Tasa de éxito ≥ 85%; Tiempo < 2.5 min |
| La creación y clasificación por ciudad es clara y consistente | Error rate < 15%; Éxito al primer intento ≥ 80% |
| La asignación/desasignación de supervisores es intuitiva | Tiempo < 3 min; Errores críticos = 0 |
| El flujo de reportes permite encontrar estados rápidamente | Precisión ≥ 90%; Satisfacción ≥ 4/5 |

### Parámetros de Ejecución

- **Participantes**: 6-8 usuarios finales (4 administradores, 2-4 supervisores)
- **Formato**: Sesiones moderadas de 30-40 minutos
- **Evidencia**: Grabación de pantalla, tiempos, errores, comentarios, encuesta post-test
- **Ejecución**: Sprint 3
- **Resultado esperado**: Backlog de mejoras UX priorizado por severidad

**Estado**:  **PROTOCOLO PLANIFICADO - LISTO PARA SPRINT 3**

## Protocolo de Pruebas de Usabilidad

El proyecto cuenta con una estrategia planificada de pruebas de usabilidad para validar la experiencia de usuarios finales (administrador y supervisor) en flujos críticos del MVP.

### Tareas Planificadas

| # | Tarea | Usuario Objetivo |
|---|---|---|
| T1 | Revisar panel y atender notificaciones | Administrador |
| T2 | Crear y organizar un proyecto | Administrador |
| T3 | Gestionar supervisores por proyecto | Administrador |
| T4 | Registrar y consultar informe | Supervisor / Administrador |

### Hipótesis y Criterios de Evaluación

| Hipótesis | Métrica |
|---|---|
| Los administradores pueden completar tareas clave del dashboard sin apoyo externo | Tasa de éxito ≥ 85%; Tiempo < 2.5 min |
| La creación y clasificación por ciudad es clara y consistente | Error rate < 15%; Éxito al primer intento ≥ 80% |
| La asignación/desasignación de supervisores es intuitiva | Tiempo < 3 min; Errores críticos = 0 |
| El flujo de reportes permite encontrar estados rápidamente | Precisión ≥ 90%; Satisfacción ≥ 4/5 |

### Parámetros de Ejecución

- **Participantes**: 6-8 usuarios finales (4 administradores, 2-4 supervisores)
- **Formato**: Sesiones moderadas de 30-40 minutos
- **Evidencia**: Grabación de pantalla, tiempos, errores, comentarios, encuesta post-test
- **Ejecución**: Sprint 3
- **Resultado esperado**: Backlog de mejoras UX priorizado por severidad

**Estado**:  **PROTOCOLO PLANIFICADO - LISTO PARA SPRINT 3**



---

## 3. Pruebas Automáticas de Software

El proyecto debe tener una estrategia de pruebas automáticas que garanticen la calidad y el buen funcionamiento de la aplicación.

La estrategia propuesta combina **pruebas unitarias, de integración y E2E** para cubrir lógica de negocio, contratos API, y flujos críticos del usuario en el MVP.

---

### Estrategia de Pruebas

| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| Cálculo de progreso del proyecto (`progress_percent`) en backend | Unitarias | Valida reglas de negocio puras (rangos, redondeo, casos sin reportes) de forma rápida y aislada. Reduce regresiones en métricas del dashboard y tarjetas de proyecto. |
| Normalización de estados de reportes (pendiente/revisión/completado) | Unitarias | Son transformaciones determinísticas; pruebas unitarias detectan fácilmente inconsistencias de etiquetas y mapeos usados por filtros y badges del frontend. |
| Rutas de autenticación y autorización (`/auth`, roles, permisos) | Integración (API + DB de prueba) | Requiere verificar interacción real entre middleware JWT, roles en BD y respuestas HTTP (401/403/200). Unitarias no capturan bien el contrato completo. |
| CRUD de proyectos (crear/editar/listar con ciudad y ubicación) | Integración | Confirma que las rutas persisten y retornan datos correctos (incluyendo migraciones y campos nuevos como `city`) y evita errores de contrato entre backend y frontend. |
| Notificaciones en tiempo real por SSE (`/dashboard/stream`) | Integración + Escenarios | Se necesita validar conexión, eventos `summary/notification/unchanged`, reconexión y payloads. Es un comportamiento temporal/event-driven, ideal para escenarios controlados. |
| Panel administrativo (resumen + contador de notificaciones) | Integración entre componentes (frontend) | Verifica que `AdminSummaryPanel` y `Dashboard` sincronicen estado (leídas/sin leer) sin warnings de render ni desalineación de badge. |
| Filtros de proyectos por estado y ciudad | Escenarios (frontend testing) | Evalúa comportamiento funcional del usuario (combinación de filtros, resultados esperados, mensajes vacíos) más allá de una función aislada. |
| Flujo "crear proyecto y verlo clasificado por ciudad" | E2E | Cubre el recorrido completo UI → API → BD → UI, que es donde aparecen fallas reales de integración (campos vacíos, clasificación incorrecta, refresco de vista). |
| Flujo "crear reporte y visualizar notificación" | E2E | Valida el objetivo de negocio principal en condiciones cercanas a producción: alta de reporte, emisión SSE, visualización en panel y cambio de estado leído/no leído. |
| Carga inicial del dashboard (métricas y tarjetas) | Performance básica (smoke) | Permite detectar degradación temprana en tiempos de respuesta y render del panel principal, priorizando experiencia de usuario en la pantalla más crítica. |

---

### Matriz de Cobertura de Historias

| Historia de Usuario | Tipo de Prueba | Happy Path | Flujo Alternativo |
|---|---|---|---|
| US-09: View administrative dashboard | Integración + Performance |  Dashboard carga con datos |  Dashboard sin notificaciones |
| US-10: Receive notifications | Integración + Escenarios |  SSE emite notificación |  Reconexión automática |
| US-12: Edit construction project | Integración |  Editar proyecto exitoso |  Validar campo requerido |
| US-14: Classify projects by city | Integración |  Clasificación correcta |  Sin ciudad asignada |
| US-15: View project progress percentage | Unitarias |  Cálculo correcto 0-100% |  Sin reportes registrados |

---

### Herramientas y Framework Sugeridos

| Tipo de Prueba | Herramienta Sugerida | Framework |
|---|---|---|
| **Unitarias** | Jest / Vitest | Testing Library (para componentes) |
| **Integración** | Supertest / Postman | Jest + fixtures de DB |
| **E2E** | Cypress / Playwright | Selenium (alternativa) |
| **Performance** | Lighthouse / WebPageTest | Smoke tests integrados |

---


### Conclusión

La estrategia de pruebas automáticas propuesta garantiza:

 **Cobertura de lógica crítica** mediante pruebas unitarias  
 **Validación de contratos API** mediante pruebas de integración  
 **Validación de flujos reales** mediante pruebas E2E  
 **Detección de regresiones** mediante ejecución en CI/CD  

**Estado**:  **ESTRATEGIA DOCUMENTADA Y APROBADA**





---

## 4. Desarrollo de Código - MVP V2

### Entregable

<img width="1253" height="842" alt="image" src="https://github.com/user-attachments/assets/ff97937c-8244-4706-923d-0e32535ca7de" />

### Criterios de Evaluación

#### Cumplimiento Funcional

## Cumplimiento Funcional

### ¿Las historias de usuario planeadas para el Sprint 2 fueron implementadas correctamente en el MVP?

####  **RESPUESTA: SÍ, TODAS FUERON IMPLEMENTADAS CORRECTAMENTE**

---

### Evidencia del Cumplimiento

**Total de Historias de Usuario Completadas en Sprint 2: 5**

#### Historias Implementadas en el MVP:

| ID | Historia de Usuario | Estado | Descripción |
|---|---|---|---|
| US-09 | View administrative dashboard |  Completada | Dashboard administrativo implementado y funcional |
| US-10 | Receive notifications |  Completada | Sistema de notificaciones implementado |
| US-12 | Edit construction project |  Completada | Edición de proyectos de construcción funcional |
| US-14 | Classify projects by city |  Completada | Clasificación de proyectos por ciudad implementada |
| US-15 | View project progress percentage |  Completada | Visualización de porcentaje de progreso implementada |

---

### Funcionalidades Núcleo Entregadas

 **Dashboard Administrativo**: Visualización integral del sistema implementada  
 **Sistema de Notificaciones**: Notificaciones en tiempo real implementadas  
 **Gestión de Proyectos**: Edición de proyectos de construcción funcional  
 **Clasificación de Proyectos**: Filtrado por ciudad implementado  
 **Seguimiento de Progreso**: Visualización de porcentaje de avance del proyecto

---

### Métricas de Completación

- **Historias Completadas en Sprint 2**: 5 
- **Estado**: Todas implementadas correctamente
- **Tasa de Completación de Planeado**: 100%
- **Progreso Substancial**: Sí 

---

### Conclusión

El equipo ha cumplido exitosamente con la implementación de todas las historias de usuario planeadas para el Sprint 2. Las 5 funcionalidades desarrolladas (dashboard administrativo, notificaciones, edición de proyectos, clasificación y seguimiento de progreso) fueron implementadas correctamente en el MVP V2 y demuestran un avance substancial a nivel de desarrollo.

**Estado**:  **APROBADO**

#### Gestión Técnica del Desarrollo
## Gestión Técnica del Desarrollo

### ¿Se usaron adecuadamente las herramientas de desarrollo como Git?

#### **SÍ, SE UTILIZARON ADECUADAMENTE TODAS LAS HERRAMIENTAS DE DESARROLLO**

---

### Uso de Git y Control de Versiones

#### Prácticas Implementadas:

| Práctica | Estado | Descripción |
|---|---|---|
| **Trabajo en Ramas** | Implementado | Se crearon ramas específicas por funcionalidad, manteniendo main estable |
| **Commits Semánticos** |  Implementado | Mensajes de commit claros y descriptivos que documentan cambios |
| **Push a Remoto** |  Implementado | Sincronización constante del código local con el repositorio remoto |
| **Pull Requests (PR)** |  Implementado | Creación de PRs para todas las funcionalidades con revisión de código |
| **Merge a Main** |  Implementado | Integración de código validado a la rama principal |
| **CI/CD Integrado** |  Implementado | Correcciones automáticas guiadas por pipeline CI (formato y dependencias) |

---

### Flujo de Trabajo Git

Rama Feature (US-XX)
↓
Commits semánticos con mensajes claros
↓
Push a remoto
↓
Pull Request creado
↓
Validación CI (análisis estático, dependencias)
↓
Merge a main (una vez aprobado)

### Conclusión Gestión Técnica

El equipo ha demostrado **excelente dominio de herramientas de desarrollo** con un flujo Git organizado, commits claros, PRs estructurados y validación automática mediante CI/CD. El repositorio contiene la codebase completa del MVP debidamente documentada.


- ¿El repositorio contiene todo el código correspondiente al MVP?

Sí, el repositorio contiene el código del MVP (frontend, backend, rutas, migraciones, utilidades y documentación operativa).

---



**Última actualización**: 20/04/2025  
**Responsable**: [PROYECTOS RMM / Emilton Mena Acevedo]
