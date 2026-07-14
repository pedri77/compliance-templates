# Guía ENS aplicado a sistemas de inteligencia artificial

**Versión:** 1.0 | **Fecha:** ___/___/______
**Organización:** _______________________________________________
**Responsable de seguridad:** ___________________________________
**Nivel ENS del sistema:** [ ] Bajo [ ] Medio [ ] Alto

> Guía de controles del Esquema Nacional de Seguridad (RD 311/2022) aplicados específicamente a sistemas de inteligencia artificial. Incluye mapeo de medidas ENS a riesgos IA y controles adicionales necesarios.

---

## 1. Categorización del sistema IA en el ENS

### Evaluación por dimensiones de seguridad

| Dimensión | Nivel asignado | Justificación |
|-----------|---------------|---------------|
| **Confidencialidad** | [ ] Bajo [ ] Medio [ ] Alto | |
| **Integridad** | [ ] Bajo [ ] Medio [ ] Alto | |
| **Disponibilidad** | [ ] Bajo [ ] Medio [ ] Alto | |
| **Autenticidad** | [ ] Bajo [ ] Medio [ ] Alto | |
| **Trazabilidad** | [ ] Bajo [ ] Medio [ ] Alto | |

**Nivel global del sistema:** [ ] Bajo [ ] Medio [ ] Alto
(El máximo de todas las dimensiones)

**Responsable de la categorización:** _____________________________
**Fecha de aprobación:** ___/___/______

---

## 2. Marco organizativo (org)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **org.1** Política de seguridad | Incluir la política de uso de IA: sistemas permitidos, datos que pueden procesarse, restricciones de soberanía | B/M/A |
| - [ ] | **org.2** Normativa de seguridad | Normas de uso de LLMs, prohibición de enviar datos sensibles a APIs externas, reglas de prompting | B/M/A |
| - [ ] | **org.3** Procedimientos de seguridad | Procedimientos de despliegue seguro de modelos, actualización, rollback, respuesta a incidentes IA | B/M/A |
| - [ ] | **org.4** Proceso de autorización | Autorización formal para desplegar cada sistema IA en producción | B/M/A |

---

## 3. Marco operacional (op)

### 3.1 Planificación (op.pl)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **op.pl.1** Análisis de riesgos | Incluir riesgos específicos de IA: alucinaciones, prompt injection, data poisoning, sesgo, model drift | B/M/A |
| - [ ] | **op.pl.2** Arquitectura de seguridad | Documentar la arquitectura del pipeline IA: inferencia, RAG, vector store, agentes, herramientas | B/M/A |
| - [ ] | **op.pl.3** Adquisición de nuevos componentes | Evaluación de seguridad antes de incorporar nuevos modelos, plugins o datasets | M/A |
| - [ ] | **op.pl.4** Dimensionamiento | Capacidad de infraestructura para inferencia: GPU, VRAM, almacenamiento de vectores | M/A |
| - [ ] | **op.pl.5** Componentes certificados | Verificar certificaciones de proveedores de modelos y plataformas IA | A |

### 3.2 Control de acceso (op.acc)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **op.acc.1** Identificación | Identificación única de cada usuario y agente que accede al sistema IA | B/M/A |
| - [ ] | **op.acc.2** Requisitos de acceso | Perfiles de acceso al sistema IA: administrador, usuario, auditor, agente autónomo | B/M/A |
| - [ ] | **op.acc.3** Segregación de funciones | Separar roles de desarrollo, despliegue y operación del modelo | M/A |
| - [ ] | **op.acc.4** Proceso de gestión de derechos | Proceso de alta/baja de acceso al sistema IA, revisión periódica | M/A |
| - [ ] | **op.acc.5** Mecanismo de autenticación | MFA para acceso al endpoint de inferencia y panel de administración | M/A |
| - [ ] | **op.acc.6** Acceso local | Control de acceso físico a servidores de inferencia (GPU servers) | M/A |
| - [ ] | **op.acc.7** Acceso remoto | VPN o Tailscale para acceso remoto a la infraestructura IA | M/A |

### 3.3 Explotación (op.exp)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **op.exp.1** Inventario de activos | Inventario de modelos, datasets, vector stores, pipelines de entrenamiento | B/M/A |
| - [ ] | **op.exp.2** Configuración de seguridad | Configuración segura del endpoint de inferencia: rate limiting, timeouts, max tokens | B/M/A |
| - [ ] | **op.exp.3** Gestión de la configuración | Versionado de modelos, prompts y configuraciones (docs/prompts/ con vX.Y) | B/M/A |
| - [ ] | **op.exp.4** Mantenimiento | Plan de actualización de modelos, parcheado de dependencias del pipeline IA | B/M/A |
| - [ ] | **op.exp.6** Protección frente a código dañino | Filtros de prompt injection, sanitización de salidas, sandbox para ejecución de código generado | B/M/A |
| - [ ] | **op.exp.7** Gestión de incidentes | Procedimiento específico para incidentes IA: comportamiento anómalo del modelo, fuga de datos, ataques adversariales | B/M/A |
| - [ ] | **op.exp.8** Registro de la actividad | Logs de todas las interacciones con el modelo: prompts, respuestas, tool calls, decisiones | M/A |
| - [ ] | **op.exp.9** Registro de la gestión de incidentes | Registro de incidentes IA con análisis de causa raíz y lecciones aprendidas | M/A |
| - [ ] | **op.exp.10** Protección de los registros | Integridad de logs de auditoría del sistema IA (inmutabilidad, firma) | A |

