# Sección 1. Descripción del Negocio

## 1.1 Descripción del Negocio

PROYECTOS-RMM es una empresa colombiana de ingeniería especializada en:

- Gestión integral de proyectos industriales  
- Servicios civiles e infraestructura  
- Operación y mantenimiento (O&M)  
- Transferencia de tecnología  
- Project Management (PM, PMO, QA/QC)

La empresa presta servicios a sectores industriales como el cementero, energético e infraestructura, ejecutando desde la formulación conceptual hasta el montaje, comisionamiento y cierre de proyectos.

Opera principalmente en Medellín y Barranquilla, ha desarrollado proyectos de gran escala como:

- Montajes en plantas cementeras (CEMEX, ARGOS, entre otros) 
- Planta de biomasa de 25 MW en Casanare 
- Servicios civiles e infraestructura en Antioquia  

La empresa se caracteriza por ofrecer soluciones técnicas especializadas con altos estándares de calidad, respaldadas por sistemas integrados de gestión ISO 9001, ISO 14001 e ISO 45001.
---

## 1.2 Misión y Visión

### Misión

Brindar soluciones de ingeniería innovadoras y sostenibles, superando las expectativas de los clientes mediante experiencia y tecnología confiable.

### Visión

Ser líderes en ingeniería en Colombia y expandir presencia internacional, destacándose por confiabilidad y visión en proyectos emblemáticos.

### Coherencia con la solución propuesta

La aplicación administrativa desarrollada en el Sprint 0 se alinea directamente con:

- Mejora de confiabilidad mediante centralización de información  
- Control estructurado y estandarizado  
- Toma de decisiones basada en datos  
- Optimización operativa alineada con ISO 9001 (mejora continua)  
- Soporte al crecimiento y escalabilidad  

La solución tecnológica fortalece la visión de liderazgo al digitalizar procesos críticos de control de obra.

---

# Sección 2. Análisis del Mercado

## 2.1 Investigación de Mercado

El mercado objetivo se ubica en el sector de:

- Ingeniería industrial  
- Construcción e infraestructura  
- Operación y mantenimiento industrial  
- Gestión de proyectos técnicos  

En Colombia, el sector construcción e infraestructura representa uno de los principales dinamizadores del PIB industrial, con crecimiento en:

- Proyectos energéticos  
- Obras civiles urbanas  
- Mantenimiento industrial  

La competencia incluye plataformas como Procore, Buildertrend y Trello. Sin embargo, estas soluciones:

- Son costosas  
- Están orientadas a grandes corporaciones  
- No están adaptadas específicamente a empresas medianas del sector ingeniería  

Existe una oportunidad clara para soluciones especializadas y ajustadas al contexto colombiano.

---

## 2.2 Segmentación del Mercado

### Segmentación por tipo de cliente

1. Empresas medianas de ingeniería  
2. Empresas de construcción industrial  
3. Contratistas de mantenimiento industrial  
4. Empresas energéticas con proyectos EPC  

### Segmentación geográfica

- Medellín  
- Barranquilla  
- Región Caribe  
- Antioquia  
- Expansión nacional  

### Segmentación por necesidad

- Control de reportes diarios  
- Trazabilidad documental  
- Evidencias fotográficas  
- Seguimiento de cronogramas  
- Control de supervisores en campo  

---

## 2.3 Clientes Objetivo

### Cliente Primario

Gerente o Administrador de proyectos industriales  

**Necesidades:**

- Visibilidad centralizada  
- Reducción de pérdida de información  
- Reportes consolidados  
- Control de avances  
- Indicadores de desempeño  

**Comportamiento:**

- Alta orientación a resultados  
- Toma de decisiones basada en evidencia  
- Búsqueda de eficiencia operativa  

### Cliente Secundario

Supervisor o Encargado de obra  

**Necesidades:**

- Registro rápido desde campo  
- Carga de evidencias  
- Minimización de pasos  
- Acceso móvil  

**Comportamiento:**

- Trabajo principalmente en campo  
- Uso frecuente de dispositivos móviles  
- Alta presión operativa  

---

# Sección 3. Producto o Servicio

## 3.1 Descripción del Producto

**Producto:** ObraTrack es una aplicación Administrativa de Gestión de Proyectos de Obra – PROYECTOS-RMM.

Es una plataforma web centralizada que permite:

- Gestión de usuarios y roles  
- Creación y administración de proyectos  
- Asignación de supervisores  
- Registro de reportes diarios  
- Carga de evidencias fotográficas  
- Consulta histórica de avances  
- Visualización de porcentaje de progreso  
- Filtros por ciudad y supervisor  
- Notificaciones automáticas  

**Tecnología:**

- Frontend: React  
- Backend: Node.js y Express  
- Base de datos: PostgreSQL  
- Almacenamiento: Cloudinary o AWS S3  
- Autenticación: JWT  

