# Plantilla DPIA para sistemas de inteligencia artificial

**Versión:** 1.0 | **Fecha:** ___/___/______
**Organización:** _______________________________________________
**DPO:** ________________________________________________________
**Sistema IA evaluado:** ________________________________________

> Evaluación de Impacto en Protección de Datos (DPIA) conforme al Art. 35 RGPD, adaptada para sistemas de IA que tratan datos personales. Complementa la evaluación de impacto en derechos fundamentales del Art. 27 del AI Act.

---

## Fase 1: Descripción del tratamiento

### 1.1 Naturaleza del tratamiento

| Campo | Descripción |
|-------|-------------|
| ¿Qué datos personales se recogen? | |
| ¿Cómo se recogen? | |
| ¿Cómo se almacenan? | |
| ¿Cómo se utilizan en el sistema IA? | |
| ¿Se envían datos a APIs externas? | [ ] Sí (especificar: ___________) [ ] No |
| ¿Se usan datos para entrenamiento o fine-tuning del modelo? | [ ] Sí [ ] No |
| ¿El modelo memoriza datos de las interacciones? | [ ] Sí [ ] No [ ] Desconocido |
| Periodo de conservación | |
| ¿Quién tiene acceso a los datos? | |

### 1.2 Alcance del tratamiento

| Campo | Descripción |
|-------|-------------|
| Número de interesados afectados | |
| Ámbito geográfico | |
| Volumen de datos tratados | |
| Frecuencia del tratamiento | |

### 1.3 Contexto del tratamiento

| Campo | Descripción |
|-------|-------------|
| Relación con los interesados | |
| ¿Qué control tienen los interesados sobre sus datos? | |
| ¿Los interesados esperan este tratamiento? | [ ] Sí [ ] No |
| ¿Se tratan datos de menores? | [ ] Sí [ ] No |
| ¿Se tratan datos de personas vulnerables? | [ ] Sí [ ] No |
| Estado de la tecnología (madurez del modelo) | |

### 1.4 Finalidades del tratamiento

| Finalidad | Base jurídica (Art. 6 RGPD) |
|-----------|---------------------------|
| | |
| | |

---

## Fase 2: Evaluación de necesidad y proporcionalidad

| Criterio | Evaluación | Justificación |
|----------|-----------|---------------|
| ¿La finalidad es específica, explícita y legítima? | [ ] Sí [ ] No | |
| ¿El tratamiento con IA es necesario para la finalidad? | [ ] Sí [ ] No | |
| ¿Existe una alternativa menos intrusiva? | [ ] Sí [ ] No | |
| ¿Se aplica minimización de datos? | [ ] Sí [ ] No | |
| ¿El plazo de conservación es proporcionado? | [ ] Sí [ ] No | |
| ¿Los interesados están informados (Arts. 13-14)? | [ ] Sí [ ] No | |
| ¿Se facilita el ejercicio de derechos? | [ ] Sí [ ] No | |
| ¿Hay contrato con encargados del tratamiento (Art. 28)? | [ ] Sí [ ] No [ ] N/A | |
| ¿Las transferencias internacionales tienen garantías? | [ ] Sí [ ] No [ ] N/A | |

---

## Fase 3: Evaluación de riesgos

### Riesgos específicos de IA para los interesados

| ID | Riesgo | Origen | Prob. (1-4) | Grav. (1-4) | Nivel |
|----|--------|--------|-------------|-------------|-------|
| D-01 | Datos personales filtrados en respuestas del modelo | Memorización del LLM | | | |
| D-02 | Decisiones automatizadas incorrectas que afectan al interesado | Alucinaciones, sesgo del modelo | | | |
| D-03 | Elaboración de perfiles sin base jurídica | Uso del modelo para profiling | | | |
| D-04 | Re-identificación de datos anonimizados | Capacidad del modelo para correlacionar datos | | | |
| D-05 | Datos personales enviados a APIs externas fuera del EEE | Arquitectura del sistema IA | | | |
| D-06 | Imposibilidad de ejercer derecho de supresión | Datos integrados en el modelo | | | |
| D-07 | Falta de transparencia sobre el uso de IA | Interesado no sabe que interactúa con IA | | | |
| D-08 | Discriminación por sesgo en el modelo | Dataset no representativo | | | |
| D-09 | Acceso no autorizado a logs de conversaciones | Seguridad insuficiente | | | |
| D-10 | Uso de datos para finalidad incompatible | Feature creep del sistema IA | | | |

**Escala de probabilidad:** 1=Insignificante, 2=Limitada, 3=Significativa, 4=Máxima
**Escala de gravedad:** 1=Insignificante, 2=Limitada, 3=Significativa, 4=Máxima

---

## Fase 4: Medidas de mitigación

| ID Riesgo | Medida prevista | Tipo | Efecto sobre riesgo residual | Responsable | Plazo |
|-----------|----------------|------|------------------------------|-------------|-------|
| D-01 | | [ ] Técnica [ ] Organizativa | Prob: ___ Grav: ___ | | |
| D-02 | | [ ] Técnica [ ] Organizativa | Prob: ___ Grav: ___ | | |
| D-03 | | [ ] Técnica [ ] Organizativa | Prob: ___ Grav: ___ | | |
| D-04 | | [ ] Técnica [ ] Organizativa | Prob: ___ Grav: ___ | | |
| D-05 | | [ ] Técnica [ ] Organizativa | Prob: ___ Grav: ___ | | |
| D-06 | | [ ] Técnica [ ] Organizativa | Prob: ___ Grav: ___ | | |
| D-07 | | [ ] Técnica [ ] Organizativa | Prob: ___ Grav: ___ | | |
| D-08 | | [ ] Técnica [ ] Organizativa | Prob: ___ Grav: ___ | | |
| D-09 | | [ ] Técnica [ ] Organizativa | Prob: ___ Grav: ___ | | |
| D-10 | | [ ] Técnica [ ] Organizativa | Prob: ___ Grav: ___ | | |

---

## Fase 5: Riesgo residual y decisión

| Riesgo residual global | Decisión |
|------------------------|----------|
| [ ] Bajo | El tratamiento puede iniciarse |
| [ ] Medio | El tratamiento puede iniciarse con monitorización reforzada |
| [ ] Alto (mitigable) | Implementar medidas adicionales antes de fecha: ___/___/______ |
| [ ] Alto (no mitigable) | **Consulta previa obligatoria a la AEPD (Art. 36 RGPD)** |

---

## Fase 6: Opinión del DPO

_Opinión del Delegado de Protección de Datos sobre el tratamiento y las medidas adoptadas:_

_____________________________________________________________________
_____________________________________________________________________

Fecha: ___/___/______ Firma DPO: ___________________________________

---

## Aprobación

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Responsable del tratamiento | | | |
| DPO | | | |

---

## Plan de revisión

- [ ] Revisión periódica programada cada: ___ meses
- [ ] Revisión ante cambio sustancial del sistema IA
- [ ] Revisión ante incidente de seguridad
- [ ] Revisión ante cambio normativo relevante

---

## Historial de revisiones

| Fecha | Versión | Autor | Cambios |
|-------|---------|-------|---------|
| | 1.0 | | Versión inicial |

---

**Fuente:** Libro "AI Act para PYMEs" (David Moya García, IAcademy Press)
**Referencia:** RGPD Art. 35, AI Act Art. 27, AEPD Guía GESTIONA-EIPD
**Licencia:** CC BY-SA 4.0
