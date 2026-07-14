# Checklist de requisitos para sistemas IA de alto riesgo (AI Act)

**Versión:** 1.0 | **Fecha:** ___/___/______
**Organización:** _______________________________________________
**Sistema IA:** _________________________________________________
**Rol:** [ ] Proveedor [ ] Implementador
**Responsable de compliance:** __________________________________

> Checklist completo de los requisitos obligatorios del Título III del AI Act (Arts. 8-27) para sistemas de IA clasificados como alto riesgo. Fecha de aplicación general: 2 de agosto de 2026.

---

## A. Requisitos del proveedor (Arts. 8-15)

### A1. Sistema de gestión de riesgos (Art. 9)

| Estado | Requisito | Evidencia | Responsable | Fecha |
|--------|-----------|-----------|-------------|-------|
| - [ ] | Proceso iterativo de gestión de riesgos a lo largo de todo el ciclo de vida | | | |
| - [ ] | Identificación y análisis de riesgos conocidos y razonablemente previsibles | | | |
| - [ ] | Estimación y evaluación de riesgos derivados del uso previsto y del uso indebido razonablemente previsible | | | |
| - [ ] | Medidas de gestión de riesgos adoptadas y documentadas | | | |
| - [ ] | Riesgo residual evaluado y considerado aceptable | | | |
| - [ ] | Pruebas realizadas para identificar las medidas de gestión de riesgos más apropiadas | | | |
| - [ ] | Riesgos evaluados considerando el impacto en menores (si aplica) | | | |

### A2. Gobernanza de datos (Art. 10)

| Estado | Requisito | Evidencia | Responsable | Fecha |
|--------|-----------|-----------|-------------|-------|
| - [ ] | Datasets de entrenamiento, validación y prueba cumplen criterios de calidad | | | |
| - [ ] | Representatividad de los datos verificada (geográfica, demográfica, contextual) | | | |
| - [ ] | Ausencia de errores verificada en la medida razonable | | | |
| - [ ] | Completitud de los datos evaluada | | | |
| - [ ] | Propiedades estadísticas adecuadas para el uso previsto | | | |
| - [ ] | Posibles sesgos identificados y mitigados | | | |
| - [ ] | Procedimientos de gobernanza de datos documentados | | | |

### A3. Documentación técnica (Art. 11, Anexo IV)

| Estado | Requisito | Evidencia | Responsable | Fecha |
|--------|-----------|-----------|-------------|-------|
| - [ ] | Descripción general del sistema: uso previsto, versión, relación con hardware/software | | | |
| - [ ] | Elementos del sistema: arquitectura, algoritmos, datos, proceso de entrenamiento | | | |
| - [ ] | Proceso de desarrollo documentado: metodología, diseño, decisiones | | | |
| - [ ] | Capacidades y limitaciones documentadas | | | |
| - [ ] | Sistema de gestión de riesgos documentado | | | |
| - [ ] | Cambios a lo largo del ciclo de vida documentados | | | |
| - [ ] | Métricas de rendimiento documentadas | | | |
| - [ ] | Documentación actualizada antes de la comercialización | | | |

### A4. Registro de eventos / trazabilidad (Art. 12)

| Estado | Requisito | Evidencia | Responsable | Fecha |
|--------|-----------|-----------|-------------|-------|
| - [ ] | Trazabilidad automática durante toda la vida útil del sistema | | | |
| - [ ] | Capacidad de identificar situaciones de riesgo | | | |
| - [ ] | Registros que faciliten la vigilancia post-comercialización | | | |
| - [ ] | Registros que permitan la investigación de incidentes | | | |
| - [ ] | Registros almacenados durante al menos 6 meses (Art. 26.5 para implementadores) | | | |

### A5. Transparencia e información al usuario (Art. 13)

| Estado | Requisito | Evidencia | Responsable | Fecha |
|--------|-----------|-----------|-------------|-------|
| - [ ] | Instrucciones de uso claras y accesibles | | | |
| - [ ] | Identidad y datos de contacto del proveedor incluidos | | | |
| - [ ] | Características, capacidades y limitaciones del sistema documentadas | | | |
| - [ ] | Rendimiento esperado documentado con métricas | | | |
| - [ ] | Limitaciones conocidas documentadas | | | |
| - [ ] | Medidas de supervisión humana descritas | | | |
| - [ ] | Vida útil esperada y especificaciones de mantenimiento | | | |

### A6. Supervisión humana (Art. 14)

