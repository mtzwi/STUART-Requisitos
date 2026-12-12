# STUART-Requisitos

Repositorio del **Documento de Requisitos del Negocio (DRN)** del proyecto **Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares**, elaborado por el **Equipo 12** de la Facultad de Estadística e Informática de la Universidad Veracruzana.

La versión vigente es **v1.0 — Candidata a línea base (Entrega final académica; sujeta a ratificación por patrocinador institucional)**. El documento sigue la estructura de *Visión y Alcance* de Karl Wiegers y Joy Beatty y se entrega como un archivo LaTeX autocontenido, compilable con pdfLaTeX.

---

## 1. Propósito del proyecto

El proyecto busca definir, con evidencia verificable, el problema de negocio y el alcance de un sistema de información que apoye la **trazabilidad operativa** del procedimiento de ajustes razonables curriculares de la Universidad Veracruzana (UV), sin sustituir las decisiones de las instancias académicas competentes.

El DRN responde, entre otras, a estas preguntas:

- ¿Qué problema institucional se atiende y qué evidencia lo sustenta?
- ¿Qué valor espera obtener la institución y cómo se medirá?
- ¿Qué entra y qué no entra en la versión inicial del producto?
- ¿Quiénes son los interesados del negocio y qué límites tienen?
- ¿Qué riesgos, supuestos, dependencias y asuntos abiertos condicionan el alcance?

El DRN **no** define actores del software, casos de uso, permisos concretos ni reglas de interfaz. Esos elementos corresponden al **Documento de Requisitos de Usuario (DRU)** y al **Documento de Requisitos de Software (DRS)**.

---

## 2. Estructura del documento

El archivo principal es:

```text
DRN/DRN_Equipo12.tex
```

La estructura sigue la plantilla estándar de Wiegers y Beatty:

| Sección | Contenido |
|---|---|
| Portada y control de cambios | Versión, estado formal, autoras y autor, historial v0.1–v1.0. |
| Nota de lectura | Etiquetas `[Propuesta]`, `[Supuesto]` y `[TBD]`. |
| 1. Requisitos del Negocio | Antecedentes, problema u oportunidad (estructura de Compton), objetivos, métricas, visión, riesgos, supuestos y dependencias. |
| 2. Alcance y limitaciones | Características principales (AL-01 a AL-08), concepto de operación y ciclo de vida, alcance por versiones y exclusiones. |
| 3. Contexto del Negocio | Perfiles de interesados, prioridades del proyecto y consideraciones para el despliegue. |
| Apéndice A | Matriz consolidada de Asuntos Abiertos `AA-01` a `AA-14`. |
| Apéndice B | Glosario normativo, institucional y operativo. |
| Apéndice C | Índice de fuentes y notas de alcance. |
| Apéndice D | Matriz de trazabilidad entre objetivos, métricas, alcance, riesgos y evidencia. |

### 2.1. Archivos auxiliares

- `DRN/DRN_Equipo12.pdf`: compilación de referencia de la versión v1.0.
- `Documentos/`: expediente normativo y de referencia del curso (PDF y DOCX).

---

## 3. Conceptos clave del dominio

### 3.1. Actores institucionales

| Sigla | Significado | Papel en el proyecto |
|---|---|---|
| **UAT** | Unidad de Accesibilidad Tecnológica | Opera servicios técnicos de accesibilidad, recibe solicitudes y evalúa su factibilidad operativa. No aprueba ajustes curriculares. |
| **CENDHIU** | Centro para el Desarrollo Humano e Integral de los Universitarios | Coordinación, acompañamiento y registro institucional en materia de inclusión. |
| **PUEI** | Programa Universitario de Educación Inclusiva | Coordinaciones regionales con funciones normativas de acompañamiento y seguimiento. |
| **CUTAI** | Coordinación Universitaria de Transparencia, Acceso a la Información y Protección de Datos Personales | Revisión de condiciones de tratamiento y protección de datos personales. |
| **DGAE** | Dirección General de Administración Escolar | Valoraciones escolares en los casos específicos previstos por la normativa. |
| **DGTI** | Dirección General de Tecnologías de la Información | Infraestructura, soporte y eventuales integraciones tecnológicas. |
| **CTAIE** | Comisión Técnico-Académica de Ingreso y Escolaridad | Acuerdos específicos de escolaridad y permanencia; no generalizables a todos los ajustes. |

### 3.2. Dos tipos de solicitud