### 3.4 Monitorización (op.mon)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **op.mon.1** Detección de intrusión | Detección de ataques adversariales, intentos de extracción del modelo, prompt injection masivo | M/A |
| - [ ] | **op.mon.2** Sistema de métricas | Métricas de rendimiento del modelo: latencia, tokens, precisión, tasa de alucinaciones | M/A |
| - [ ] | **op.mon.3** Vigilancia | Monitorización continua del comportamiento del sistema IA (anomalías, drift) | A |

### 3.5 Servicios externos (op.ext)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **op.ext.1** Contratación y ANS | Contratos con proveedores de modelos, APIs de IA, servicios de embeddings: incluir cláusulas de soberanía | B/M/A |
| - [ ] | **op.ext.2** Gestión diaria | Monitorización del rendimiento de APIs de IA externas (si se usan para datos no sensibles) | M/A |

### 3.6 Continuidad del servicio (op.cont)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **op.cont.1** Análisis de impacto | Impacto de la indisponibilidad del sistema IA en los procesos de negocio | M/A |
| - [ ] | **op.cont.2** Plan de continuidad | Procedimiento de fallback si el sistema IA no está disponible (degradación graceful) | M/A |
| - [ ] | **op.cont.3** Pruebas periódicas | Pruebas de continuidad del sistema IA: failover de GPU, rollback de modelo | A |

---

## 4. Medidas de protección (mp)

### 4.1 Protección de la información (mp.info)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **mp.info.1** Datos de carácter personal | EIPD para el sistema IA, base jurídica documentada, derechos RGPD operativos | B/M/A |
| - [ ] | **mp.info.2** Calificación de la información | Clasificación de datos accesibles por el LLM: públicos, internos, confidenciales, secretos | B/M/A |
| - [ ] | **mp.info.3** Cifrado | Cifrado de datos en tránsito (TLS 1.3) y en reposo (AES-256) para datos procesados por el sistema IA | M/A |
| - [ ] | **mp.info.4** Firma electrónica | Firma de artefactos del modelo (checksums, GPG) para garantizar integridad | A |
| - [ ] | **mp.info.5** Limpieza de documentos | Eliminación de metadatos sensibles en documentos procesados por RAG | M/A |
| - [ ] | **mp.info.6** Copias de seguridad | Backups de modelos, configuraciones, vector stores y datos de fine-tuning | B/M/A |

### 4.2 Protección de los servicios (mp.s)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **mp.s.1** Protección del correo electrónico | Si el sistema IA procesa emails: sanitización antes de enviar al modelo | B/M/A |
| - [ ] | **mp.s.2** Protección de servicios web | Protección del endpoint de inferencia: WAF, rate limiting, validación de entradas | B/M/A |

### 4.3 Protección del software (mp.sw)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **mp.sw.1** Desarrollo | Desarrollo seguro del pipeline IA: revisión de código, testing, eval datasets | B/M/A |
| - [ ] | **mp.sw.2** Aceptación y puesta en servicio | Evaluación del modelo contra eval datasets antes de despliegue en producción | M/A |

### 4.4 Protección de las comunicaciones (mp.com)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **mp.com.1** Perímetro seguro | Endpoint de inferencia dentro de red segura, no expuesto directamente | B/M/A |
| - [ ] | **mp.com.2** Protección de la confidencialidad | mTLS entre componentes del pipeline IA (backend, inferencia, vector store) | M/A |
| - [ ] | **mp.com.3** Protección de la integridad | Verificación de integridad de datos transmitidos entre componentes IA | M/A |

### 4.5 Personal (mp.per)

| Estado | Medida ENS | Aplicación específica a IA | Nivel |
|--------|-----------|---------------------------|-------|
| - [ ] | **mp.per.3** Concienciación | Formación del personal sobre riesgos específicos de IA: alucinaciones, prompt injection, sobredependencia | B/M/A |
| - [ ] | **mp.per.4** Formación | Formación específica para el equipo que opera el sistema IA | M/A |

---

## 5. Resumen de cumplimiento

| Marco | Medidas aplicables | Implementadas | Pendientes | % |
|-------|-------------------|---------------|------------|---|
| Organizativo (org) | 4 | | | |
| Operacional (op) | 22 | | | |
| Protección (mp) | 14 | | | |
| **TOTAL** | **40** | | | |

---

## 6. Plan de remediación

| Prioridad | Medida | Acción requerida | Responsable | Fecha objetivo |
|-----------|--------|-----------------|-------------|----------------|
| P0 (crítica) | | | | |
| P0 (crítica) | | | | |
| P1 (alta) | | | | |
| P1 (alta) | | | | |
| P2 (media) | | | | |

---

## Historial de revisiones

| Fecha | Versión | Autor | Cambios |
|-------|---------|-------|---------|
| | 1.0 | | Versión inicial |

---

**Fuente:** Libro "IA Segura: AI Act + ENS + OWASP" (David Moya García, IAcademy Press)
**Referencia:** ENS (RD 311/2022), Guías CCN-STIC 803/804, AI Act (Reg. 2024/1689)
**Licencia:** CC BY-SA 4.0
