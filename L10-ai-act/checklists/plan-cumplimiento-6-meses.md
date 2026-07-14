# Plan de cumplimiento AI Act en 6 meses

**Versión:** 1.0 | **Fecha de inicio:** ___/___/______
**Fecha objetivo (2 agosto 2026):** ___/___/______
**Organización:** _______________________________________________
**Responsable del plan:** _______________________________________
**Sponsor ejecutivo:** __________________________________________

> Plan de implementación en 6 meses para cumplir con los requisitos del EU AI Act (Reg. 2024/1689) antes de la fecha de aplicación general del 2 de agosto de 2026. Diseñado para PYMEs sin equipo legal dedicado.

---

## Mes 1: Inventario y clasificación

**Objetivo:** Saber qué sistemas de IA tienes y en qué nivel de riesgo están.

| Estado | Tarea | Responsable | Fecha límite | Resultado esperado |
|--------|-------|-------------|--------------|-------------------|
| - [ ] | Inventariar todos los sistemas que usan IA (incluir SaaS de terceros: CRM, chatbots, analytics, screening) | | Semana 1-2 | Lista completa de sistemas |
| - [ ] | Para cada sistema, determinar si cumple la definición de "sistema de IA" (Art. 3.1) | | Semana 2 | Clasificación SI/NO por sistema |
| - [ ] | Identificar el rol de la organización para cada sistema (proveedor, implementador) | | Semana 2 | Rol documentado por sistema |
| - [ ] | Aplicar el árbol de decisión de clasificación de riesgos (Arts. 5, 6, 50) | | Semana 3 | Nivel de riesgo por sistema |
| - [ ] | Verificar que ningún sistema encaja en prácticas prohibidas (Art. 5) | | Semana 3 | Confirmación o acción inmediata |
| - [ ] | Documentar la clasificación con justificación para cada sistema | | Semana 4 | Documento formal de clasificación |
| - [ ] | Presentar resultados a dirección | | Semana 4 | Aprobación de dirección |

**Entregables del Mes 1:**
- [ ] Inventario de sistemas IA
- [ ] Documento de clasificación de riesgos
- [ ] Acta de aprobación de dirección

---

## Mes 2: Gap analysis y planificación

**Objetivo:** Identificar qué falta para cumplir y priorizar las acciones.

| Estado | Tarea | Responsable | Fecha límite | Resultado esperado |
|--------|-------|-------------|--------------|-------------------|
| - [ ] | Para cada sistema de alto riesgo: comparar estado actual con requisitos Arts. 8-15 | | Semana 5-6 | Gaps identificados por sistema |
| - [ ] | Para sistemas con obligaciones de transparencia (Art. 50): evaluar cumplimiento actual | | Semana 5 | Gaps de transparencia |
| - [ ] | Evaluar la documentación técnica existente vs. Anexo IV | | Semana 6 | Lista de documentación faltante |
| - [ ] | Revisar contratos con proveedores de IA: responsabilidades AI Act | | Semana 6 | Contratos a actualizar |
| - [ ] | Estimar recursos necesarios: presupuesto, personal, herramientas | | Semana 7 | Presupuesto del plan |
| - [ ] | Priorizar acciones: P0 (bloquea cumplimiento), P1 (alto impacto), P2 (mejora) | | Semana 7 | Plan priorizado |
| - [ ] | Definir KPIs de cumplimiento y seguimiento | | Semana 8 | Dashboard de seguimiento |

**Entregables del Mes 2:**
- [ ] Informe de gap analysis
- [ ] Plan de acción priorizado con presupuesto
- [ ] KPIs de seguimiento

---

## Mes 3: Gobernanza y documentación

**Objetivo:** Establecer la gobernanza de IA y empezar la documentación obligatoria.

| Estado | Tarea | Responsable | Fecha límite | Resultado esperado |
|--------|-------|-------------|--------------|-------------------|
| - [ ] | Designar responsable de governance IA (puede ser existente: DPO, CISO, CTO) | | Semana 9 | Nombramiento formal |
| - [ ] | Redactar la política de uso de IA de la organización | | Semana 9-10 | Política aprobada |
| - [ ] | Crear el sistema de gestión de riesgos (Art. 9) para sistemas de alto riesgo | | Semana 10-11 | Documento de gestión de riesgos |
| - [ ] | Iniciar la documentación técnica (Art. 11, Anexo IV) para sistemas de alto riesgo | | Semana 11-12 | Documentación técnica borrador |
| - [ ] | Documentar las medidas de gobernanza de datos (Art. 10) | | Semana 12 | Procedimientos de datos documentados |
| - [ ] | Realizar EIPD/DPIA para sistemas que tratan datos personales (Art. 35 RGPD + Art. 27 AI Act) | | Semana 12 | EIPD completada |

**Entregables del Mes 3:**
- [ ] Política de uso de IA
- [ ] Sistema de gestión de riesgos documentado
- [ ] Documentación técnica borrador
- [ ] EIPD completada

---

## Mes 4: Implementación técnica

**Objetivo:** Implementar los controles técnicos necesarios.