El DRN distingue dos naturalezas de solicitud que no deben confundirse:

1. **Solicitud de Material o Servicio Técnico**: atención discreta y finita. Ejemplos: impresión Braille, modelos 3D, revisión de accesibilidad, adaptación de documentos, asesoría sobre una herramienta.
2. **Solicitud de Ajuste Razonable Curricular**: gestión longitudinal del caso académico de una persona a lo largo de su trayectoria, con actuaciones de distintas instancias y continuidad entre períodos, experiencias educativas y docentes.

La primera puede ser atendida por la UAT; la segunda involucra a autoridades académicas, Consejo Técnico, Tutoría, Enlace PUEI y CENDHIU, y no puede ser aprobada por el software ni por la UAT por sí sola.

### 3.3. Frontera institucional

El proyecto distingue explícitamente:

- Los **servicios técnicos de accesibilidad** que opera la UAT (`DOC-47`, `P15`).
- El **procedimiento institucional de ajustes razonables curriculares**, cuya competencia recae en las entidades académicas y el CENDHIU (`DOC-31`, arts. 9–18; `DOC-46`, Secciones 4–5; Reglamento Interno de la FEI).

Esta frontera es una decisión de diseño y una condición de legitimidad del producto. El sistema documenta y consulta actuaciones; no aprueba, rechaza ni modifica ajustes curriculares.

### 3.4. Conceptos metodológicos

- **DRN**: Documento de Requisitos del Negocio. Define problema, valor, alcance y contexto.
- **DRU**: Documento de Requisitos de Usuario. Define actores, casos de uso, permisos y experiencia de usuario.
- **DRS**: Documento de Requisitos de Software. Define requisitos funcionales, reglas, datos e interfaces verificables.
- **Product Champion**: representante clave de un perfil de interesado para validación, priorización y aceptación. No confiere autoridad de aprobación.
- **DUA, PIAR y DIAC**: enfoques e instrumentos citados como referencia conceptual de la tesina `DOC-51` (2023), no implementada institucionalmente. No se adoptan sus formatos obligatorios de identificación o diagnóstico del Anexo 5.

---

## 4. Objetivos, métricas y alcance

### 4.1. Objetivos de negocio

| ID | Objetivo | Métrica |
|---|---|---|
| **OB-01** | Incrementar los casos de apoyo con continuidad documentada ante cambios de período, docente o entidad académica. | M-01 |
| **OB-02** | Incrementar los casos con comunicación oportuna y pertinente al personal docente, con protección de la privacidad. | M-02 |
| **OB-03** | Incrementar los apoyos con retroalimentación documentada de la persona beneficiaria sobre su utilidad. | M-03 |
| **OB-04** | Centralizar el registro y la evaluación de factibilidad operativa de todas las solicitudes entrantes a la UAT, diferenciando material/servicio técnico de ajuste curricular. | M-04 |

Todas las métricas usan la notación `(casos o apoyos elegibles / total elegible) × 100`. Sus líneas base, períodos, fuentes y metas se marcan como `[TBD]` y se gestionan en `AA-07`.

### 4.2. Alcance por versiones

| Bloque | Elementos | Justificación |
|---|---|---|
| **v1.0 - MVP** | `AL-01`, `AL-02`, `AL-03`, `AL-04`, `AL-05` | Registro central, consulta autorizada, notificación oportuna, retroalimentación de utilidad y bitácora con reportes agregados. |
| **v2.0+** | `AL-06`, `AL-07`, `AL-08` | Seguimiento longitudinal, catálogo abierto de servicios y alertas preventivas; requieren gobernanza y validación de contenidos. |

El ciclo de vida de una solicitud usa los estados `Registrada`, `En valoración operativa`, `En atención / En coordinación académica`, `Entregada`, `Validada por persona beneficiaria` y `Cerrada`, con dos estados terminales alternativos: `No viable operativamente` y `Desistida por solicitante`. No existe un estado de canalización externa ni de cancelación unilateral por la UAT.

### 4.3. Exclusiones principales

- Aprobación automática de ajustes curriculares.
- Diagnósticos clínicos o exigencia de certificados médicos.
- Automatización de la producción física o técnica de la UAT.
- Integraciones automáticas en la v1.0.
- Cancelación unilateral de solicitudes por la UAT.
- Canalización o derivación directa a otras dependencias.
- Sustitución de las decisiones de las instancias competentes.

La planificación de lanzamientos y fechas no es una exclusión del producto: se gestiona como asunto abierto `AA-04`.

