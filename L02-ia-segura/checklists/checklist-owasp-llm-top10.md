# Checklist OWASP LLM Top 10: controles por riesgo

**Versión:** 1.0 | **Fecha:** ___/___/______
**Organización:** _______________________________________________
**Responsable de cumplimentación:** _____________________________
**Cargo:** _____________________________________________________

> Checklist basado en OWASP Top 10 for LLM Applications (2025) con controles específicos para cada riesgo. Referencia cruzada con AI Act (Reglamento 2024/1689) y ENS (RD 311/2022).

---

## Instrucciones de uso

1. Revisar cada riesgo OWASP y marcar los controles implementados.
2. Para cada control no implementado, asignar responsable y fecha objetivo.
3. Documentar evidencias en la columna correspondiente.
4. Revisar trimestralmente o tras cada cambio significativo en sistemas IA.

---

## LLM01: Prompt Injection

Inyección de instrucciones maliciosas que manipulan el comportamiento del modelo.

| Estado | Control | Responsable | Fecha objetivo | Evidencia |
|--------|---------|-------------|----------------|-----------|
| - [ ] | Implementar validación y sanitización de todas las entradas de usuario antes de enviarlas al LLM | | | |
| - [ ] | Definir un system prompt robusto con instrucciones claras de comportamiento y límites | | | |
| - [ ] | Aplicar filtros de salida que detecten respuestas que violen las políticas definidas | | | |
| - [ ] | Limitar los privilegios del LLM sobre sistemas backend (principio de mínimo privilegio) | | | |
| - [ ] | Implementar detección de patrones de prompt injection conocidos (jailbreak, DAN, etc.) | | | |
| - [ ] | Separar datos de usuario de instrucciones del sistema en la arquitectura del prompt | | | |
| - [ ] | Registrar y monitorizar intentos de inyección para análisis posterior | | | |

**Referencia AI Act:** Art. 15 (robustez y ciberseguridad de sistemas de alto riesgo)
**Referencia ENS:** op.exp.6 (protección frente a código dañino)

---

## LLM02: Insecure Output Handling

Manejo inseguro de las salidas del modelo que pueden derivar en XSS, SSRF o ejecución de código.

| Estado | Control | Responsable | Fecha objetivo | Evidencia |
|--------|---------|-------------|----------------|-----------|
| - [ ] | Tratar toda salida del LLM como no confiable (zero trust) | | | |
| - [ ] | Sanitizar salidas antes de renderizar en frontend (prevención XSS) | | | |
| - [ ] | Validar y escapar salidas antes de usarlas en queries a bases de datos (prevención SQLi) | | | |
| - [ ] | No ejecutar código generado por el LLM sin revisión humana o sandbox | | | |
| - [ ] | Implementar Content Security Policy (CSP) en aplicaciones que muestren salidas de LLM | | | |
| - [ ] | Limitar el formato de salida del LLM (JSON schema, plantillas predefinidas) | | | |

**Referencia AI Act:** Art. 15.4 (resiliencia frente a manipulación por terceros)
**Referencia ENS:** mp.sw.1 (desarrollo de aplicaciones seguras)

---

## LLM03: Training Data Poisoning

Manipulación de datos de entrenamiento para introducir sesgos, backdoors o comportamientos maliciosos.

| Estado | Control | Responsable | Fecha objetivo | Evidencia |
|--------|---------|-------------|----------------|-----------|
| - [ ] | Verificar la procedencia y calidad de los datasets de entrenamiento y fine-tuning | | | |
| - [ ] | Implementar controles de integridad sobre los datos de entrenamiento (hashes, firmas) | | | |
| - [ ] | Aplicar técnicas de detección de datos anómalos o envenenados en el dataset | | | |
| - [ ] | Documentar la cadena de custodia de los datos de entrenamiento | | | |
| - [ ] | Evaluar sesgo en los datos de entrenamiento con métricas cuantitativas | | | |
| - [ ] | Realizar auditorías periódicas de los datos utilizados en RAG (Retrieval Augmented Generation) | | | |

**Referencia AI Act:** Art. 10 (gobernanza de datos para sistemas de alto riesgo)
**Referencia ENS:** mp.info.1 (calificación de la información)

---

## LLM04: Model Denial of Service