### ¿Cómo resuelve el problema?

**Problema identificado:**

- Dispersión de reportes en múltiples canales  
- Pérdida de trazabilidad  
- Retrasos en la toma de decisiones  
- Riesgo de errores de interpretación  

**Solución:**

- Centralización total de la información  
- Historial organizado por proyecto  
- Evidencia fotográfica estructurada  
- Acceso en tiempo real  
- Notificaciones automáticas  
- Control administrativo centralizado  

**Impacto directo:**

- Reducción de tiempos de revisión  
- Mejor toma de decisiones  
- Disminución de riesgo operativo  
- Mayor control estratégico  

---

## 3.2 Propuesta de Valor

**Propuesta principal:**

Centralizamos y estructuramos la información operativa de obra para transformar datos dispersos en decisiones estratégicas confiables.

### Beneficios clave para PROYECTOS-RMM

1. Eficiencia operativa  
2. Reducción de riesgo por pérdida de información  
3. Control administrativo centralizado  
4. Trazabilidad completa de proyectos  
5. Soporte a certificaciones ISO  
6. Escalabilidad para expansión nacional  
7. Profesionalización del control de obra  
8. Ventaja competitiva frente a empresas que aún utilizan mensajería informal  

### Diferenciador estratégico

Mientras herramientas como Trello gestionan tareas generales, la solución propuesta:

- Está adaptada al sector ingeniería  
- Está diseñada específicamente para reportes diarios de obra  
- Integra evidencias fotográficas  
- Se alinea a sistemas integrados de gestión  
- Está pensada para el contexto empresarial colombiano  

# Diseño de casos de pruebas funcionales

## 1. Casos de Prueba (CP)

### HU-01 – Gestión de cuentas de empleados

**Criterio de aceptación**  
Dado que el administrador está autenticado, cuando crea un usuario con datos válidos, el sistema debe registrarlo correctamente.

**CP-01**
- **Entrada:** nombre, correo, rol válido  
- **Acción:** crear usuario  
- **Resultado esperado:** usuario creado y visible en el sistema  

---

### HU-03 – Creación de proyectos

**Criterio de aceptación**  
Dado que el administrador accede al sistema, cuando crea un proyecto con datos válidos, este debe guardarse correctamente.

**CP-02**
- **Entrada:** nombre del proyecto, ciudad, fecha  
- **Acción:** crear proyecto  
- **Resultado esperado:** proyecto visible en el dashboard  

---

### HU-05 – Asignación de supervisores

**Criterio de aceptación**  
Dado que el administrador selecciona un proyecto, cuando asigna un supervisor, este debe quedar vinculado correctamente.

**CP-03**
- **Entrada:** proyecto + supervisor  
- **Acción:** asignar supervisor  
- **Resultado esperado:** supervisor asignado correctamente  

---

### HU-08 – Registro de reportes diarios

**Criterio de aceptación**  
Dado que el supervisor está autenticado, cuando registra un reporte con datos válidos, el sistema debe guardarlo correctamente.

**CP-04**
- **Entrada:** descripción + porcentaje de avance  
- **Acción:** registrar reporte  
- **Resultado esperado:** reporte almacenado correctamente  

---

### HU-10 – Carga de evidencias fotográficas

**Criterio de aceptación**  
Dado que el supervisor registra un reporte, cuando adjunta una imagen válida, esta debe cargarse correctamente.

**CP-05**
- **Entrada:** imagen JPG válida  
- **Acción:** subir imagen  
- **Resultado esperado:** imagen almacenada correctamente  

---

### HU-11 – Consulta de reportes

**Criterio de aceptación**  
Dado que el administrador accede a un proyecto, cuando consulta los reportes, estos deben visualizarse correctamente.

**CP-06**
- **Entrada:** selección de proyecto  
- **Acción:** consultar reportes  
- **Resultado esperado:** lista de reportes visible  

---

## 2. Ejecución de Pruebas

Se ejecutaron los casos de prueba definidos sobre el MVP desarrollado.

| Caso de Prueba | Resultado esperado | Resultado obtenido | 
|---------------|------------------|-------------------|
| CP-01 | Usuario creado | Usuario creado correctamente | 
| CP-02 | Proyecto creado | Proyecto visible en dashboard | 
| CP-03 | Supervisor asignado | Asignación correcta | 
| CP-04 | Reporte registrado | Reporte almacenado | 
| CP-05 | Imagen subida | Imagen cargada parcialmente | 
| CP-06 | Reportes visibles | Consulta exitosa | 

