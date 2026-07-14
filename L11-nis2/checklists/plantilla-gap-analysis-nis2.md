# Plantilla: gap analysis NIS2

**Versión:** 1.0 | **Fecha del análisis:** ___/___/______
**Organización:** _______________________________________________
**Tipo de entidad:** [ ] Esencial | [ ] Importante | [ ] Por determinar
**Sector:** _____________________________________________________
**Analista:** ___________________________________________________
**Aprobado por (dirección):** ____________________________________

> Plantilla de análisis de brechas para evaluar el nivel de preparación de la organización frente a los requisitos de la Directiva NIS2 (UE 2022/2555). Compara la postura actual de ciberseguridad con las obligaciones del Art. 21 y los requisitos de gobernanza del Art. 20.

---

## Instrucciones de uso

1. Evaluar cada requisito NIS2 usando la escala de madurez (0-4).
2. Documentar el estado actual y las brechas identificadas.
3. Priorizar las acciones de remediación.
4. Revisar cada 6 meses hasta alcanzar el nivel objetivo.

### Escala de madurez

| Nivel | Descripción |
|-------|-------------|
| 0 - Inexistente | No hay proceso ni control definido |
| 1 - Inicial | Proceso ad hoc, no documentado |
| 2 - Definido | Proceso documentado pero no aplicado consistentemente |
| 3 - Implementado | Proceso documentado, aplicado y verificado |
| 4 - Optimizado | Proceso mejorado continuamente con métricas |

**Nivel objetivo mínimo para cumplimiento NIS2:** 3 (Implementado)

---

## Sección 1: Ámbito de aplicación

### Determinación de entidad afectada

| Criterio | Valor | Cumple |
|----------|-------|--------|
| Sector de actividad (Anexos I/II NIS2) | | [ ] Sí | [ ] No |
| Empleados (>=50 para entidades importantes) | | [ ] Sí | [ ] No |
| Facturación (>=10M EUR para entidades importantes) | | [ ] Sí | [ ] No |
| Excepción por tamaño con servicio crítico | | [ ] Sí | [ ] No |

**Conclusión:** [ ] Entidad esencial | [ ] Entidad importante | [ ] No afectada | [ ] Requiere análisis adicional

---

## Sección 2: Gap analysis por medida (Art. 21)

### Medida 1: Políticas de análisis de riesgos (Art. 21.2.a)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| Marco formal de evaluación de riesgos | | 3 | | | | | |
| Análisis de riesgos actualizado periódicamente | | 3 | | | | | |
| Políticas de seguridad aprobadas por dirección | | 3 | | | | | |
| Responsable de riesgos designado | | 3 | | | | | |

**Observaciones:** _____________________________________________

---

### Medida 2: Gestión de incidentes (Art. 21.2.b)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| Procedimientos de detección y respuesta documentados | | 3 | | | | | |
| Capacidad de detección (SOC/SIEM/EDR) | | 3 | | | | | |
| Notificación al CSIRT en 24h (alerta temprana) | | 3 | | | | | |
| Notificación detallada en 72h | | 3 | | | | | |
| Informe final en 1 mes | | 3 | | | | | |
| Registro de incidentes y lecciones aprendidas | | 3 | | | | | |

**Observaciones:** _____________________________________________

---

### Medida 3: Continuidad de negocio (Art. 21.2.c)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| Plan de continuidad de negocio (BCP) | | 3 | | | | | |
| Plan de recuperación ante desastres (DRP) | | 3 | | | | | |
| Copias de seguridad verificadas | | 3 | | | | | |
| Pruebas de continuidad periódicas | | 3 | | | | | |
| Gestión de crisis ciber | | 3 | | | | | |

**Observaciones:** _____________________________________________

---

### Medida 4: Cadena de suministro (Art. 21.2.d)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| Inventario de proveedores TIC críticos | | 3 | | | | | |
| Evaluación de riesgos de proveedores | | 3 | | | | | |
| Cláusulas de seguridad en contratos | | 3 | | | | | |
| Auditoría de proveedores | | 2 | | | | | |
| Notificación de incidentes de proveedores | | 3 | | | | | |

**Observaciones:** _____________________________________________

---

### Medida 5: Seguridad en adquisición, desarrollo y mantenimiento (Art. 21.2.e)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| Gestión de vulnerabilidades con plazos de parcheo | | 3 | | | | | |
| Desarrollo seguro (SDLC) | | 3 | | | | | |
| Pruebas de seguridad pre-producción | | 3 | | | | | |
| Inventario de activos TIC | | 3 | | | | | |
| Gestión del cambio con evaluación de seguridad | | 3 | | | | | |

