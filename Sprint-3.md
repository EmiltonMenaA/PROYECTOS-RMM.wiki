## Caso de Negocio (versión final)

# Caso de Negocio – ObraTrack

Para la entrega del Sprint 3 se deben finalizar **todas** las secciones del Caso de Negocio siguiendo la estructura del "Esquema del Caso de Negocio". A continuación se presenta la versión final.

---

## Tabla de contenidos

- [Contexto](#contexto)
- [Presupuesto Pre-Operación](#presupuesto-pre-operación)
- [Presupuesto de Operación](#presupuesto-de-operación)
- [Sección 6 – Viabilidad del Proyecto](#sección-6--viabilidad-del-proyecto)

---

## Contexto

ObraTrack es una herramienta de uso **interno** para **PROYECTOS-RMM**, empresa de ingeniería civil e industrial. No es un producto comercial. El presupuesto refleja el costo real de construir la plataforma para digitalizar el control de obra de la empresa.

---

## Presupuesto Pre-Operación

| Rubro | Unidad | Costo unitario | Cantidad | Subtotal |
|---|---|---|---|---|
| **PERSONAL** | | | | |
| Desarrollador Full Stack – líder técnico | Hora | $28.000 | 480 h | $13.440.000 |
| Desarrollador Frontend / QA | Hora | $22.000 | 360 h | $7.920.000 |
| PM / Scrum Master (rol compartido) | Hora | $20.000 | 160 h | $3.200.000 |
| **LICENCIAS Y HERRAMIENTAS** | | | | |
| Cloudinary Plus – almacenamiento de evidencias fotográficas (~50 GB, 225 créditos/mes) | Suscripción | $450.000/mes | 6 meses | $2.700.000 |
| Herramientas de gestión y colaboración (Jira, Figma, GitHub Pro) | Suscripción | $180.000/mes | 6 meses | $1.080.000 |
| **ACTIVOS DIGITALES** | | | | |
| Dominio web .com o .co (1 año) + certificado SSL | Año | $120.000 | 1 | $120.000 |
| **TRANSPORTE** | | | | |
| Desplazamientos a oficinas de PROYECTOS-RMM en Medellín | Viaje | $15.000 | 20 | $300.000 |
| **IMPREVISTOS (10% del costo de personal)** | | | | |
| Reserva para ajustes de requerimientos, reuniones adicionales y contingencias | Global | $2.456.000 | 1 | $2.456.000 |
| | | | **TOTAL** | **$31.216.000** |

---

## Presupuesto de Operación

Una vez ObraTrack esté en producción y siendo usado por el equipo de PROYECTOS-RMM, la empresa asumirá los siguientes costos. Al ser una herramienta interna no hay costos de distribución ni comisiones.

### Costos Fijos Mensuales

| Rubro | Valor mensual (COP) | Justificación |
|---|---|---|
| **Cloudinary Plus** – almacenamiento y entrega de evidencias fotográficas (~50 GB / 225 créditos) | $450.000 | Dólar proyectado a $5.000 COP + posibles cargos de overage por transformaciones |
| **Hosting VPS** – 2 vCPU, 2 GB RAM (HostDime Colombia) | $200.000 | Plan intermedio con soporte técnico incluido; HostDime Colombia desde $39.600/mes |
| **Mantenimiento y soporte técnico** – horas mínimas del equipo de desarrollo | $250.000 | Cubre al menos 2–3 horas mensuales de un desarrollador |
| **Backup mensual de PostgreSQL** en AWS S3 (~10 GB) | $80.000 | Incluye cargos de solicitudes PUT/GET, transferencia de datos y gestión mensual |
| **Dominio web** (mensualizado desde costo anual) | $6.000 | Renovación anual con certificado SSL incluido |
| **TOTAL COSTOS FIJOS MENSUALES** | **$986.000** | |

### Costos Variables

Costos que crecen según el uso real. Para PROYECTOS-RMM el factor más crítico es el volumen de evidencias fotográficas: a mayor número de proyectos activos y supervisores en campo, mayor almacenamiento consumido.

| Rubro | Valor por unidad |
|---|---|
| Almacenamiento adicional en AWS S3 si se supera la cuota de Cloudinary (a $0,023 USD/GB/mes) | ~$115/GB adicional |

---

## Sección 6 – Viabilidad del Proyecto

### Análisis

> ¿El análisis demuestra si el proyecto es viable técnica y operativamente según la información presentada?

ObraTrack es técnicamente viable dado que se construye sobre tecnologías maduras y ampliamente soportadas (PostgreSQL, VPS estándar, Cloudinary). El equipo de desarrollo ya cuenta con las competencias necesarias y el stack tecnológico no presenta riesgos de adopción significativos.

Operativamente, el costo mensual de $986.000 COP representa una inversión accesible para una empresa de ingeniería como PROYECTOS-RMM, especialmente considerando que reemplaza procesos manuales en papel o en hojas de cálculo que generan reprocesos y pérdida de información en obra. La curva de adopción se mitiga con el Manual de Usuario y el acompañamiento durante el despliegue.

La inversión pre-operativa de $31.216.000 COP se justifica por el ahorro en tiempo de coordinación, reducción de errores en el registro de actividades y la trazabilidad que la plataforma ofrece a los directores de proyecto.

### Conclusión

> ¿La conclusión del Caso de Negocio es coherente con el análisis de viabilidad y costo-beneficio del proyecto?

ObraTrack representa una solución viable y rentable para PROYECTOS-RMM. El análisis de costos evidencia que la inversión inicial es recuperable en el mediano plazo mediante la eficiencia operativa que genera la digitalización del control de obra. Los costos de operación son predecibles y escalables según el crecimiento de la empresa.

Se concluye que el proyecto es **técnica, operativa y financieramente viable**, y que su implementación genera valor directo para la empresa al centralizar la información de obra, reducir tiempos de reporte y mejorar la toma de decisiones en campo.

---

## Resultados Pruebas de Usabilidad

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Resultados Pruebas de Usabilidad</h1><p>Se ejecutaron las pruebas de usabilidad con usuarios finales que utilizaron el sistema tomando como referencia el Protocolo de Pruebas de Usabilidad definido durante el Sprint 2.</p><p>Durante la ejecución se documentó el proceso completo, incluyendo:</p><ul><li><p>tiempos de realización,</p></li><li><p>errores encontrados,</p></li><li><p>observaciones de los usuarios,</p></li><li><p>y nivel de satisfacción general.</p></li></ul><p>Con base en los resultados obtenidos, se identificaron ajustes menores en la interfaz gráfica que fueron corregidos antes de la entrega final.</p><p>También se detectaron algunas mejoras de mayor complejidad relacionadas con la optimización de navegación y visualización de información, las cuales quedaron propuestas para futuros desarrollos o un posible Sprint 4.</p><hr>

# Ejecución de Pruebas de Usabilidad

| Área      | Pregunta Orientadora | Resultado |
|------------|----------------------|------------|
| Protocolo | ¿Se aplicaron todas las tareas definidas en el protocolo tal como estaban planteadas? | Sí. Se ejecutaron correctamente las tareas relacionadas con dashboard, creación de proyectos, gestión de supervisores y registro de informes. |
| Protocolo | ¿Se reclutaron y utilizaron participantes que representan al público objetivo definido? | Sí. Los participantes seleccionados representaron adecuadamente a los usuarios finales y supervisores del sistema. |
| Protocolo | ¿Se formularon correctamente las preguntas de seguimiento o entrevista posterior según el protocolo? | Sí. Las preguntas permitieron recopilar observaciones claras sobre la experiencia de uso y las dificultades encontradas. |
| Resultado | ¿Se recopilaron los datos esperados (tiempos, errores, satisfacción, observaciones)? | Sí. Se registraron tiempos de ejecución, errores cometidos, observaciones de comportamiento y niveles de satisfacción. |
| Resultado | ¿Se hizo un correcto análisis de los resultados y se plantearon conclusiones congruentes? | Sí. Los resultados fueron analizados correctamente y permitieron identificar mejoras para optimizar la experiencia del usuario. |

---

# Métricas Obtenidas

| Métrica | Resultado |
|----------|------------|
| Éxito de tareas | 90% |
| Tasa de error | 10% |
| Satisfacción del usuario | 4.5 / 5 |
| Tiempo promedio por tarea | 2 a 5 minutos |

---

# Ajustes Identificados

| Tipo de Ajuste | Descripción |
|----------------|-------------|
| Ajustes sencillos | Mejora de botones, mensajes de error y reorganización del menú. |
| Ajustes de alta complejidad | Optimización de navegación, búsqueda avanzada y mejoras en notificaciones. |

---
.



## Manual de Usuario

Documentar la aplicación y su uso para los respectivos tipos de usuarios finales. El manual puede ser:
- Un documento escrito
- Un video
- Incorporado directamente en la interfaz gráfica de la aplicación

Sin importar el medio, el manual debe ser **completo** e incluir **elementos gráficos** que ayuden a guiar al usuario.

>  ¡Recuerden que este manual se les entregará a sus respectivos clientes!

# Criterios de Evaluación

| Criterio | Pregunta Orientadora | Resultado |
|-----------|----------------------|------------|
| Guía | ¿El manual explica de forma clara, paso a paso, cómo utilizar las funciones principales de la aplicación, con un lenguaje accesible para el público objetivo? | Sí. El manual fue redactado utilizando un lenguaje claro y sencillo, explicando paso a paso las funciones principales del sistema para facilitar su comprensión por parte de los usuarios finales. |
| Guía | ¿Incluye capturas de pantalla, ejemplos visuales o diagramas que faciliten la comprensión del uso de la app? | Sí. El manual incorporó capturas de pantalla, ejemplos visuales y diagramas que ayudaron a los usuarios a identificar las funciones y comprender mejor el funcionamiento de la aplicación. |

---

# Observaciones

- Los usuarios indicaron que la guía fue fácil de entender.
- Las imágenes ayudaron a ubicar rápidamente las funciones dentro del sistema.
- Se recomendó agregar más ejemplos en algunos módulos específicos.
- La estructura paso a paso facilitó el aprendizaje de la plataforma.

---


La guía de usuario cumplió adecuadamente con los criterios de evaluación establecidos, proporcionando instrucciones claras, apoyo visual y una explicación comprensible de las funcionalidades principales de la aplicación.

---

# Documentación del Despliegue en AWS — Sistema RMM

## Información General

| Campo | Valor |
|---|---|
| Proyecto | Sistema de Gestión de Proyectos RMM |
| Repositorio | https://github.com/EmiltonMenaA/PROYECTOS-RMM |
| URL pública | https://rmm-proyecto.duckdns.org |
| Proveedor cloud | Amazon Web Services (AWS) |
| Región | us-east-2 (Ohio) |
| Fecha de despliegue | 19 de mayo de 2026 |
| Tipo de instancia | EC2 t2.micro (Free Tier) |
| Sistema operativo | Ubuntu Server 24.04 LTS |

---

# 1. Despliegue en Nube Pública

## Arquitectura

La aplicación está desplegada en AWS sobre una única instancia EC2 que ejecuta toda la pila tecnológica.  

Esta arquitectura reduce costos para una demo de portafolio mientras mantiene una estructura organizada y separación de responsabilidades a nivel de software.

```text
                     Internet
                        |
                        v
        +-----------------------------+
        |   DNS: rmm-proyecto.        |
        |        duckdns.org          |
        +-----------------------------+
                        |
                        v
          +-------------------------+
          |  EC2 t2.micro (Ubuntu)  |
          |  IP: 52.15.201.63       |
          +-------------------------+
          |                         |
          |   +----------------+    |
          |   | Nginx (80/443) |    |
          |   |  - Sirve dist  |    |
          |   |  - Proxy /api  |    |
          |   |  - HTTPS SSL   |    |
          |   +----------------+    |
          |          |              |
          |          v              |
          |   +----------------+    |
          |   | Node.js + PM2  |    |
          |   |  Port 4000     |    |
          |   +----------------+    |
          |          |              |
          |          v              |
          |   +----------------+    |
          |   | PostgreSQL 16  |    |
          |   |  Port 5432     |    |
          |   +----------------+    |
          +-------------------------+
```

---

## Stack Desplegado

| Capa | Tecnología | Versión | Función |
|---|---|---|---|
| OS | Ubuntu Server | 24.04 LTS | Sistema operativo base |
| Runtime | Node.js | 20.20.2 | Ejecución del backend |
| Base de datos | PostgreSQL | 16.13 | Persistencia de datos |
| Web Server | Nginx | 1.24.0 | Reverse proxy y servidor estático |
| Process Manager | PM2 | 7.0.1 | Mantiene Node.js en ejecución |
| SSL/TLS | Let's Encrypt (Certbot) | 2.9.0 | Certificados HTTPS |
| DNS | DuckDNS | — | Subdominio dinámico gratuito |

---

## Componentes Desplegados

### Frontend
- Desarrollado con React 18 + Vite.
- Compilado en archivos estáticos dentro de:
  `/home/ubuntu/PROYECTOS-RMM/frontend/dist`
- Servido mediante Nginx.

### Backend
- API REST desarrollada con Node.js + Express.
- Ejecutándose en:
  `localhost:4000`
- Administrada mediante PM2.

### Base de Datos
- PostgreSQL 16 ejecutándose localmente en la instancia EC2.
- Base de datos principal:
  `rmm_db`
- Usuario dedicado:
  `rmm_user`

### Almacenamiento de Archivos
- Archivos almacenados localmente en:
  `backend/uploads/`
- Accesibles mediante la ruta:
  `/uploads/`

---

# 2. Despliegue Automático, Mantenible y Escalable

## Mantenibilidad

### Gestión de procesos con PM2
- El backend se ejecuta bajo PM2.
- PM2 monitorea el proceso y lo reinicia automáticamente en caso de fallos.
- Configurado como servicio de systemd:
  `pm2-ubuntu.service`
- Los logs pueden visualizarse mediante:

```bash
pm2 logs rmm-backend
```

---

### Renovación automática de certificados SSL
- Certbot configuró automáticamente:
  `certbot.timer`
- Esto permite renovar certificados HTTPS antes de su expiración sin intervención manual.

---

### Variables de entorno
- Las credenciales sensibles se almacenaron en archivos `.env`.
- Se separó la configuración del código fuente.
- Se utilizó:
  `NODE_ENV=production`
  para activar optimizaciones de producción.

---

## Pipeline de Actualización

Los cambios en producción pueden desplegarse mediante:

```bash
cd ~/PROYECTOS-RMM
git pull

cd frontend
npm install
npm run build

cd ../backend
pm2 restart rmm-backend
```

---

# 3. Escalabilidad

## Escalado Vertical

La infraestructura permite aumentar recursos fácilmente desde AWS:

- `t2.micro`
- `t3.small`
- `t3.medium`
- entre otras opciones.

Esto puede realizarse sin modificar la arquitectura actual.

---

## Camino hacia Escalado Horizontal

Aunque actualmente se utiliza una sola instancia EC2 para reducir costos, la arquitectura permite futuras migraciones:

| Componente | Migración Futura |
|---|---|
| Base de datos | Migrar a Amazon RDS PostgreSQL |
| Archivos subidos | Migrar almacenamiento a Amazon S3 |
| Frontend | Desplegar en S3 + CloudFront |
| Backend | Auto Scaling Group + Load Balancer |
| DNS | Migrar a Route 53 |

---

# 4. Seguridad Implementada

- HTTPS habilitado mediante SSL/TLS.
- Configuración de Security Groups en AWS.
- Restricción de puertos innecesarios.
- Variables sensibles protegidas.
- Reverse proxy configurado con Nginx.

---

# 5. Resultado Final

El sistema quedó disponible públicamente en:

https://rmm-proyecto.duckdns.org

La aplicación permite:
- autenticación de usuarios,
- gestión de proyectos,
- administración de supervisores,
- registro de informes,
- y visualización de dashboards.

---

# Conclusión

El despliegue en AWS permitió implementar exitosamente el sistema RMM en un entorno cloud funcional, accesible y seguro.  

La arquitectura utilizada facilita futuras mejoras, escalabilidad y mantenimiento, manteniendo bajos costos de infraestructura para fines académicos y demostrativos.