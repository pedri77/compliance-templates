# Plantilla de evaluación de impacto en la privacidad (PIA) para sistemas IA

**Versión:** 1.0 | **Fecha:** ___/___/______
**Organización:** _______________________________________________
**DPO:** ________________________________________________________
**Sistema IA evaluado:** ________________________________________

> Evaluación de Impacto en Protección de Datos (EIPD/DPIA) específica para sistemas de inteligencia artificial, conforme al Art. 35 del RGPD (Reg. 2016/679) y al Art. 27 del AI Act (evaluación de impacto en derechos fundamentales para implementadores de alto riesgo).

---

## 1. Descripción del tratamiento

### 1.1 Información general del sistema IA

| Campo | Descripción |
|-------|-------------|
| Nombre del sistema | |
| Proveedor del modelo/sistema | |
| Modelo base utilizado | |
| Versión del sistema | |
| Fecha de inicio del tratamiento | |
| Ubicación del procesamiento | |
| Clasificación AI Act | [ ] Alto riesgo [ ] Riesgo limitado [ ] Riesgo mínimo |

### 1.2 Finalidad del tratamiento

| Finalidad | Base jurídica (Art. 6 RGPD) | Justificación |
|-----------|---------------------------|---------------|
| | [ ] Consentimiento [ ] Contrato [ ] Obligación legal [ ] Interés vital [ ] Interés público [ ] Interés legítimo | |
| | [ ] Consentimiento [ ] Contrato [ ] Obligación legal [ ] Interés vital [ ] Interés público [ ] Interés legítimo | |

### 1.3 Categorías de datos personales tratados

| Categoría de datos | Ejemplos | Categoría especial (Art. 9) |
|--------------------|----------|---------------------------|
| Datos identificativos | Nombre, email, DNI | [ ] Sí [ ] No |
| Datos de contacto | Teléfono, dirección | [ ] Sí [ ] No |
| Datos profesionales | Cargo, empresa, CV | [ ] Sí [ ] No |
| Datos de salud | Historiales, diagnósticos | [ ] Sí [ ] No |
| Datos biométricos | Voz, reconocimiento facial | [ ] Sí [ ] No |
| Datos de comportamiento | Navegación, interacciones | [ ] Sí [ ] No |
| Datos financieros | Ingresos, scoring | [ ] Sí [ ] No |
| Otros: _____________ | | [ ] Sí [ ] No |

### 1.4 Categorías de interesados

| Categoría | Número estimado | Grupo vulnerable |
|-----------|-----------------|-----------------|
| | | [ ] Sí [ ] No |
| | | [ ] Sí [ ] No |
| | | [ ] Sí [ ] No |

### 1.5 Flujo de datos del sistema IA

**Datos de entrada al modelo:**

_Describir qué datos se envían al LLM/modelo como parte del prompt, contexto RAG o features:_

_____________________________________________________________________

**Datos almacenados por el sistema:**

_Describir qué datos almacena el sistema (logs, conversaciones, embeddings, fine-tuning data):_

_____________________________________________________________________

**Datos compartidos con terceros:**

| Destinatario | Tipo de datos | Ubicación | Mecanismo de transferencia |
|-------------|---------------|-----------|---------------------------|
| | | [ ] UE [ ] Fuera UE: _____ | |
| | | [ ] UE [ ] Fuera UE: _____ | |

---

## 2. Evaluación de necesidad y proporcionalidad

| Pregunta | Respuesta | Justificación |
|----------|-----------|---------------|
| ¿El tratamiento es necesario para la finalidad declarada? | [ ] Sí [ ] No | |
| ¿Existen alternativas menos intrusivas que logren el mismo objetivo? | [ ] Sí [ ] No | |
| ¿Los datos recogidos son los mínimos necesarios (minimización)? | [ ] Sí [ ] No | |
| ¿Los plazos de conservación son proporcionados a la finalidad? | [ ] Sí [ ] No | |
| ¿Se ha evaluado si el sistema IA es necesario o si un proceso manual sería suficiente? | [ ] Sí [ ] No | |
| ¿El sistema IA toma decisiones automatizadas con efectos jurídicos o significativos (Art. 22 RGPD)? | [ ] Sí [ ] No | |

Si el sistema toma decisiones automatizadas con efectos jurídicos:

- [ ] Se ha implementado el derecho a obtener intervención humana
- [ ] Se ha implementado el derecho a expresar el punto de vista
- [ ] Se ha implementado el derecho a impugnar la decisión

---

## 3. Evaluación de riesgos para los derechos de los interesados

### 3.1 Riesgos identificados

| ID | Riesgo | Probabilidad | Gravedad | Nivel de riesgo |
|----|--------|-------------|----------|----------------|
| PIA-01 | Acceso no autorizado a datos personales procesados por el sistema IA | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |
| PIA-02 | Divulgación de PII en las respuestas del modelo (memorización) | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |
| PIA-03 | Imposibilidad de ejercer derecho de supresión sobre datos incorporados al modelo | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |
| PIA-04 | Decisiones automatizadas discriminatorias basadas en sesgo del modelo | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |
| PIA-05 | Elaboración de perfiles sin consentimiento o base jurídica | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |
| PIA-06 | Transferencia de datos personales fuera del EEE sin garantías | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |
| PIA-07 | Falta de transparencia: el interesado no sabe que interactúa con IA | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |
| PIA-08 | Uso de datos para finalidad incompatible con la recogida original | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |
| PIA-09 | Conservación de datos (logs, conversaciones) más allá del plazo necesario | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |
| PIA-10 | Re-identificación de datos anonimizados a través del modelo | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |

### 3.2 Riesgos adicionales identificados

| ID | Riesgo | Probabilidad | Gravedad | Nivel de riesgo |
|----|--------|-------------|----------|----------------|
| PIA-11 | | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |
| PIA-12 | | [ ] Baja [ ] Media [ ] Alta | [ ] Baja [ ] Media [ ] Alta | |

---

## 4. Medidas de mitigación

| ID Riesgo | Medida técnica | Medida organizativa | Responsable | Fecha implementación | Estado |
|-----------|---------------|---------------------|-------------|---------------------|--------|
| PIA-01 | Cifrado en reposo y tránsito, control de acceso RBAC | Procedimiento de gestión de accesos | | | [ ] Implementada [ ] Planificada |
| PIA-02 | Filtros de salida para PII, técnicas de redacción automática | Revisión periódica de outputs del modelo | | | [ ] Implementada [ ] Planificada |
| PIA-03 | Mecanismo de machine unlearning o re-entrenamiento | Procedimiento documentado de atención a derechos | | | [ ] Implementada [ ] Planificada |
| PIA-04 | Evaluación de sesgo con métricas cuantitativas, dataset diverso | Auditoría de equidad periódica | | | [ ] Implementada [ ] Planificada |
| PIA-05 | Consentimiento granular, base jurídica documentada | Registro de actividades de tratamiento actualizado | | | [ ] Implementada [ ] Planificada |
| PIA-06 | Inferencia en servidores UE, no enviar PII a APIs externas | Cláusulas contractuales tipo con proveedores | | | [ ] Implementada [ ] Planificada |
| PIA-07 | Aviso visible de interacción con IA (Art. 50 AI Act) | Política de transparencia de IA | | | [ ] Implementada [ ] Planificada |
| PIA-08 | Limitación técnica del uso de datos a finalidades autorizadas | Política de uso de datos para IA | | | [ ] Implementada [ ] Planificada |
| PIA-09 | Auto-purge de logs y conversaciones según política de retención | Política de retención documentada | | | [ ] Implementada [ ] Planificada |
| PIA-10 | Técnicas de k-anonimato, differential privacy | Evaluación periódica de riesgo de re-identificación | | | [ ] Implementada [ ] Planificada |

---

## 5. Evaluación de riesgo residual

| Categoría | Riesgo inicial | Riesgo residual tras mitigación |
|-----------|---------------|-------------------------------|
| Acceso no autorizado | | [ ] Bajo [ ] Medio [ ] Alto |
| Divulgación de datos | | [ ] Bajo [ ] Medio [ ] Alto |
| Derechos del interesado | | [ ] Bajo [ ] Medio [ ] Alto |
| Discriminación y sesgo | | [ ] Bajo [ ] Medio [ ] Alto |
| Transparencia | | [ ] Bajo [ ] Medio [ ] Alto |
| **GLOBAL** | | **[ ] Bajo [ ] Medio [ ] Alto** |

**Si el riesgo residual sigue siendo alto:** es obligatorio realizar consulta previa a la AEPD (Art. 36 RGPD) antes de iniciar el tratamiento.

- [ ] Consulta previa realizada. Fecha: ___/___/______. Referencia: _____________

---

## 6. Conformidad con derechos del interesado

| Derecho | Mecanismo implementado | Plazo de respuesta | Responsable |
|---------|----------------------|-------------------|-------------|
| Acceso (Art. 15) | | Max. 1 mes | |
| Rectificación (Art. 16) | | Max. 1 mes | |
| Supresión (Art. 17) | | Max. 1 mes | |
| Limitación (Art. 18) | | Max. 1 mes | |
| Portabilidad (Art. 20) | | Max. 1 mes | |
| Oposición (Art. 21) | | Max. 1 mes | |
| No decisión automatizada (Art. 22) | | Max. 1 mes | |

**Canal de ejercicio de derechos:** ____________________________________

---

## 7. Conclusiones y decisión

**Resumen de la evaluación:**

_____________________________________________________________________

**Decisión:**

- [ ] El tratamiento puede iniciarse: el riesgo residual es aceptable.
- [ ] El tratamiento puede iniciarse con las medidas de mitigación planificadas, que deben completarse antes de: ___/___/______
- [ ] El tratamiento NO puede iniciarse: requiere consulta previa a la AEPD.
- [ ] El tratamiento NO puede iniciarse: riesgo inaceptable.

---

## 8. Aprobación

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| DPO | | | |
| Responsable del tratamiento | | | |
| CISO (si aplica) | | | |
| Dirección | | | |

---

## 9. Plan de revisión

- [ ] Revisión programada: ___/___/______ (mínimo anual)
- [ ] Revisión ante cambio sustancial del sistema IA
- [ ] Revisión ante cambio de la base jurídica del tratamiento
- [ ] Revisión ante nuevas categorías de datos o interesados

---

## Historial de revisiones

| Fecha | Versión | Autor | Cambios |
|-------|---------|-------|---------|
| | 1.0 | | Versión inicial |

---

**Fuente:** Libro "IA Segura: AI Act + ENS + OWASP" (David Moya García, IAcademy Press)
**Referencia:** RGPD Art. 35 (EIPD), AI Act Art. 27 (evaluación de impacto en derechos fundamentales), AEPD Guía GESTIONA-EIPD
**Licencia:** CC BY-SA 4.0