Ataques que consumen recursos excesivos del modelo causando degradación o interrupción del servicio.

| Estado | Control | Responsable | Fecha objetivo | Evidencia |
|--------|---------|-------------|----------------|-----------|
| - [ ] | Implementar rate limiting por usuario, sesión e IP | | | |
| - [ ] | Establecer límites máximos de tokens de entrada y salida por petición | | | |
| - [ ] | Configurar timeouts para las peticiones al LLM | | | |
| - [ ] | Monitorizar el consumo de recursos (GPU, memoria, CPU) en tiempo real | | | |
| - [ ] | Implementar circuit breakers para proteger servicios downstream | | | |
| - [ ] | Definir políticas de escalado automático con límites de coste | | | |

**Referencia ENS:** op.exp.3 (gestión de la configuración)

---

## LLM05: Supply Chain Vulnerabilities

Vulnerabilidades en dependencias, modelos preentrenados, plugins y componentes de terceros.

| Estado | Control | Responsable | Fecha objetivo | Evidencia |
|--------|---------|-------------|----------------|-----------|
| - [ ] | Mantener inventario de todos los modelos, bibliotecas y plugins utilizados | | | |
| - [ ] | Verificar la integridad de los modelos descargados (checksums, firmas GPG) | | | |
| - [ ] | Evaluar la seguridad de plugins y extensiones antes de integrarlos | | | |
| - [ ] | Monitorizar vulnerabilidades conocidas en dependencias (CVEs, advisories) | | | |
| - [ ] | Usar solo fuentes confiables para descargar modelos (Hugging Face verificado, proveedores oficiales) | | | |
| - [ ] | Implementar SBOM (Software Bill of Materials) que incluya componentes de IA | | | |

**Referencia AI Act:** Art. 15.3 (ciberseguridad adecuada)
**Referencia ENS:** op.ext.1 (contratación y acuerdos de nivel de servicio)

---

## LLM06: Sensitive Information Disclosure

Filtración de datos sensibles, PII, secretos o propiedad intelectual a través de las respuestas del modelo.

| Estado | Control | Responsable | Fecha objetivo | Evidencia |
|--------|---------|-------------|----------------|-----------|
| - [ ] | Implementar filtros de salida que detecten y redacten PII, credenciales y datos sensibles | | | |
| - [ ] | No incluir datos sensibles reales en prompts de sistema ni en datos de entrenamiento | | | |
| - [ ] | Clasificar la información accesible por el LLM según niveles de confidencialidad | | | |
| - [ ] | Aplicar técnicas de anonimización o seudonimización antes de enviar datos al modelo | | | |
| - [ ] | Implementar controles de acceso sobre qué datos puede consultar el LLM vía RAG | | | |
| - [ ] | Auditar periódicamente las respuestas del modelo en busca de fugas de información | | | |

**Referencia AI Act:** Art. 10.5 (protección de datos en datasets)
**Referencia RGPD:** Art. 25 (protección de datos desde el diseño)
**Referencia ENS:** mp.info.2 (datos de carácter personal)

---

## LLM07: Insecure Plugin Design

Plugins o herramientas del LLM con permisos excesivos, sin validación de entrada o sin control de acceso.

| Estado | Control | Responsable | Fecha objetivo | Evidencia |
|--------|---------|-------------|----------------|-----------|
| - [ ] | Aplicar principio de mínimo privilegio a cada plugin/herramienta del agente | | | |
| - [ ] | Validar y sanitizar todas las entradas que reciben los plugins desde el LLM | | | |
| - [ ] | Implementar autenticación y autorización en cada endpoint expuesto a plugins | | | |
| - [ ] | Documentar las capacidades y permisos de cada plugin (risk_level, requires_hitl) | | | |
| - [ ] | Registrar todas las invocaciones de plugins con parámetros y resultados | | | |
| - [ ] | Requerir aprobación humana (HITL) para acciones destructivas o irreversibles | | | |

**Referencia AI Act:** Art. 14 (supervisión humana)
**Referencia ENS:** op.acc.2 (requisitos de acceso)

---

## LLM08: Excessive Agency

El LLM tiene capacidad de ejecutar acciones con impacto real sin supervisión humana adecuada.