| Estado | Tarea | Responsable | Fecha límite | Resultado esperado |
|--------|-------|-------------|--------------|-------------------|
| - [ ] | Implementar mecanismos de supervisión humana (Art. 14): HITL, override, kill switch | | Semana 13-14 | Supervisión humana operativa |
| - [ ] | Implementar trazabilidad y registro de eventos (Art. 12): logs de interacciones, decisiones, tool calls | | Semana 14 | Sistema de logging activo |
| - [ ] | Implementar obligaciones de transparencia (Art. 50): avisos en chatbots, etiquetado de contenido generado | | Semana 14-15 | Avisos visibles desplegados |
| - [ ] | Implementar medidas de ciberseguridad (Art. 15): protección adversarial, control de acceso al modelo | | Semana 15-16 | Controles de seguridad activos |
| - [ ] | Configurar retención de logs: mínimo 6 meses para implementadores (Art. 26.5) | | Semana 16 | Política de retención configurada |
| - [ ] | Actualizar contratos con proveedores de IA con cláusulas AI Act | | Semana 16 | Contratos actualizados |

**Entregables del Mes 4:**
- [ ] Supervisión humana operativa
- [ ] Sistema de logging y trazabilidad activo
- [ ] Avisos de transparencia desplegados
- [ ] Controles de ciberseguridad implementados

---

## Mes 5: Testing y formación

**Objetivo:** Verificar que todo funciona y formar al equipo.

| Estado | Tarea | Responsable | Fecha límite | Resultado esperado |
|--------|-------|-------------|--------------|-------------------|
| - [ ] | Realizar pruebas de los mecanismos de supervisión humana (override, kill switch) | | Semana 17-18 | Evidencias de pruebas |
| - [ ] | Verificar que los logs cumplen con los requisitos de trazabilidad | | Semana 18 | Informe de verificación |
| - [ ] | Evaluar la precisión y robustez del sistema (Art. 15) con métricas documentadas | | Semana 18-19 | Métricas de rendimiento |
| - [ ] | Formación en AI Act para la dirección (Art. 4: alfabetización en IA) | | Semana 19 | Registro de formación |
| - [ ] | Formación para el equipo que opera sistemas de IA | | Semana 19-20 | Registro de formación |
| - [ ] | Formación para personas asignadas a supervisión humana | | Semana 20 | Registro de formación |
| - [ ] | Simulacro de incidente IA (Art. 73: incidentes graves) | | Semana 20 | Informe de simulacro |

**Entregables del Mes 5:**
- [ ] Informes de pruebas
- [ ] Métricas de rendimiento documentadas
- [ ] Registros de formación
- [ ] Informe de simulacro de incidente

---

## Mes 6: Auditoría interna y cierre

**Objetivo:** Auditoría final, corregir gaps y formalizar el cumplimiento.

| Estado | Tarea | Responsable | Fecha límite | Resultado esperado |
|--------|-------|-------------|--------------|-------------------|
| - [ ] | Auditoría interna de cumplimiento AI Act: todos los requisitos aplicables | | Semana 21-22 | Informe de auditoría |
| - [ ] | Corregir no conformidades detectadas en la auditoría | | Semana 22-23 | No conformidades cerradas |
| - [ ] | Finalizar documentación técnica (Art. 11) | | Semana 23 | Documentación técnica final |
| - [ ] | Registrar sistemas de alto riesgo en la base de datos de la UE (Art. 49), si aplica como proveedor | | Semana 23 | Registro completado |
| - [ ] | Preparar declaración de conformidad (Art. 47), si aplica como proveedor | | Semana 23 | Declaración firmada |
| - [ ] | Establecer plan de vigilancia post-comercialización (Art. 72) | | Semana 24 | Plan documentado |
| - [ ] | Establecer programa de revisión continua: monitorización de actos delegados, normas armonizadas | | Semana 24 | Programa de seguimiento |
| - [ ] | Informe final de cumplimiento a dirección | | Semana 24 | Informe aprobado |

**Entregables del Mes 6:**
- [ ] Informe de auditoría interna
- [ ] Documentación técnica final
- [ ] Programa de vigilancia continua
- [ ] Informe final de cumplimiento

---

## Dashboard de seguimiento

| Mes | Fase | % Completado | Bloqueantes | Responsable |
|-----|------|-------------|-------------|-------------|
| 1 | Inventario y clasificación | | | |
| 2 | Gap analysis | | | |
| 3 | Gobernanza y documentación | | | |
| 4 | Implementación técnica | | | |
| 5 | Testing y formación | | | |
| 6 | Auditoría y cierre | | | |

---

## Presupuesto estimado

| Concepto | Coste estimado | Coste real | Notas |
|----------|---------------|-----------|-------|
| Consultoría externa (si necesaria) | | | |
| Herramientas (GRC, logging, monitorización) | | | |
| Formación | | | |
| Certificación / auditoría | | | |
| **TOTAL** | | | |

---

## Historial de revisiones

| Fecha | Versión | Autor | Cambios |
|-------|---------|-------|---------|
| | 1.0 | | Versión inicial |

---

**Fuente:** Libro "AI Act para PYMEs" (David Moya García, IAcademy Press)
**Referencia:** EU AI Act (Reg. 2024/1689), calendario Art. 113
**Licencia:** CC BY-SA 4.0
