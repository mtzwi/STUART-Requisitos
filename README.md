# STUART-Requisitos
# STUART — Ingeniería de Requisitos

**Sistema de Trazabilidad Universitaria de Ajustes Razonables y Tecnológicos**  
*Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares*

![Versión](https://img.shields.io/badge/Versi%C3%B3n-v1.0%20(L%C3%ADnea%20base%20parcial)-blue)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-Universidad%20Veracruzana%20(FEI)-006847)
![Equipo](https://img.shields.io/badge/Equipo-Equipo%2012-informational)

---

## Descripción del proyecto

Este repositorio concentra los artefactos de ingeniería de requisitos, modelos UML/conceptuales, evidencias y documentación técnica correspondientes a **STUART**, desarrollado por el **Equipo 12** de la **Facultad de Estadística e Informática (FEI)** de la **Universidad Veracruzana**.

El sistema está orientado a brindar soporte operativo y documental a las solicitudes de apoyo gestionadas con la **Unidad de Accesibilidad Tecnológica (UAT)** dentro del ámbito institucional de la Universidad Veracruzana, diferenciando entre:

- **Solicitudes de Material o Servicio Técnico:** atenciones discretas y finitas (impresión Braille, modelos 3D, adaptación de documentos, revisión de accesibilidad o asesoría técnica).
- **Solicitudes de Ajuste Razonable Curricular:** seguimiento longitudinal del caso académico a lo largo de la trayectoria del estudiante entre períodos, experiencias educativas y docentes.

> **Nota de alcance institucional (`RN-01`):** STUART documenta actuaciones y evalúa factibilidad operativa; **no** aprueba, rechaza ni modifica ajustes razonables curriculares ni sustituye a las instancias competentes (Dirección, H. Consejo Técnico, Tutoría, Enlace PUEI, CENDHIU o DGAE). Asimismo, no exige certificados médicos, credenciales de discapacidad ni formatos DIAC/PIAR (`SUP-02`, `RS-00-18`), y excluye envíos automáticos e integraciones con sistemas externos en la versión `v1.0` (`AA-09`).

---

## Estructura del repositorio

```text
STUART-Requisitos/
├── Documentos/           # Documentación fuente, código LaTeX y materiales de trabajo
├── Evidencias/           # Registros de entrevistas, validación con la UAT y referencias normativas
├── Logs y código/        # Bitácoras de trabajo, scripts y recursos auxiliares
├── Modelos/              # Archivo de Enterprise Architect (.eap) y diagramas exportados
├── DRN_Equipo12.pdf      # Documento de Requisitos del Negocio (v1.0)
├── DRU_Equipo12.pdf      # Documento de Requisitos de Usuario (v1.0)
├── DRS_Equipo12.pdf      # Documento de Requisitos de Software (v1.0)
└── README.md             # Documentación principal del repositorio
```

---

## Entregables principales (v1.0 — Línea base parcial)

**Fecha de emisión:** 15 de diciembre de 2026

| Documento | Archivo | Contenido principal |
| :--- | :--- | :--- |
| **DRN** — Requisitos del Negocio | [`DRN_Equipo12.pdf`](./DRN_Equipo12.pdf) | Antecedentes, análisis causa-efecto, objetivos (`OB-01` a `OB-03`), métricas (`M-01` a `M-03`), visión, riesgos, alcance (`AL-01` a `AL-05`), exclusiones, interesados, ecosistema y asuntos abiertos (`AA-01` a `AA-14`). |
| **DRU** — Requisitos de Usuario | [`DRU_Equipo12.pdf`](./DRU_Equipo12.pdf) | Interesados y actores (`AC-01` a `AC-04`), necesidades (`NU-01` a `NU-09`), requisitos de usuario (`RU-01` a `RU-16`), 15 casos de uso en 3 paquetes (`CU-01` a `CU-15`), modelo de eventos (`EV-01` a `EV-16`), catálogo de estados (`EST`, `RF`, `RR`), diccionario de interacción (`DI-01` a `DI-14`), reglas de negocio (`RN-01` a `RN-12`) y necesidades de calidad (`QC-01` a `QC-04`). |
| **DRS** — Requisitos de Software | [`DRS_Equipo12.pdf`](./DRS_Equipo12.pdf) | Requisitos funcionales por caso de uso (`RS-01-11` a `RS-15-12`) y transversales (`RS-00-11` a `RS-00-19`) con criterios de aceptación *Dado-Cuando-Entonces*, modelo conceptual, diccionario de datos lógico (`DD-01` a `DD-50`), matriz CRUD, interfaces externas, requisitos de calidad en Planguage (`RQ-01-01` a `RQ-04-01`), prototipo de baja fidelidad (11 pantallas) con guion de evaluación (`G-01` a `G-08`) y matriz de trazabilidad bidireccional. |
| **Modelos** — Enterprise Architect | `Modelos/` | Proyecto `.eap` (`RS_E12_EA_1.0.eap`) con los modelos de objetivos de negocio, árbol de características, contexto, ecosistema, casos de uso (`PK-01` a `PK-03`), transición de estados y modelo conceptual del dominio. |

---

## Objetivos del negocio y alcance

### Objetivos aprobados (Línea base)

- **OB-01 (`M-01`):** Incrementar la proporción de casos de apoyo con continuidad documentada cuando cambie el período, el docente o la entidad académica.
- **OB-02 (`M-02`):** Incrementar la proporción de casos de comunicación oportuna con los solicitantes y docentes, limitando la información comunicada a la necesaria para la atención de apoyos.
- **OB-03 (`M-03`):** Incrementar la proporción de apoyos que cuentan con retroalimentación documentada de la persona beneficiaria.

### Capacidades del alcance (`AL-01` a `AL-05`)

| ID | Capacidad | Estado en v1.0 |
| :--- | :--- | :--- |
| **AL-01** | Consulta autorizada del estado y los antecedentes documentados de una solicitud o apoyo. | Propuesta |
| **AL-02** | Registro de la revisión del apoyo y de la retroalimentación de la persona beneficiaria sobre su utilidad. | Validado (valoración del alumno) |
| **AL-03** | Registro y consulta autorizada de las comunicaciones pertinentes relacionadas con las solicitudes de apoyo. | Validado (registro, sin envío automático) |
| **AL-04** | Registro de acuerdos y actuaciones de seguimiento para favorecer la continuidad ante cambios de período, experiencia educativa o docente. | Propuesta |
| **AL-05** | Registro de solicitudes de apoyo y documentación de su evaluación de factibilidad operativa. | Validado en factibilidad técnica; registro candidato |

---

## Actores del sistema

| ID | Actor | Rol en el sistema |
| :--- | :--- | :--- |
| **AC-01** | `ESTUDIANTE` | Presenta solicitudes propias, consulta el estado y comunicaciones autorizadas, y registra retroalimentación sobre los apoyos recibidos como persona beneficiaria. |
| **AC-02** | `ENCARGADO_UAT` | Gestiona operativamente las solicitudes, registra solicitudes presenciales a nombre del estudiante (sin adquirir titularidad), asigna responsables, evalúa factibilidad operativa, registra y rectifica seguimiento, documenta comunicaciones y registra conclusiones de atención puntual. |
| **AC-03** | `DOCENTE` | Solicita apoyos didácticos generales o individuales (asociando al estudiante y acreditando su permiso), consulta estado y comunicaciones pertinentes, y participa en la retroalimentación conforme a sus permisos. |
| **AC-04** | `SERVICIO_SOCIAL` | Colabora en tareas delegadas por la UAT con permisos restringidos de inserción complementaria, seguimiento, documentación de comunicaciones y consulta. No registra nuevas solicitudes ni dictamina factibilidad. |

---

## Arquitectura de casos de uso

El modelo de casos de uso se organiza en tres paquetes (`PK-01` a `PK-03`):

### `PK-01` — Gestión de solicitudes de apoyo
- **CU-01:** Solicitar apoyo *(Regla docente corregida; alta candidata)*
- **CU-02:** Desistir de una solicitud de apoyo *(Con desacuerdo — pospuesto, fuera de v1.0)*
- **CU-03:** Corregir o complementar solicitud *(Candidato)*
- **CU-04:** Consultar estado de solicitud *(Candidato)*
- **CU-05:** Asignar responsable de solicitud *(Candidato)*
- **CU-06:** Evaluar factibilidad operativa de solicitud *(Validado — Línea Base)*
- **CU-07:** Consultar estado y responsables de una solicitud *(Candidato)*

### `PK-02` — Seguimiento y expediente de atención
- **CU-08:** Registrar actuación de seguimiento *(Candidato; incluye flujo 8.1 de entrega de apoyo)*
- **CU-09:** Rectificar actuación de seguimiento *(Validado — Línea Base: nota aclaratoria sin sobrescritura)*
- **CU-10:** Consultar expediente *(Candidato)*
- **CU-11:** Registrar conclusión de atención puntual *(Candidato; sin cierre irreversible)*

### `PK-03` — Comunicación y retroalimentación sobre apoyos
- **CU-12:** Documentar comunicación sobre una solicitud *(Validado — Línea Base: constancias, sin envío)*
- **CU-13:** Consultar comunicaciones de una solicitud *(Validado — Línea Base)*
- **CU-14:** Registrar retroalimentación sobre un apoyo *(Validado — Línea Base: valoración del alumno)*
- **CU-15:** Consultar retroalimentación sobre apoyos *(Candidato)*

---

## Calidad, prototipo y asuntos abiertos

- **Atributos de calidad:** Usabilidad y accesibilidad con soporte a tecnologías de asistencia (`RQ-01-01`, `RQ-01-02`, `RQ-02-01`, `RQ-02-02`) y control de acceso y privacidad de datos personales (`RQ-04-01`), especificados mediante una adaptación de *Planguage*.
- **Prototipo de baja fidelidad:** El DRS incorpora 11 pantallas navegables (`P1` a `P6`) junto con su guion de evaluación (`G-01` a `G-08`) para validación con personas usuarias representativas.
- **Gestión de asuntos abiertos:** Las decisiones institucionales, de permisos, catálogos y umbrales pendientes se mantienen trazadas en los tres documentos mediante el catálogo maestro `AA-01` a `AA-14`.

---

## Marco metodológico y referencias

- Wiegers, K., & Beatty, J. (2013). *Software Requirements* (3.ª ed.). Microsoft Press.
- Wiegers, K., & Hokanson, C. (2023). *Software Requirements Essentials*.
- Marco normativo de la Universidad Veracruzana (Reglamento para la Inclusión de Personas con Discapacidad, Protocolo de Ingreso, Permanencia y Egreso 2024, Guía de uso de la UAT y Ley General de Protección de Datos Personales en Posesión de Sujetos Obligados).

---

## Integrantes — Equipo 12

- **Wilma Martínez Ramírez**
- **Santiago Navarro Pulido**
- **Mitul Rebolledo Gallardo**

*Universidad Veracruzana — Facultad de Estadística e Informática (FEI) · Diciembre 2026*
