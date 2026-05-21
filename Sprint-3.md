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

<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-markdown"># Documentación del Despliegue en AWS - Sistema RMM

## Información general

| Campo | Valor |
|-------|-------|
| Proyecto | Sistema de Gestión de Proyectos RMM |
| Repositorio | https://github.com/EmiltonMenaA/PROYECTOS-RMM |
| URL pública | https://rmm-proyecto.duckdns.org |
| Proveedor cloud | Amazon Web Services (AWS) |
| Región | us-east-2 (Ohio) |
| Fecha de despliegue | 19 de mayo de 2026 |
| Tipo de instancia | EC2 t2.micro (Free Tier) |
| Sistema operativo | Ubuntu Server 24.04 LTS |

---

## 1. Despliegue (en nube pública)

### Arquitectura

La aplicación está desplegada en AWS sobre una única instancia EC2 que ejecuta toda la pila tecnológica. Esto reduce costos para una demo de portafolio mientras mantiene una arquitectura limpia con separación de responsabilidades a nivel de software.

</code></pre>
<pre><code>                     Internet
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
</code></pre>
<pre><code>
### Stack desplegado

| Capa | Tecnología | Versión | Función |
|------|-----------|---------|---------|
| OS | Ubuntu Server | 24.04 LTS | Sistema operativo base |
| Runtime | Node.js | 20.20.2 | Ejecución del backend |
| Base de datos | PostgreSQL | 16.13 | Persistencia de datos |
| Web server | Nginx | 1.24.0 | Reverse proxy + servidor estático |
| Process manager | PM2 | 7.0.1 | Mantiene Node.js corriendo |
| SSL/TLS | Let's Encrypt (Certbot) | 2.9.0 | Certificado HTTPS gratuito |
| DNS | DuckDNS | - | Subdominio dinámico gratuito |

### Componentes desplegados

- **Frontend** (React 18 + Vite): Compilado a archivos estáticos en `/home/ubuntu/PROYECTOS-RMM/frontend/dist`, servido por Nginx.
- **Backend** (Node.js + Express): API REST corriendo en `localhost:4000`, gestionada por PM2.
- **Base de datos** (PostgreSQL): Instancia local en la EC2 con usuario dedicado `rmm_user` y base de datos `rmm_db`.
- **Almacenamiento de archivos**: Almacenamiento local en `backend/uploads/` accesible vía `/uploads/`.

---

## 2. Despliegue automático (mantenible y escalable)

### Mantenibilidad

**Process management con PM2**
- El backend se ejecuta bajo PM2, que monitorea el proceso y lo reinicia automáticamente si se cae.
- Configurado como servicio de systemd (`pm2-ubuntu.service`), por lo que sobrevive reinicios completos del servidor.
- Logs centralizados accesibles con `pm2 logs rmm-backend`.

**Renovación automática de certificados SSL**
- Certbot configuró un timer de systemd (`certbot.timer`) que renueva el certificado automáticamente antes de su expiración.
- El certificado actual expira el 17 de agosto de 2026 y se renueva sin intervención manual.

**Variables de entorno separadas**
- Configuración sensible (credenciales DB, JWT secret) en archivo `.env` fuera del control de versiones.
- `NODE_ENV=production` activa optimizaciones del runtime.

**Pipeline de actualización**

Cualquier cambio en producción se aplica con tres comandos:

```bash
cd ~/PROYECTOS-RMM
git pull
cd frontend &amp;&amp; npm run build
cd ../backend &amp;&amp; pm2 restart rmm-backend
</code></pre>
<h3>Escalabilidad</h3>
<p><strong>Escalado vertical inmediato</strong></p>
<ul>
<li>Cambiar de <code>t2.micro</code> a <code>t3.small</code>, <code>t3.medium</code>, etc. desde la consola AWS sin reconfigurar nada.</li>
<li>El precio escala linealmente y el cambio toma minutos.</li>
</ul>
<p><strong>Camino a escalado horizontal</strong>
Aunque el despliegue actual usa una sola EC2 para optimizar costos, está estructurado para migrar fácilmente:</p>

Componente | Migración futura
-- | --
Base de datos | Mover a RDS PostgreSQL gestionado
Archivos subidos | Cambiar STORAGE_PROVIDER=s3 (el código ya lo soporta)
Frontend | Subir dist/ a S3 + CloudFront
Backend | Auto Scaling Group + Application Load Balancer
DNS | Route 53 con health checks


<pre><code></code></pre>
</body></html><!--EndFragment-->
</body>
</html>

---

