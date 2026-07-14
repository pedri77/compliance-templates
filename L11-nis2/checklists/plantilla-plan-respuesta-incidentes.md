# Plantilla: plan de respuesta a incidentes de ciberseguridad (72h)

**Versión:** 1.0 | **Fecha de aprobación:** ___/___/______
**Organización:** _______________________________________________
**Responsable del plan:** _______________________________________
**Aprobado por (dirección):** ____________________________________

> Plantilla de plan de respuesta a incidentes conforme a NIS2 (Art. 23), RGPD (Arts. 33-34) y ENS (op.exp.7). Incluye los plazos de notificación escalonados de NIS2: alerta temprana (24h), notificación (72h) e informe final (1 mes).

---

## 1. Datos del incidente

| Campo | Valor |
|-------|-------|
| **ID del incidente** | INC-____-____ |
| **Fecha y hora de detección** | ___/___/______ ___:___ |
| **Fecha y hora estimada de inicio** | ___/___/______ ___:___ |
| **Detectado por** | |
| **Método de detección** | [ ] SIEM/SOC | [ ] EDR | [ ] Reporte usuario | [ ] Tercero | [ ] Otro: ___ |
| **Clasificación inicial** | [ ] Crítico | [ ] Alto | [ ] Medio | [ ] Bajo |
| **Tipo de incidente** | [ ] Ransomware | [ ] Phishing | [ ] Brecha de datos | [ ] DDoS | [ ] Acceso no autorizado | [ ] Malware | [ ] Otro: ___ |
| **Sistemas afectados** | |
| **Datos afectados** | [ ] Datos personales | [ ] Datos sensibles | [ ] Datos financieros | [ ] Propiedad intelectual | [ ] Ninguno |

---

## 2. Equipo de respuesta

| Rol | Nombre | Contacto | Disponibilidad |
|-----|--------|----------|----------------|
| Coordinador de incidentes | | | |
| Responsable técnico | | | |
| DPO | | | |
| Responsable legal | | | |
| Comunicación/RRPP | | | |
| Alta dirección | | | |
| Proveedor SOC (si externalizado) | | | |

---

## 3. Fase 1: Detección y alerta temprana (0-24 horas)

### Acciones inmediatas (primeras 2 horas)

- [ ] Confirmar que se trata de un incidente real (no falso positivo)
- [ ] Activar al equipo de respuesta a incidentes
- [ ] Registrar todos los hechos conocidos con timestamps
- [ ] Evaluar el alcance inicial: sistemas, datos y usuarios afectados
- [ ] Clasificar la severidad del incidente
- [ ] Determinar si el incidente es "significativo" bajo NIS2

### Criterios de incidente significativo (NIS2)

Un incidente es significativo si ha causado o puede causar:
- [ ] Perturbación operativa grave del servicio
- [ ] Pérdidas financieras significativas para la entidad
- [ ] Daño considerable a personas físicas o jurídicas

### Alerta temprana NIS2 (plazo: 24 horas desde el conocimiento)

- [ ] **Notificar al CSIRT de referencia** (CCN-CERT sector público / INCIBE-CERT sector privado)
- [ ] Contenido mínimo de la alerta temprana:
  - [ ] Sospecha de incidente significativo
  - [ ] Posible causa (si se conoce)
  - [ ] Posible impacto transfronterizo (si aplica)
  - [ ] Indicios de acción ilícita o maliciosa (si aplica)

**Hora de envío de alerta temprana:** ___:___ del ___/___/______
**Canal utilizado:** ____________________________________________
**Referencia/número de caso del CSIRT:** ________________________

### Contención inmediata

- [ ] Aislar los sistemas afectados (sin apagar, preservar evidencias)
- [ ] Cambiar credenciales comprometidas
- [ ] Bloquear IPs/dominios maliciosos identificados
- [ ] Activar reglas de firewall adicionales si procede
- [ ] Documentar cada acción de contención con timestamp

---

## 4. Fase 2: Notificación del incidente (24-72 horas)

### Evaluación de impacto

- [ ] Determinar el número de usuarios/personas afectadas
- [ ] Identificar los tipos de datos comprometidos
- [ ] Evaluar el impacto operativo (servicios interrumpidos, degradados)
- [ ] Evaluar el impacto financiero estimado
- [ ] Evaluar el impacto en derechos y libertades de las personas (para RGPD)

### Notificación NIS2 (plazo: 72 horas desde el conocimiento)

- [ ] **Enviar notificación al CSIRT** con evaluación inicial:
  - [ ] Gravedad e impacto del incidente
  - [ ] Indicadores de compromiso (IOCs)
  - [ ] Actualización de la información de la alerta temprana

**Hora de envío de notificación:** ___:___ del ___/___/______

### Notificación RGPD (si afecta a datos personales)

