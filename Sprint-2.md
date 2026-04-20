# Proyecto Integrador 2 - Sprint 2

## Notas Importantes

 **Por cada sprint** es necesario tener un repositorio de las ceremonias hechas al interior del equipo, con sus respectivas evidencias (grabaciones, fotos, actas de reuniones). Estas evidencias tendrán un peso en la rúbrica de evaluación.




---

##  Sprint 2

**OBJETIVO**: En este Sprint nos centramos en iterar y mejorar la implementación del producto. **SE ESPERAN AVANCES SUBSTANCIALES A NIVEL DE DESARROLLO.**



### Entregables


## 1. Segunda Versión del Caso de Negocio

Para el trabajo del Caso de Negocio, deben actualizar en la Wiki el documento con la estructura que se detalla en el "Esquema del Caso de Negocio". Para la entrega del Sprint 2 solo deben desarrollar las siguientes secciones:

### 1.1. Finanzas

#### Presupuesto Pre-Operación

Elabore un presupuesto global para la ejecución del proyecto. Pueden agregar, eliminar, modificar o desglosar los campos de la tabla a su conveniencia.

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|---|---|---|---|---|
| PERSONAL | | | | |
| EQUIPOS | | | | |
| LICENCIAS | | | | |
| ACTIVOS DIGITALES | | | | |
| TRANSPORTE | | | | |
| REGISTRO DE PROPIEDAD INTELECTUAL | | | | |
| PUBLICIDAD | | | | |
| **TOTAL** | | | | |

Una vez completada la anterior tabla, tendrá el presupuesto de lo que costaría desarrollar el producto o servicio para llevarlo al mercado; es allí cuando comienza la operación.

#### Presupuesto de la Operación

Una vez establecido el presupuesto para desarrollar el producto o servicio, procedemos a presupuestar el costo de su distribución, venta y uso.

##### Costos Fijos

Costos que se mantienen independientes del número de productos o clientes. Estime su valor aproximado mensual.

| Rubro | Valor mensual |
|---|---|
| | |
| | |

##### Costos Variables

Son costos asociados a la cantidad de productos o clientes.

| Rubro | Valor por unidad o cliente |
|---|---|
| | |
| | |

---

### 1.2. Riesgos

#### Inventario de Riesgos

Identifique los posibles riesgos asociados al desarrollo y operación del proyecto.

| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Falla del servidor | Interrupción de la potencia durante 5 minutos por falla en la UPS |
| R2 | | |
| R3 | | |

#### Matriz de Probabilidad e Impacto

Ubique los riesgos en la siguiente matriz:

|  | **Despreciable** | **Marginal** | **Moderado** | **Crítico** | **Catastrófico** |
|---|---|---|---|---|---|
| **Seguro** | Riesgo Bajo | Riesgo Moderado | Riesgo Alto | Riesgo Extremo | Riesgo Extremo |
| **Muy Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Moderado | Riesgo Extremo |
| **Posible** | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Moderado | Riesgo Alto |
| **Poco Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |
| **Raro** | Riesgo Mínimo | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |

#### Matriz RACI

Use la matriz RACI (R: Responsible, A: Accountable, C: Consulted, I: Informed) para establecer el nivel de involucramiento de las personas en el proyecto; incluido el Product Owner.

| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder |
|---|---|---|---|---|
| 1. Identificar riesgos | A | R | C | I |
| 2. | | | | |

#### Estrategias de Mitigación

Después de identificar y analizar los riesgos asociados al proyecto, plantee al menos una estrategia para mitigar o contener cada uno de ellos.

Dichas estrategias deben ser:
- Coherentes con los responsables
- Pertinentes a la probabilidad
- Efectivas frente al impacto de sus respectivos riesgos

| Código Riesgo | Estrategia de Mitigación | Responsable |
|---|---|---|
| R1 | | |
| R2 | | |

---

## 2. Protocolo Pruebas de Usabilidad

Planear las pruebas de usabilidad con los usuarios finales que van a utilizar el sistema.

>  **OJO**: Solo se deben **planear** las pruebas; la ejecución de estas se realizará durante el Sprint 3.

### Estructura del Protocolo

#### Tareas

- ¿Las tareas están redactadas de forma comprensible?
- ¿Las tareas representan objetivos reales del usuario?

**Tabla de Tareas**:

| # | Tarea | Descripción | Usuario Objetivo |
|---|---|---|---|
| 1 | | | |
| 2 | | | |

#### Hipótesis y Preguntas

- ¿Las hipótesis están formuladas con base en el diseño o supuestos previos?
- ¿Las preguntas de investigación están alineadas con las tareas?
- ¿Los criterios de evaluación son medibles (p. ej. tiempo, tasa de éxito, errores, satisfacción)?

**Tabla de Hipótesis y Criterios**:

| Hipótesis | Pregunta de Investigación | Criterios de Evaluación | Métrica |
|---|---|---|---|
| | | | |
| | | | |

---

## 3. Pruebas Automáticas de Software

El proyecto debe tener una estrategia de pruebas automáticas que garanticen la calidad y el buen funcionamiento de la aplicación.

### Estrategia de Pruebas

Documente la estrategia usando la siguiente tabla:

| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| Ej: Algoritmo, Funcionalidad, Historia de Usuario, Flujo completo, Integración entre Componentes | Ej: Unitarias, Propiedades, Escenarios, Integración, E2E, Golden, Performance | Argumentar por qué se escogió ese tipo de prueba para la funcionalidad en particular |
| | | |
| | | |

### Consideraciones Importantes

 Debe existir coherencia entre las pruebas automáticas y los casos de prueba y criterios de aceptación de sus respectivas historias de usuario.

**Las pruebas automáticas no reemplazan completamente las pruebas manuales**, por el contrario, las complementan y permiten que las manuales se enfoquen en aspectos más humanos como la usabilidad.

 **Todas las funcionalidades entregadas deben estar cubiertas por al menos dos pruebas automáticas**:
- Una que contemple el **happy path**
- Otra para un **flujo alternativo**

### Extras (Opcionales pero Recomendados)

- Corregir los elementos detectados en el Sprint 1 por las herramientas de análisis estático de código
- Ejecutar las pruebas automáticas en cada pull request y evitar un merge si las pruebas fallan
- Llevar un control sobre el coverage del código

---

## 4. Desarrollo de Código - MVP V2

### Entregable

Un desarrollo funcional **Mínimo Viable (MVP)** que contenga las funcionalidades de la solución planeadas en el Sprint 2 en el repositorio.

### Criterios de Evaluación

#### Cumplimiento Funcional

- ¿Las historias de usuario planeadas para el Sprint 2 fueron implementadas correctamente en el MVP?

#### Gestión Técnica del Desarrollo

- ¿Se usaron adecuadamente las herramientas de desarrollo como Git?
- ¿El repositorio contiene todo el código correspondiente al MVP?

---



**Última actualización**: 20/04/2025  
**Responsable**: [PROYECTOS RMM / Emilton Mena Acevedo]