**Observaciones:** _____________________________________________

---

### Medida 6: Evaluación de eficacia (Art. 21.2.f)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| Auditorías internas de seguridad | | 3 | | | | | |
| Pruebas de seguridad (pentesting, escaneos) | | 3 | | | | | |
| Métricas e indicadores de seguridad (KPIs) | | 2 | | | | | |
| Reporte a dirección sobre eficacia | | 3 | | | | | |

**Observaciones:** _____________________________________________

---

### Medida 7: Ciberhigiene y formación (Art. 21.2.g)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| Programa de concienciación para todo el personal | | 3 | | | | | |
| Formación periódica (mínimo anual) | | 3 | | | | | |
| Formación a la alta dirección (Art. 20.2) | | 3 | | | | | |
| Simulacros (phishing, etc.) | | 2 | | | | | |

**Observaciones:** _____________________________________________

---

### Medida 8: Criptografía y cifrado (Art. 21.2.h)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| Política de criptografía documentada | | 3 | | | | | |
| Cifrado en tránsito (TLS 1.2+) | | 3 | | | | | |
| Cifrado en reposo de datos sensibles | | 3 | | | | | |
| Gestión de claves criptográficas | | 3 | | | | | |

**Observaciones:** _____________________________________________

---

### Medida 9: RRHH, acceso y activos (Art. 21.2.i)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| Políticas de seguridad del personal (alta/baja) | | 3 | | | | | |
| Control de acceso con mínimo privilegio | | 3 | | | | | |
| Gestión del ciclo de vida de identidades | | 3 | | | | | |
| Inventario de activos clasificados por criticidad | | 3 | | | | | |
| Revocación inmediata de accesos al cesar la relación | | 3 | | | | | |

**Observaciones:** _____________________________________________

---

### Medida 10: MFA y comunicaciones seguras (Art. 21.2.j)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| MFA en accesos remotos | | 3 | | | | | |
| MFA en sistemas críticos y consolas admin | | 3 | | | | | |
| Comunicaciones cifradas internas | | 3 | | | | | |
| Eliminación de contraseñas por defecto | | 3 | | | | | |

**Observaciones:** _____________________________________________

---

## Sección 3: Gobernanza (Art. 20)

| Requisito | Nivel actual (0-4) | Nivel objetivo | Brecha | Acción requerida | Prioridad | Responsable | Plazo |
|-----------|-------------------|----------------|--------|------------------|-----------|-------------|-------|
| Dirección aprueba medidas de gestión de riesgos | | 3 | | | | | |
| Dirección supervisa implementación | | 3 | | | | | |
| Dirección recibe formación en ciberseguridad | | 3 | | | | | |
| Responsable de ciberseguridad designado | | 3 | | | | | |

---

## Sección 4: Resumen ejecutivo

### Nivel de preparación global

| Medida | Nivel actual | Nivel objetivo | Brecha | Prioridad |
|--------|-------------|----------------|--------|-----------|
| 1. Análisis de riesgos | | 3 | | |
| 2. Gestión de incidentes | | 3 | | |
| 3. Continuidad de negocio | | 3 | | |
| 4. Cadena de suministro | | 3 | | |
| 5. Adquisición y desarrollo | | 3 | | |
| 6. Evaluación de eficacia | | 3 | | |
| 7. Formación | | 3 | | |
| 8. Criptografía | | 3 | | |
| 9. RRHH y acceso | | 3 | | |
| 10. MFA y comunicaciones | | 3 | | |
| Gobernanza Art. 20 | | 3 | | |
| **Media global** | | | | |

### Brechas críticas (prioridad alta)

1. _______________________________________________________________
2. _______________________________________________________________
3. _______________________________________________________________

### Plan de remediación resumido

| Acción | Responsable | Plazo | Coste estimado | Estado |
|--------|-------------|-------|----------------|--------|
| | | | | |
| | | | | |
| | | | | |

---

## Sección 5: Próximos pasos

- [ ] Presentar resultados a la alta dirección
- [ ] Aprobar presupuesto para remediación de brechas críticas
- [ ] Iniciar implementación de medidas por prioridad
- [ ] Programar siguiente revisión del gap analysis: ___/___/______
- [ ] Considerar certificación ISO 27001 como base complementaria
- [ ] Evaluar si el ENS ya cubre parte de los requisitos (sector público)

---

**Referencia normativa:** Directiva (UE) 2022/2555, Arts. 20, 21, 23.

**Fuente:** L11 NIS2 para PYMEs, IAcademy Press, 2026. Basado en los capítulos 1 y 2.

**Licencia:** CC BY-SA 4.0