| Estado | Control | Responsable | Fecha objetivo | Evidencia |
|--------|---------|-------------|----------------|-----------|
| - [ ] | Limitar las acciones que el LLM puede ejecutar autónomamente | | | |
| - [ ] | Implementar checkpoints HITL para acciones de alto impacto | | | |
| - [ ] | Definir y documentar el scope de cada agente (qué puede y qué no puede hacer) | | | |
| - [ ] | Implementar sistema de confirmación para acciones irreversibles | | | |
| - [ ] | Establecer circuit breakers con max_retries y fallback definidos | | | |
| - [ ] | Monitorizar y alertar sobre comportamientos fuera del scope definido | | | |

**Referencia AI Act:** Art. 14 (supervisión humana efectiva, capacidad de ignorar/revertir decisiones)
**Referencia ENS:** op.exp.8 (registro de la actividad de los usuarios)

---

## LLM09: Overreliance

Dependencia excesiva de las salidas del LLM sin verificación humana, que lleva a decisiones incorrectas.

| Estado | Control | Responsable | Fecha objetivo | Evidencia |
|--------|---------|-------------|----------------|-----------|
| - [ ] | Formar a los usuarios sobre las limitaciones del LLM (alucinaciones, sesgos) | | | |
| - [ ] | Implementar indicadores de confianza (confidence score) en las respuestas del modelo | | | |
| - [ ] | Requerir verificación humana para decisiones con impacto legal o financiero | | | |
| - [ ] | Incluir disclaimers visibles en interfaces que usen IA generativa | | | |
| - [ ] | Establecer procesos de validación cruzada para outputs críticos del LLM | | | |
| - [ ] | Documentar los casos de uso donde el LLM NO debe usarse como fuente única de decisión | | | |

**Referencia AI Act:** Art. 13 (transparencia e información al usuario), Art. 14 (supervisión humana)
**Referencia ENS:** mp.per.4 (formación)

---

## LLM10: Model Theft

Robo o extracción no autorizada del modelo, sus pesos, arquitectura o datos de entrenamiento.

| Estado | Control | Responsable | Fecha objetivo | Evidencia |
|--------|---------|-------------|----------------|-----------|
| - [ ] | Implementar controles de acceso al modelo y sus artefactos (pesos, configuración) | | | |
| - [ ] | Monitorizar patrones de uso anómalos que indiquen extracción del modelo (model extraction attacks) | | | |
| - [ ] | Limitar el número de queries por usuario para dificultar la destilación del modelo | | | |
| - [ ] | Cifrar los pesos del modelo en reposo y en tránsito | | | |
| - [ ] | Implementar watermarking en las salidas del modelo cuando sea viable | | | |
| - [ ] | Controlar el acceso físico y lógico a la infraestructura de inferencia | | | |

**Referencia AI Act:** Art. 15.5 (protección frente a accesos no autorizados)
**Referencia ENS:** mp.info.4 (cifrado de la información), mp.com.2 (protección de la confidencialidad)

---

## Resumen de estado

| Riesgo OWASP | Controles totales | Implementados | Pendientes | % Cumplimiento |
|--------------|-------------------|---------------|------------|----------------|
| LLM01: Prompt Injection | 7 | | | |
| LLM02: Insecure Output Handling | 6 | | | |
| LLM03: Training Data Poisoning | 6 | | | |
| LLM04: Model Denial of Service | 6 | | | |
| LLM05: Supply Chain Vulnerabilities | 6 | | | |
| LLM06: Sensitive Information Disclosure | 6 | | | |
| LLM07: Insecure Plugin Design | 6 | | | |
| LLM08: Excessive Agency | 6 | | | |
| LLM09: Overreliance | 6 | | | |
| LLM10: Model Theft | 6 | | | |
| **TOTAL** | **61** | | | |

---

## Notas y observaciones

_Espacio para documentar decisiones, excepciones o contexto adicional:_

---

## Historial de revisiones

| Fecha | Versión | Autor | Cambios |
|-------|---------|-------|---------|
| | 1.0 | | Versión inicial |

---

**Fuente:** Libro "IA Segura: AI Act + ENS + OWASP" (David Moya García, IAcademy Press)
**Referencia:** OWASP Top 10 for LLM Applications (2025), EU AI Act (Reg. 2024/1689), ENS (RD 311/2022)
**Licencia:** CC BY-SA 4.0