---

## 5. Riesgos, supuestos y asuntos abiertos

### 5.1. Riesgos del negocio

| ID | Riesgo | Mitigación |
|---|---|---|
| **RG-01** | Atribuir al sistema o a la UAT funciones de aprobación que no les corresponden. | Delimitar competencias, validar con autoridades y excluir la aprobación automática (`AA-01`). |
| **RG-02** | Tratar datos personales sin condiciones de acceso, resguardo y base jurídica. | Evaluación de impacto, minimización, permisos por rol y revisión de la CUTAI (`AA-10`, `DOC-11`). |
| **RG-03** | Diseñar sin participación de las personas beneficiarias y reproducir barreras. | Validación participativa, Product Champions y pruebas de accesibilidad (`AA-11`). |

### 5.2. Supuestos operativos

- **SUP-01**: disponibilidad de conectividad y equipo de cómputo en la UAT y entidades participantes.
- **SUP-02**: no se exigirán certificados médicos ni documentos de identificación de forma obligatoria para iniciar una solicitud. La documentación clínica, si existe, se gestiona por separado en el CENDHIU. Esta decisión descarta el Anexo 5 de `DOC-51`.
- **SUP-03**: las instancias institucionales designarán responsables y responderán los asuntos abiertos.
- **SUP-04**: la revisión de protección de datos estará disponible antes de la operación.

### 5.3. Asuntos abiertos

La matriz completa está en el **Apéndice A** del DRN. Los códigos vigentes son `AA-01` a `AA-14`. La renumeración consolidó los antiguos códigos 13, 15 y 17 en `AA-12`, `AA-13` y `AA-14`, respectivamente. Los códigos retirados no se reutilizan.

---

## 6. Convenciones de evidencia y trazabilidad

Cada afirmación sustantiva se acompaña de una etiqueta entre corchetes:

| Prefijo | Significado |
|---|---|
| `OB-` | Objetivo de negocio. |
| `M-` | Métrica de éxito. |
| `RG-` | Riesgo del negocio. |
| `SUP-` | Supuesto. |
| `DEP-` | Dependencia. |
| `AL-` | Elemento de alcance. |
| `AA-` | Asunto abierto. |
| `RC-` | Registro común de la primera entrevista. |
| `E-` / `E2-` | Notas de la primera y segunda entrevista. |
| `VAL-` | Hallazgo de la sesión de validación con la UAT. |
| `DOC-` | Documento normativo o de referencia. |
| `SIS-` | Sitio institucional. |
| `PY-` | Entregable previo del proyecto. |
| `AC-` | Actor del software: **reservado al DRU/DRS**, no se usa en el DRN. |

Etiquetas de estado:

- `[Propuesta]`: decisión del equipo pendiente de aprobación.
- `[Supuesto]`: condición provisional que requiere confirmación.
- `[TBD]`: dato o umbral pendiente, vinculado a un `AA-xx`.

---

## 7. Actividades de análisis realizadas

1. **Revisión documental** del marco normativo y de los documentos del expediente (`DOC-01`, `DOC-11`, `DOC-31`, `DOC-32`, `DOC-45`, `DOC-46`, `DOC-47`, `DOC-51`).
2. **Primera entrevista** con la UAT y codificación del registro común (`RC-`).
3. **Segunda entrevista** y análisis de fragmentos (`E2-`), con énfasis en comunicación, continuidad y registros.
4. **Sesión de validación con la UAT** (`VAL-01` a `VAL-25`), incluida la exclusión de cancelación unilateral (`VAL-20`).
5. **Modelado del negocio**: objetivos, métricas, riesgos, supuestos, dependencias y alcance por versiones.
6. **Análisis de interesados** y separación metodológica entre interesados del negocio, clases de usuario y actores del software.
7. **Consolidación de asuntos abiertos** y renumeración consecutiva.
8. **Estructuración editorial y control de maquetación**, con tablas multipágina y anchos calculados para evitar desbordamientos.
9. **Verificación de trazabilidad**: referencias cruzadas, códigos retirados, tablas, figuras y fuentes.
10. **Revisión de estilo y terminología**: lenguaje incluyente, títulos uniformes y versión v1.0 en encabezado y pie.

---

## 8. Compilación

Requisitos: una distribución TeX con pdfLaTeX (MiKTeX o TeX Live) y los paquetes estándar declarados en el preámbulo.

