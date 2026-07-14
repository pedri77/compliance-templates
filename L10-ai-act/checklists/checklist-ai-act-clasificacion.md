# Checklist de clasificación de riesgos AI Act: árbol de decisión

**Versión:** 1.0 | **Fecha:** ___/___/______
**Organización:** _______________________________________________
**Responsable de compliance:** __________________________________

> Árbol de decisión para clasificar cada sistema de IA según los niveles de riesgo del Reglamento (UE) 2024/1689 (EU AI Act). Basado en los artículos 3, 5, 6 y 50, y en los Anexos I y III del Reglamento.

---

## Instrucciones

Para cada sistema de IA de la organización, seguir los nodos del 1 al 8 en orden. Documentar la decisión en la tabla final.

---

## Nodo 1: ¿Es un sistema de IA?

Aplicar la definición del Art. 3.1: sistema basado en máquina, diseñado para operar con niveles variables de autonomía, que puede generar predicciones, contenido, recomendaciones o decisiones.

- [ ] **Sí** -> Pasar al Nodo 2
- [ ] **No** (reglas de negocio simples, if/else sin aprendizaje) -> El AI Act no se aplica. Documentar y archivar.

---

## Nodo 2: ¿Está excluido del ámbito del Art. 2?

| Exclusión | Aplica |
|-----------|--------|
| Uso exclusivamente militar o de defensa | [ ] Sí [ ] No |
| Investigación científica pura (pre-comercialización) | [ ] Sí [ ] No |
| IA de código abierto (con matices del Art. 2.12) | [ ] Sí [ ] No |
| Uso por personas físicas para actividad puramente personal | [ ] Sí [ ] No |

- [ ] **Alguna exclusión aplica** -> El AI Act no se aplica. Documentar justificación.
- [ ] **Ninguna exclusión aplica** -> Pasar al Nodo 3

---

## Nodo 3: ¿Es una práctica prohibida? (Art. 5)

**Aplicable desde febrero de 2025. Sanción: hasta 35 M EUR o 7% facturación global.**

| Práctica prohibida | ¿El sistema encaja? |
|--------------------|---------------------|
| Manipulación subliminal que cause daño | [ ] Sí [ ] No |
| Social scoring por autoridades públicas o privadas | [ ] Sí [ ] No |
| Predicción de delitos individuales sin indicios objetivos | [ ] Sí [ ] No |
| Scraping facial masivo (creación de BBDD desde internet/CCTV) | [ ] Sí [ ] No |
| Reconocimiento de emociones en trabajo/educación (salvo excepciones médicas) | [ ] Sí [ ] No |
| Categorización biométrica para inferir raza, religión, orientación sexual, etc. | [ ] Sí [ ] No |
| Identificación biométrica remota en tiempo real en espacios públicos (salvo excepciones) | [ ] Sí [ ] No |
| Explotación de vulnerabilidades por edad, discapacidad o situación social | [ ] Sí [ ] No |

- [ ] **Sí, encaja en alguna** -> **CESAR LA ACTIVIDAD INMEDIATAMENTE.** No hay nivel de cumplimiento que la haga legal.
- [ ] **No encaja en ninguna** -> Pasar al Nodo 4

---

## Nodo 4: ¿Es componente de seguridad de un producto regulado? (Art. 6.1, Anexo I)

¿El sistema IA es un componente de seguridad de un producto cubierto por legislación de armonización de la UE (dispositivos médicos, maquinaria, juguetes, etc.) Y requiere evaluación de conformidad por tercero?

- [ ] **Sí** -> **ALTO RIESGO** (vía 1, Art. 6.1). Aplicar todos los requisitos del Título III. Fecha de aplicación: 2 agosto 2027.
- [ ] **No** -> Pasar al Nodo 5

---

## Nodo 5: ¿Está listado en el Anexo III? (Art. 6.2)

| Área del Anexo III | ¿El uso previsto encaja? | Detalle |
|--------------------|-------------------------|---------|
| **Área 1: Biometría** (identificación remota no en tiempo real, categorización, reconocimiento emociones) | [ ] Sí [ ] No | |
| **Área 2: Infraestructuras críticas** (componentes de seguridad en tráfico, agua, gas, electricidad) | [ ] Sí [ ] No | |
| **Área 3: Educación** (admisión, evaluación, supervisión de exámenes) | [ ] Sí [ ] No | |
| **Área 4: Empleo** (selección, filtrado CVs, promoción/despido, monitorización rendimiento) | [ ] Sí [ ] No | |
| **Área 5: Servicios esenciales** (scoring crediticio, seguros vida/salud, prestaciones públicas, emergencias) | [ ] Sí [ ] No | |
| **Área 6: Aplicación de la ley** (polígrafos IA, evaluación pruebas, predicción reincidencia) | [ ] Sí [ ] No | |
| **Área 7: Migración y fronteras** (verificación documentos, evaluación riesgo) | [ ] Sí [ ] No | |
| **Área 8: Justicia y democracia** (asistencia jurídica, influencia electoral) | [ ] Sí [ ] No | |

