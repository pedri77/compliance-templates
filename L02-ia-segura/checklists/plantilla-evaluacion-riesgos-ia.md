# Plantilla de evaluación de riesgos de sistemas IA

**Versión:** 1.0 | **Fecha:** ___/___/______
**Organización:** _______________________________________________
**Responsable de la evaluación:** _______________________________
**Sistema IA evaluado:** ________________________________________
**Proveedor del sistema:** ______________________________________

> Matriz de evaluación de riesgos para sistemas de inteligencia artificial conforme al Art. 9 del AI Act (sistema de gestión de riesgos) y alineada con ISO/IEC 23894 (gestión de riesgos de IA).

---

## 1. Identificación del sistema IA

| Campo | Descripción |
|-------|-------------|
| Nombre del sistema | |
| Versión | |
| Tipo de IA | [ ] LLM [ ] ML clásico [ ] Sistema basado en reglas [ ] Agente autónomo [ ] Otro: _____ |
| Modelo base utilizado | |
| Función principal | |
| Usuarios internos | |
| Personas afectadas por las decisiones | |
| Datos que procesa | |
| Clasificación AI Act | [ ] Prohibido [ ] Alto riesgo [ ] Riesgo limitado [ ] Riesgo mínimo |
| Rol de la organización | [ ] Proveedor [ ] Implementador [ ] Importador [ ] Distribuidor |

---

## 2. Contexto y alcance

**Descripción del uso previsto del sistema:**

_____________________________________________________________________

**Usos razonablemente previsibles fuera del uso previsto:**

_____________________________________________________________________

**Grupos de personas afectadas:**

| Grupo | Descripción | Nivel de vulnerabilidad |
|-------|-------------|------------------------|
| | | [ ] Alto [ ] Medio [ ] Bajo |
| | | [ ] Alto [ ] Medio [ ] Bajo |
| | | [ ] Alto [ ] Medio [ ] Bajo |

---

## 3. Matriz de riesgos

### Escala de probabilidad

| Nivel | Valor | Descripción |
|-------|-------|-------------|
| Muy baja | 1 | Evento excepcional, menos de una vez al año |
| Baja | 2 | Evento poco probable, una vez al año |
| Media | 3 | Evento posible, varias veces al año |
| Alta | 4 | Evento probable, mensualmente |
| Muy alta | 5 | Evento casi seguro, semanalmente o más |

### Escala de impacto

| Nivel | Valor | Descripción |
|-------|-------|-------------|
| Insignificante | 1 | Sin consecuencias relevantes |
| Menor | 2 | Molestia menor, corregible fácilmente |
| Moderado | 3 | Daño reparable, impacto temporal en servicios |
| Grave | 4 | Daño significativo a derechos, salud, seguridad o patrimonio |
| Muy grave | 5 | Daño irreversible, afectación de derechos fundamentales, riesgo vital |

### Matriz de riesgo (Probabilidad x Impacto)

| | Impacto 1 | Impacto 2 | Impacto 3 | Impacto 4 | Impacto 5 |
|---|-----------|-----------|-----------|-----------|-----------|
| **Prob. 5** | 5 (Medio) | 10 (Alto) | 15 (Muy alto) | 20 (Crítico) | 25 (Crítico) |
| **Prob. 4** | 4 (Bajo) | 8 (Alto) | 12 (Alto) | 16 (Muy alto) | 20 (Crítico) |
| **Prob. 3** | 3 (Bajo) | 6 (Medio) | 9 (Alto) | 12 (Alto) | 15 (Muy alto) |
| **Prob. 2** | 2 (Bajo) | 4 (Bajo) | 6 (Medio) | 8 (Alto) | 10 (Alto) |
| **Prob. 1** | 1 (Bajo) | 2 (Bajo) | 3 (Bajo) | 4 (Bajo) | 5 (Medio) |

---

## 4. Identificación y evaluación de riesgos

### 4.1 Riesgos técnicos del modelo

| ID | Riesgo | Prob. | Impacto | Nivel | Medida de mitigación | Responsable | Estado |
|----|--------|-------|---------|-------|---------------------|-------------|--------|
| RT-01 | Alucinaciones: el modelo genera información incorrecta presentada como factual | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RT-02 | Prompt injection: manipulación del comportamiento del modelo mediante entradas maliciosas | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RT-03 | Data poisoning: datos de entrenamiento o RAG contaminados | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RT-04 | Model drift: degradación del rendimiento del modelo con el tiempo | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RT-05 | Filtración de datos sensibles en las respuestas del modelo | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RT-06 | Denegación de servicio por consumo excesivo de recursos | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |

### 4.2 Riesgos de sesgo y discriminación

| ID | Riesgo | Prob. | Impacto | Nivel | Medida de mitigación | Responsable | Estado |
|----|--------|-------|---------|-------|---------------------|-------------|--------|
| RS-01 | Sesgo en decisiones automatizadas que afectan a grupos protegidos | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RS-02 | Discriminación indirecta por datos de entrenamiento no representativos | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RS-03 | Falta de equidad en el rendimiento del modelo para diferentes demografías | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |

### 4.3 Riesgos de privacidad

| ID | Riesgo | Prob. | Impacto | Nivel | Medida de mitigación | Responsable | Estado |
|----|--------|-------|---------|-------|---------------------|-------------|--------|
| RP-01 | Tratamiento de datos personales sin base jurídica válida | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RP-02 | Memorización de PII por el modelo y divulgación posterior | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RP-03 | Imposibilidad de ejercer derechos RGPD (supresión, rectificación) sobre datos en el modelo | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |

### 4.4 Riesgos de seguridad

| ID | Riesgo | Prob. | Impacto | Nivel | Medida de mitigación | Responsable | Estado |
|----|--------|-------|---------|-------|---------------------|-------------|--------|
| SE-01 | Acceso no autorizado al modelo o a sus artefactos (pesos, configuración) | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| SE-02 | Vulnerabilidades en dependencias del pipeline de IA | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| SE-03 | Ejecución de código malicioso generado por el modelo | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |

### 4.5 Riesgos operacionales

| ID | Riesgo | Prob. | Impacto | Nivel | Medida de mitigación | Responsable | Estado |
|----|--------|-------|---------|-------|---------------------|-------------|--------|
| RO-01 | Sobredependencia en el sistema IA sin verificación humana | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RO-02 | Falta de supervisión humana efectiva en decisiones críticas | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RO-03 | Indisponibilidad del sistema IA sin plan de continuidad | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |

### 4.6 Riesgos adicionales identificados

| ID | Riesgo | Prob. | Impacto | Nivel | Medida de mitigación | Responsable | Estado |
|----|--------|-------|---------|-------|---------------------|-------------|--------|
| RA-01 | | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RA-02 | | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |
| RA-03 | | | | | | | [ ] Abierto [ ] Mitigado [ ] Aceptado |

---

## 5. Riesgo residual

| Categoría | Riesgos identificados | Mitigados | Aceptados | Riesgo residual global |
|-----------|----------------------|-----------|-----------|----------------------|
| Técnicos del modelo | | | | [ ] Bajo [ ] Medio [ ] Alto |
| Sesgo y discriminación | | | | [ ] Bajo [ ] Medio [ ] Alto |
| Privacidad | | | | [ ] Bajo [ ] Medio [ ] Alto |
| Seguridad | | | | [ ] Bajo [ ] Medio [ ] Alto |
| Operacionales | | | | [ ] Bajo [ ] Medio [ ] Alto |
| **GLOBAL** | | | | **[ ] Bajo [ ] Medio [ ] Alto** |

**Si el riesgo residual es alto y no puede reducirse:** consultar a la autoridad competente antes de desplegar el sistema (Art. 36 RGPD para consulta previa, Art. 9 AI Act para gestión de riesgos iterativa).

---

## 6. Plan de revisión

| Elemento | Frecuencia | Próxima revisión | Responsable |
|----------|------------|-------------------|-------------|
| Evaluación completa de riesgos | Anual o ante cambios sustanciales | | |
| Monitorización de riesgos identificados | Trimestral | | |
| Revisión de medidas de mitigación | Semestral | | |
| Actualización del modelo de amenazas | Anual | | |

---

## 7. Aprobación

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Responsable de governance IA | | | |
| CISO / Responsable de seguridad | | | |
| DPO | | | |
| Dirección / Comité de riesgos | | | |

---

## Historial de revisiones

| Fecha | Versión | Autor | Cambios |
|-------|---------|-------|---------|
| | 1.0 | | Versión inicial |

---

**Fuente:** Libro "IA Segura: AI Act + ENS + OWASP" (David Moya García, IAcademy Press)
**Referencia:** AI Act Art. 9 (gestión de riesgos), ISO/IEC 23894, ISO/IEC 42001, NIST AI RMF
**Licencia:** CC BY-SA 4.0