```powershell
cd DRN
pdflatex -interaction=nonstopmode DRN_Equipo12.tex
pdflatex -interaction=nonstopmode DRN_Equipo12.tex
```

También es compatible con:

```powershell
latexmk -pdf DRN_Equipo12.tex
```

> En el entorno de entrega, `latexmk` puede requerir Perl. Si no está disponible, usar las dos pasadas de `pdflatex` para resolver índice y referencias cruzadas.

### 8.1. Imágenes

El documento conserva los marcadores de posición de:

- `arbol_caracteristicas.png`
- `diagrama_contexto.png`
- `mapa_ecosistema.png`

Si los archivos existen junto al `.tex`, se insertan automáticamente; si no, se muestra un espacio reservado. No se reportan como faltantes.

---

## 9. Historial de versiones

| Versión | Fecha | Responsable | Cambio |
|---|---|---|---|
| v0.1 | 25/10/2026 | Wilma Martínez Ramírez | Borrador de visión (`PY-03`). |
| v0.2 | 26/10/2026 | Mitul Rebolledo Gallardo | Propuestas identificadas (`PY-04`). |
| v0.3 | 02/11/2026 | Santiago Navarro Pulido | Cotejo de entrevistas y fuentes. |
| v0.4 | 02/11/2026 | Santiago Navarro Pulido | Objetivos, `AL-01`–`AL-04`, interesados y anexos. |
| v0.5 | 11/11/2026 | Mitul Rebolledo Gallardo | Adaptación a plantilla, alcance por versiones y diagramas. |
| v0.6 | 21/11/2026 | Wilma Martínez Ramírez | Validación con la UAT, `VAL-01`–`VAL-25`, exclusión de cancelación (`VAL-20`). |
| v0.7 | 07/12/2026 | Wilma Martínez Ramírez | Migración a LaTeX y primera revisión post-validación. |
| v1.0 | 11/12/2026 | Wilma Martínez Ramírez | Reestructuración formal, integración normativa, consolidación de asuntos abiertos y depuración editorial. |

---

## 10. Fuentes principales

- `DOC-01`: Convención sobre los Derechos de las Personas con Discapacidad (ONU, 2006), arts. 1–2.
- `DOC-11`: Ley General de Protección de Datos Personales en Posesión de Sujetos Obligados, con reforma de 2025.
- `DOC-31`: Reglamento de la UV para la Inclusión de Personas con Discapacidad.
- `DOC-32`: Reglamento Interno de la Facultad de Estadística e Informática.
- `DOC-45`: Acuerdos CTAIE sobre escolaridad y permanencia.
- `DOC-46`: Protocolo para Garantizar y Promover el Ingreso, Permanencia y Egreso del Alumnado con Discapacidad.
- `DOC-47`: Guía de uso de las Unidades de Accesibilidad Tecnológica.
- `DOC-51`: Tesina de la FEI sobre ajustes razonables curriculares (2023), usada como referencia conceptual y de contraste.
- `SIS-01` a `SIS-04`: portales institucionales de UAT, lenguaje incluyente, CENDHIU y apoyos estudiantiles.
- `MARCO`: Wiegers & Beatty (2013) y Wiegers & Hokanson (2023).

> Nota de alcance: `DOC-51` es una propuesta académica de 2023, no una norma ni evidencia de los interesados. Sus conceptos DUA, PIAR y DIAC se citan como vocabulario; sus formatos obligatorios de certificación o diagnóstico se descartan por contradecir la política de privacidad y el criterio de no exigir documentación clínica para iniciar una solicitud.

> Nota sobre `DOC-01`: el archivo del expediente corresponde a la **Convención sobre los Derechos de las Personas con Discapacidad (ONU, 2006)**, no a la Ley General para la Inclusión de las Personas con Discapacidad. Las definiciones de persona con discapacidad y ajustes razonables se citan de sus artículos 1 y 2. Si el curso requiere la Ley General como fuente separada, debe incorporarse con su propia clave documental.

---

## 11. Estado de entrega

- Documento: `DRN/DRN_Equipo12.tex` (archivo único autocontenido).
- Versión: `v1.0 — Candidata a línea base`.
- Fecha de emisión: 11 de diciembre de 2026.
- Estado: entrega final académica sujeta a ratificación por el patrocinador institucional (`AA-01`).
- Verificación LaTeX: sin desbordamientos horizontales (`overfull`) en las tablas; referencias cruzadas resueltas en la segunda pasada; figuras conservadas como marcadores de posición.