- [ ] **Sí, encaja en alguna área** -> Pasar al Nodo 6 (verificar excepciones)
- [ ] **No encaja en ninguna** -> Pasar al Nodo 7

---

## Nodo 6: ¿Aplica la excepción del Art. 6.3?

Aun estando listado en el Anexo III, el sistema puede no ser de alto riesgo si cumple AL MENOS UNA condición:

| Condición de excepción | ¿Aplica? |
|------------------------|----------|
| Realiza una tarea procedimental estricta (narrow procedural task) | [ ] Sí [ ] No |
| Mejora el resultado de una actividad humana previamente completada | [ ] Sí [ ] No |
| Detecta patrones de decisión sin sustituir ni influir en la evaluación humana | [ ] Sí [ ] No |
| Realiza una tarea preparatoria para una evaluación relevante del Anexo III | [ ] Sí [ ] No |

**Limitación crítica:** La excepción NO aplica si el sistema realiza profiling (Art. 4.4 RGPD).

- [ ] ¿El sistema realiza profiling? [ ] Sí (la excepción NO aplica) [ ] No

**Decisión:**
- [ ] **Excepción aplica y no hay profiling** -> Riesgo limitado o mínimo. Documentar justificación (obligatoria, disponible para autoridad competente). Pasar al Nodo 7.
- [ ] **Excepción NO aplica** -> **ALTO RIESGO** (vía 2, Art. 6.2). Aplicar todos los requisitos del Título III. Fecha de aplicación: 2 agosto 2026.

---

## Nodo 7: ¿Tiene obligaciones de transparencia? (Art. 50)

| Obligación de transparencia | ¿Aplica? |
|-----------------------------|----------|
| Chatbot/asistente que interactúa con personas (informar que es IA) | [ ] Sí [ ] No |
| Genera deepfakes (imagen, audio, video) que deben etiquetarse | [ ] Sí [ ] No |
| Genera texto para informar al público sobre asuntos de interés público | [ ] Sí [ ] No |
| Sistema de reconocimiento de emociones (informar a las personas expuestas) | [ ] Sí [ ] No |
| Sistema de categorización biométrica (informar a las personas expuestas) | [ ] Sí [ ] No |

- [ ] **Sí, alguna aplica** -> **RIESGO LIMITADO.** Cumplir obligaciones de transparencia del Art. 50. Fecha de aplicación: 2 agosto 2026.
- [ ] **Ninguna aplica** -> Pasar al Nodo 8

---

## Nodo 8: Riesgo mínimo

El sistema no encaja en ninguna categoría anterior.

- [ ] **RIESGO MÍNIMO.** Sin obligaciones específicas del AI Act. Se recomiendan códigos de conducta voluntarios.

---

## Registro de clasificación de sistemas IA

| # | Sistema IA | Proveedor | Rol organización | Clasificación | Artículos aplicables | Fecha aplicación | Responsable |
|---|-----------|-----------|------------------|---------------|---------------------|-----------------|-------------|
| 1 | | | [ ] Proveedor [ ] Implementador | [ ] Prohibido [ ] Alto riesgo [ ] Limitado [ ] Mínimo | | | |
| 2 | | | [ ] Proveedor [ ] Implementador | [ ] Prohibido [ ] Alto riesgo [ ] Limitado [ ] Mínimo | | | |
| 3 | | | [ ] Proveedor [ ] Implementador | [ ] Prohibido [ ] Alto riesgo [ ] Limitado [ ] Mínimo | | | |
| 4 | | | [ ] Proveedor [ ] Implementador | [ ] Prohibido [ ] Alto riesgo [ ] Limitado [ ] Mínimo | | | |
| 5 | | | [ ] Proveedor [ ] Implementador | [ ] Prohibido [ ] Alto riesgo [ ] Limitado [ ] Mínimo | | | |
| 6 | | | [ ] Proveedor [ ] Implementador | [ ] Prohibido [ ] Alto riesgo [ ] Limitado [ ] Mínimo | | | |
| 7 | | | [ ] Proveedor [ ] Implementador | [ ] Prohibido [ ] Alto riesgo [ ] Limitado [ ] Mínimo | | | |
| 8 | | | [ ] Proveedor [ ] Implementador | [ ] Prohibido [ ] Alto riesgo [ ] Limitado [ ] Mínimo | | | |

---

## Aprobación de la clasificación

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Responsable de governance IA | | | |
| DPO | | | |
| Responsable legal | | | |

**Próxima revisión programada:** ___/___/______
(Revisar ante cualquier cambio sustancial en el uso de los sistemas o ante nuevos actos delegados)

---

## Historial de revisiones

| Fecha | Versión | Autor | Cambios |
|-------|---------|-------|---------|
| | 1.0 | | Versión inicial |

---

**Fuente:** Libro "AI Act para PYMEs" (David Moya García, IAcademy Press)
**Referencia:** EU AI Act (Reg. 2024/1689), Arts. 3, 5, 6, 50, Anexos I y III
**Licencia:** CC BY-SA 4.0