<img width="1863" height="892" alt="image" src="https://github.com/user-attachments/assets/40d35967-4702-46a0-bd1d-61dcdb420c80" />
<img width="1853" height="879" alt="image" src="https://github.com/user-attachments/assets/672674c6-f956-4ff3-ad63-49335c74587b" />
<img width="1866" height="944" alt="image" src="https://github.com/user-attachments/assets/5569376b-d738-4cb8-a169-d9345a75b6a6" />
<img width="1857" height="946" alt="image" src="https://github.com/user-attachments/assets/827e82ec-7653-46de-ab41-9dc5616c4aec" />
<img width="1468" height="479" alt="image" src="https://github.com/user-attachments/assets/687649df-5db8-4cbb-a882-b7bb410e79ff" />
<img width="1455" height="450" alt="image" src="https://github.com/user-attachments/assets/70bf3e2f-f848-40ad-93b3-f0e1b324b940" />
<img width="1870" height="962" alt="image" src="https://github.com/user-attachments/assets/09655f67-fceb-4e49-a3da-afbcaf4f894d" />
<img width="1469" height="132" alt="image" src="https://github.com/user-attachments/assets/ec32f003-2520-47b3-a831-84006509c404" />


---

# Calidad del Software

## 1. Estandares de Nombramiento

### Resumen
El proyecto sigue estandares oficiales y reconocidos por la comunidad para JavaScript, Node.js, React y PostgreSQL. Las convenciones son consistentes para variables, funciones, archivos, componentes, base de datos y endpoints.

### Por que lo usamos
- Reduce ambiguedad y hace el codigo mas facil de leer.
- Facilita el trabajo en equipo al usar un lenguaje comun.
- Evita errores en integraciones (API, DB y frontend).
- Hace mas simples las revisiones de codigo y el mantenimiento.

### Estandares principales
| Contexto | Convencion | Ejemplo | Estandar |
|----------|------------|---------|----------|
| Variables/funciones JS | camelCase | `profileImage`, `loadProjects()` | Oficial JS |
| Componentes React | PascalCase | `Dashboard`, `ProyectosSection` | React |
| Clases | PascalCase | `Pool`, `S3Client` | Oficial JS |
| Archivos backend | kebab-case | `user-permissions.js` | Node.js community |
| Archivos React | PascalCase | `Dashboard.jsx` | React community |
| Tablas y columnas DB | snake_case | `users`, `password_hash` | PostgreSQL |
| Endpoints API | kebab-case | `/user-permissions` | REST best practices |

*UPPER_CASE se usa para constantes de entorno (ej: `JWT_SECRET`).*

### Justificacion (referencias oficiales)
- JavaScript: MDN, Google Style Guide, Airbnb JS
- React: React Docs + Airbnb React
- PostgreSQL: Docs oficiales (identifiers)
- REST API: RESTful API design guidelines



---

## 2. Analisis Estatico de Codigo

### Herramientas usadas
- **ESLint** (analisis estatico JS/React)
- **Prettier** (formateo automatico)

### Por que lo usamos
- Detecta errores temprano y reduce fallas en produccion.
- Automatiza el formato, evitando discusiones de estilo.
- Asegura consistencia en todo el proyecto.
- Acelera el trabajo diario con correcciones automaticas.

### Por que se eligieron
- ESLint detecta errores de logica, variables no usadas y problemas de estilo.
- Prettier elimina inconsistencias de formato automaticamente.
- Se integran sin conflictos con `eslint-config-prettier`.

### Validacion automatica
- Al guardar (Ctrl+S), VS Code formatea y corrige.
- Se ejecuta en frontend y backend.

### Comandos principales
```bash
# Backend
cd backend
npm run lint
npm run lint:fix
npm run format

# Frontend
cd frontend
npm run lint
npm run lint:fix
npm run format

# Verificacion general
.\verify-code.ps1
```

---

## 3. Beneficios

- Codigo consistente y mas legible
- Menos errores en produccion
- Estandares claros para el equipo
- Correccion automatica de estilo
- Mayor mantenibilidad

---

## 4. Referencias Oficiales

- MDN JS Naming: https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/JavaScript#naming_conventions
- Google JS Style Guide: https://google.github.io/styleguide/jsguide.html#naming
- Airbnb JS/React: https://github.com/airbnb/javascript
- React Docs: https://react.dev/learn/thinking-in-react
- PostgreSQL Identifiers: https://www.postgresql.org/docs/current/sql-syntax-lexical.html#SQL-SYNTAX-IDENTIFIERS
- REST API Naming: https://restfulapi.net/resource-naming/

---


## 5. Referencias Oficiales

Para detalles exhaustivos, consulta:

-[ANALISIS_ESTATICO.md](https://github.com/EmiltonMenaA/PROYECTOS-RMM/blob/main/ANALISIS_ESTATICO.md) - Herramientas de análisis estático

-[README.md](https://github.com/EmiltonMenaA/PROYECTOS-RMM/blob/main/README.md) - Documentación general del proyecto
 
- https://github.com/EmiltonMenaA/PROYECTOS-RMM/blob/main/VERIFICACION_ESTANDARES.md - Documentación Estandares


---