| Estado | Requisito | Evidencia | Responsable | Fecha |
|--------|-----------|-----------|-------------|-------|
| - [ ] | Sistema diseñado para permitir supervisión humana efectiva | | | |
| - [ ] | Personas supervisoras comprenden capacidades y limitaciones del sistema | | | |
| - [ ] | Capacidad de detectar anomalías, disfunciones y rendimiento inesperado | | | |
| - [ ] | Capacidad de ignorar, anular o revertir decisiones del sistema | | | |
| - [ ] | Botón de parada o mecanismo de interrupción disponible | | | |
| - [ ] | Personas supervisoras con autoridad y recursos necesarios | | | |

### A7. Precisión, robustez y ciberseguridad (Art. 15)

| Estado | Requisito | Evidencia | Responsable | Fecha |
|--------|-----------|-----------|-------------|-------|
| - [ ] | Niveles de precisión documentados y declarados | | | |
| - [ ] | Robustez frente a errores, fallos e inconsistencias | | | |
| - [ ] | Resiliencia frente a intentos de manipulación por terceros no autorizados | | | |
| - [ ] | Medidas de ciberseguridad apropiadas implementadas | | | |
| - [ ] | Protección contra ataques adversariales (data poisoning, model evasion) | | | |
| - [ ] | Protección contra acceso no autorizado al modelo | | | |

---

## B. Obligaciones del implementador (Arts. 26-27)

### B1. Uso y operación (Art. 26)

| Estado | Obligación | Evidencia | Responsable | Fecha |
|--------|-----------|-----------|-------------|-------|
| - [ ] | Usar el sistema conforme a las instrucciones de uso del proveedor | | | |
| - [ ] | Asignar supervisión humana a personas competentes con autoridad y recursos | | | |
| - [ ] | Garantizar que los datos de entrada son pertinentes y representativos | | | |
| - [ ] | Monitorizar el funcionamiento del sistema | | | |
| - [ ] | Reportar al proveedor cualquier riesgo o incidente grave | | | |
| - [ ] | Conservar registros automáticos durante al menos 6 meses | | | |
| - [ ] | Informar a los representantes de los trabajadores (si se usa en el ámbito laboral) | | | |

### B2. Evaluación de impacto en derechos fundamentales (Art. 27)

| Estado | Obligación | Evidencia | Responsable | Fecha |
|--------|-----------|-----------|-------------|-------|
| - [ ] | Evaluación de impacto en derechos fundamentales realizada antes de poner en uso el sistema | | | |
| - [ ] | Descripción de los procesos donde se usará el sistema | | | |
| - [ ] | Período de uso y frecuencia previstos | | | |
| - [ ] | Categorías de personas y grupos afectados | | | |
| - [ ] | Riesgos específicos para los grupos identificados | | | |
| - [ ] | Medidas de supervisión humana definidas | | | |
| - [ ] | Medidas de corrección en caso de materialización de riesgos | | | |
| - [ ] | Evaluación comunicada a la autoridad competente (si requerido) | | | |

---

## C. Evaluación de conformidad y registro

| Estado | Obligación | Evidencia | Responsable | Fecha |
|--------|-----------|-----------|-------------|-------|
| - [ ] | Evaluación de conformidad realizada (Art. 43) | | | |
| - [ ] | Declaración UE de conformidad firmada (Art. 47) | | | |
| - [ ] | Marcado CE colocado (Art. 48), si aplica | | | |
| - [ ] | Sistema registrado en la base de datos de la UE (Art. 49) | | | |
| - [ ] | Plan de vigilancia post-comercialización establecido (Art. 72) | | | |

---

## Resumen de estado

| Sección | Requisitos | Cumplidos | Pendientes | % |
|---------|-----------|-----------|------------|---|
| A1. Gestión de riesgos | 7 | | | |
| A2. Gobernanza de datos | 7 | | | |
| A3. Documentación técnica | 8 | | | |
| A4. Trazabilidad | 5 | | | |
| A5. Transparencia | 7 | | | |
| A6. Supervisión humana | 6 | | | |
| A7. Precisión/robustez/ciber | 6 | | | |
| B1. Uso y operación | 7 | | | |
| B2. Evaluación derechos fund. | 8 | | | |
| C. Conformidad y registro | 5 | | | |
| **TOTAL** | **66** | | | |

---

## Historial de revisiones

| Fecha | Versión | Autor | Cambios |
|-------|---------|-------|---------|
| | 1.0 | | Versión inicial |

---

**Fuente:** Libro "AI Act para PYMEs" (David Moya García, IAcademy Press)
**Referencia:** EU AI Act (Reg. 2024/1689), Título III (Arts. 8-27), Anexo IV
**Licencia:** CC BY-SA 4.0