- [ ] Evaluar si la brecha supone riesgo para los derechos de los interesados
- [ ] **Notificar a la AEPD** (plazo: 72 horas desde el conocimiento de la brecha)
  - [ ] Naturaleza de la brecha (categorías y número aproximado de interesados)
  - [ ] Datos del DPO o punto de contacto
  - [ ] Consecuencias probables de la brecha
  - [ ] Medidas adoptadas o propuestas para remediar y mitigar
- [ ] Si riesgo alto: **notificar a los afectados** sin dilación indebida
  - [ ] Descripción clara de lo ocurrido
  - [ ] Recomendaciones para protegerse
  - [ ] Medidas adoptadas por la organización

**Hora de notificación AEPD:** ___:___ del ___/___/______
**Referencia AEPD:** ___________________________________________
**Notificación a afectados:** [ ] Sí (fecha: ___) | [ ] No (justificación: ___)

---

## 5. Fase 3: Erradicación y recuperación (72h - 2 semanas)

### Erradicación

- [ ] Identificar y eliminar la causa raíz del incidente
- [ ] Eliminar malware, backdoors o artefactos maliciosos
- [ ] Parchear las vulnerabilidades explotadas
- [ ] Verificar que no hay persistencia del atacante
- [ ] Restablecer la integridad de los sistemas afectados

### Recuperación

- [ ] Restaurar sistemas desde backups verificados (si necesario)
- [ ] Verificar el funcionamiento correcto de los servicios restaurados
- [ ] Monitorizar intensivamente los sistemas recuperados (mínimo 72h)
- [ ] Revocar y reemitir certificados si fueron comprometidos
- [ ] Restablecer accesos de usuarios con nuevas credenciales

**Fecha de recuperación completa:** ___/___/______

---

## 6. Fase 4: Informe final (plazo: 1 mes desde la notificación)

### Informe final NIS2

- [ ] **Enviar informe final al CSIRT** incluyendo:
  - [ ] Descripción detallada del incidente
  - [ ] Causa raíz probable
  - [ ] Tipo de amenaza o causa raíz
  - [ ] Medidas de mitigación aplicadas
  - [ ] Impacto transfronterizo (si aplica)
  - [ ] Lecciones aprendidas

**Fecha de envío del informe final:** ___/___/______

### Lecciones aprendidas

- [ ] Realizar reunión post-incidente con todo el equipo de respuesta
- [ ] Documentar qué funcionó bien y qué debe mejorar
- [ ] Actualizar los procedimientos de respuesta si necesario
- [ ] Actualizar el análisis de riesgos
- [ ] Implementar mejoras técnicas y organizativas identificadas
- [ ] Comunicar las lecciones relevantes al personal

---

## 7. Registro de acciones (timeline del incidente)

| Fecha/Hora | Acción | Responsable | Resultado |
|------------|--------|-------------|-----------|
| | Detección del incidente | | |
| | Activación del equipo de respuesta | | |
| | Contención inicial | | |
| | Alerta temprana NIS2 (24h) | | |
| | Notificación NIS2 (72h) | | |
| | Notificación AEPD (si aplica) | | |
| | Erradicación | | |
| | Inicio de recuperación | | |
| | Recuperación completa | | |
| | Informe final NIS2 (1 mes) | | |
| | Reunión lecciones aprendidas | | |

---

## 8. Resumen de plazos regulatorios

| Normativa | Plazo | Destinatario | Contenido |
|-----------|-------|--------------|-----------|
| NIS2 Art. 23 | 24 horas | CSIRT (CCN-CERT / INCIBE-CERT) | Alerta temprana: sospecha, causa, impacto transfronterizo |
| NIS2 Art. 23 | 72 horas | CSIRT | Evaluación inicial: gravedad, impacto, IOCs |
| RGPD Art. 33 | 72 horas | AEPD | Brecha de datos personales con riesgo |
| RGPD Art. 34 | Sin dilación | Afectados | Si riesgo alto para derechos y libertades |
| NIS2 Art. 23 | 1 mes | CSIRT | Informe final: causa raíz, medidas, lecciones |
| ENS | Sin dilación | CCN-CERT | Incidentes en sistemas ENS |

---

## 9. Contactos de emergencia

| Entidad | Contacto | Canal |
|---------|----------|-------|
| CCN-CERT | incidentes@ccn-cert.cni.es | https://www.ccn-cert.cni.es |
| INCIBE-CERT | incidencias@incibe-cert.es | 017 (teléfono) |
| AEPD | Canal electrónico sede AEPD | https://sedeagpd.gob.es |

---

**Referencia normativa:** Directiva (UE) 2022/2555 Art. 23, Reglamento (UE) 2016/679 Arts. 33-34, RD 311/2022 op.exp.7.

**Fuente:** L11 NIS2 para PYMEs, IAcademy Press, 2026. Basado en los capítulos 1 y 2.

**Licencia:** CC BY-SA 4.0
