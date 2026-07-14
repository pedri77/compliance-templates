# Guía: ENS vs ISO 27001 (crosswalk)

**Versión:** 1.0 | **Fecha:** ___/___/______
**Organización:** _______________________________________________
**Responsable de cumplimentación:** _____________________________

> Guía de correspondencia entre el Esquema Nacional de Seguridad (RD 311/2022) y la norma ISO/IEC 27001:2022. Permite implementar ambos marcos de forma coordinada, reduciendo el esfuerzo entre un 30% y un 40% frente a implementaciones separadas. El 65% de los controles del Anexo A de ISO 27001 tienen correspondencia directa con medidas del ENS (CCN).

---

## 1. Comparativa general

| Aspecto | ENS (RD 311/2022) | ISO/IEC 27001:2022 |
|---------|--------------------|--------------------|
| **Origen** | España (Real Decreto) | Internacional (ISO/IEC) |
| **Obligatoriedad** | Obligatorio para sector público y proveedores | Voluntario (de facto en licitaciones y B2B) |
| **Enfoque** | Prescriptivo (el regulador dice qué hacer) | Basado en riesgos (la organización decide) |
| **Niveles** | Bajo, Medio, Alto | No tiene niveles |
| **Controles** | 36 familias de medidas (3 marcos) | 93 controles Anexo A (4 categorías) |
| **Certificación** | Auditoría ENS (entidades cualificadas) | Organismo acreditado por ENAC |
| **Guías técnicas** | CCN-STIC (gratuitas, prescriptivas) | No hay guías prescriptivas oficiales |
| **Ciclo de auditoría** | Bienal (medio/alto), autoevaluación (bajo) | Trienal con seguimientos anuales |
| **Herramientas oficiales** | PILAR, INES, LUCIA, microCLAUDIA (gratuitas) | No hay herramientas oficiales |
| **Metodología de riesgos** | MAGERIT (recomendada por el CCN) | Libre elección (ISO 31000 compatible) |

---

## 2. Correspondencia de controles (crosswalk)

### Marco organizativo ENS vs ISO 27001

| Medida ENS | Descripción ENS | Control ISO 27001 | Descripción ISO | Correspondencia |
|------------|-----------------|--------------------|-----------------|----|
| org.1 | Política de seguridad | A.5.1 | Políticas de seguridad de la información | Directa |
| org.2 | Normativa de seguridad | A.5.1, A.5.10 | Políticas, uso aceptable de activos | Directa |
| org.3 | Procedimientos de seguridad | A.5.37 | Procedimientos operativos documentados | Directa |
| org.4 | Proceso de autorización | A.5.18 | Derechos de acceso | Parcial |

**Estado de implementación:**
- [ ] org.1 / A.5.1 implementado
- [ ] org.2 / A.5.1, A.5.10 implementado
- [ ] org.3 / A.5.37 implementado
- [ ] org.4 / A.5.18 implementado

---

### Marco operacional ENS vs ISO 27001

| Medida ENS | Descripción ENS | Control ISO 27001 | Descripción ISO | Correspondencia |
|------------|-----------------|--------------------|-----------------|----|
| op.pl.1 | Análisis de riesgos | 6.1.2 | Evaluación de riesgos de seguridad | Directa |
| op.pl.2 | Arquitectura de seguridad | A.8.20 | Seguridad en redes | Parcial |
| op.acc.1 | Identificación | A.5.16 | Gestión de identidades | Directa |
| op.acc.2 | Requisitos de acceso | A.5.15 | Control de acceso | Directa |
| op.acc.3 | Segregación de funciones | A.5.3 | Segregación de funciones | Directa |
| op.acc.4 | Proceso de gestión de derechos de acceso | A.5.18 | Derechos de acceso | Directa |
| op.acc.5 | Mecanismo de autenticación | A.8.5 | Autenticación segura | Directa |
| op.exp.1 | Inventario de activos | A.5.9 | Inventario de activos | Directa |
| op.exp.2 | Configuración de seguridad | A.8.9 | Gestión de configuración | Directa |
| op.exp.3 | Gestión de la configuración | A.8.9 | Gestión de configuración | Directa |
| op.exp.4 | Mantenimiento | A.7.13 | Mantenimiento de equipos | Directa |
| op.exp.5 | Gestión de cambios | A.8.32 | Gestión de cambios | Directa |
| op.exp.6 | Protección frente a código dañino | A.8.7 | Protección contra malware | Directa |
| op.exp.7 | Gestión de incidentes | A.5.24-A.5.28 | Gestión de incidentes de seguridad | Directa |
| op.exp.8 | Registro de actividad | A.8.15 | Registro de eventos | Directa |
| op.exp.9 | Registro de gestión | A.8.15 | Registro de eventos | Parcial |
| op.exp.10 | Protección de claves criptográficas | A.8.24 | Uso de criptografía | Directa |
| op.cont.1 | Análisis de impacto | A.5.29 | Continuidad en disrupciones | Parcial |
| op.cont.2 | Plan de continuidad | A.5.30 | Preparación TIC para continuidad | Directa |
| op.cont.3 | Pruebas periódicas | A.5.30 | Preparación TIC para continuidad | Parcial |
| op.mon.1 | Sistema de detección de intrusión | A.8.16 | Monitorización de actividades | Parcial |
| op.mon.2 | Sistema de métricas | A.5.36 | Cumplimiento de políticas | Parcial |

**Estado de implementación:**
- [ ] Controles operacionales mapeados y verificados
- [ ] Brechas identificadas en el mapping
- [ ] Plan de acción para cubrir brechas

---

### Marco de protección ENS vs ISO 27001

| Medida ENS | Descripción ENS | Control ISO 27001 | Descripción ISO | Correspondencia |
|------------|-----------------|--------------------|-----------------|----|
| mp.if.1 - mp.if.7 | Protección de instalaciones | A.7.1-A.7.14 | Controles físicos | Directa |
| mp.per.1 - mp.per.4 | Gestión del personal | A.6.1-A.6.8 | Controles de personas | Directa |
| mp.eq.1 - mp.eq.3 | Protección de equipos | A.7.8-A.7.10 | Equipos y soportes | Directa |
| mp.com.1 - mp.com.4 | Protección de comunicaciones | A.8.20-A.8.23 | Seguridad en redes | Directa |
| mp.si.1 - mp.si.5 | Protección soportes de información | A.7.10, A.7.14 | Soportes de almacenamiento | Directa |
| mp.sw.1 - mp.sw.2 | Protección de aplicaciones | A.8.25-A.8.31 | Desarrollo seguro | Parcial |
| mp.info.1 - mp.info.6 | Protección de la información | A.5.12-A.5.14 | Clasificación de información | Directa |
| mp.s.1 - mp.s.2 | Protección de servicios | A.5.23 | Seguridad cloud | Parcial |

---

## 3. Medidas ENS sin equivalente directo en ISO 27001

| Medida ENS | Descripción | Nota |
|------------|-------------|------|
| op.pl.3 | Adquisición de nuevos componentes | ISO no prescribe requisitos específicos de adquisición |
| op.pl.4 | Dimensionamiento/gestión de capacidad | A.8.6 es parcial |
| mp.sw.1 (parte) | Uso de productos CCN certificados | Requisito específico ENS sin equivalente ISO |
| op.ext.1 | Contratación y SLAs (específico ENS) | ISO A.5.20 es parcial |
| Perfiles de cumplimiento ENS | Perfiles específicos por tipo de entidad | No existe en ISO |
| Interconexión de sistemas ENS | Requisitos de interconexión entre sistemas ENS | No existe en ISO |
| Uso de herramientas CCN | PILAR, INES, LUCIA obligatorios sector público | No existe en ISO |

---

## 4. Controles ISO 27001 sin equivalente directo en ENS

| Control ISO | Descripción | Nota |
|-------------|-------------|------|
| A.5.7 | Inteligencia de amenazas | ENS no tiene requisito explícito de CTI |
| A.5.23 | Seguridad de servicios cloud | ENS tiene mp.s pero menos detallado |
| A.8.25-A.8.34 | Desarrollo seguro (detallado) | ENS mp.sw es menos granular |
| A.5.8 | Seguridad en gestión de proyectos | No tiene equivalente ENS directo |
| A.8.11 | Enmascaramiento de datos | No tiene equivalente ENS directo |
| A.8.12 | Prevención de fuga de datos (DLP) | No tiene equivalente ENS directo |
| A.8.28 | Codificación segura | ENS mp.sw es más genérico |

---

## 5. Estrategia de implementación dual

### Enfoque recomendado (CCN + mejores prácticas)

1. **Implementar el SGSI de ISO 27001 como base**
   - [ ] Definir el alcance del SGSI
   - [ ] Realizar el análisis de riesgos (compatible con MAGERIT)
   - [ ] Seleccionar controles del Anexo A

2. **Categorizar los sistemas según el ENS usando PILAR**
   - [ ] Evaluar las 5 dimensiones de seguridad por sistema
   - [ ] Determinar el nivel global de cada sistema

3. **Mapear controles ISO a medidas ENS**
   - [ ] Utilizar esta guía para identificar correspondencias
   - [ ] Identificar gaps en ambas direcciones

4. **Implementar medidas ENS adicionales**
   - [ ] Medidas sin equivalente ISO (ver Sección 3)
   - [ ] Herramientas CCN si sector público (PILAR, INES)

5. **Unificar documentación**
   - [ ] Política de seguridad unificada que cubra ambos marcos
   - [ ] Procedimientos con referencia cruzada ENS/ISO
   - [ ] Evidencias compartidas

6. **Planificar auditorías coordinadas**
   - [ ] Ciclo bienal ENS alineado con ciclo trienal ISO
   - [ ] Auditorías internas que cubran ambos marcos simultáneamente

---

## 6. Costes comparativos (mercado español 2026)

| Concepto | ENS (nivel medio) | ISO 27001 | Ambos (coordinado) | Ahorro |
|----------|-------------------|-----------|---------------------|--------|
| Gap analysis | 8.000 - 15.000 EUR | 5.000 - 12.000 EUR | 10.000 - 20.000 EUR | 30-40% |
| Implementación | 20.000 - 60.000 EUR | 15.000 - 50.000 EUR | 25.000 - 75.000 EUR | 30-40% |
| Auditoría | 8.000 - 15.000 EUR | 10.000 - 20.000 EUR | 15.000 - 30.000 EUR | 15-20% |
| Mantenimiento anual | 10.000 - 25.000 EUR | 8.000 - 15.000 EUR | 12.000 - 30.000 EUR | 30-40% |

Una organización con ISO 27001 reduce entre un 40% y un 60% el esfuerzo de implementar el ENS.

---

## 7. Checklist de decisión: qué certificación necesitas

### Solo ENS

- [ ] Eres administración pública
- [ ] Eres proveedor exclusivo del sector público
- [ ] No necesitas credenciales internacionales

### Solo ISO 27001

- [ ] Eres empresa privada sin relación con el sector público
- [ ] Necesitas reconocimiento internacional
- [ ] Tus clientes exigen ISO 27001

### Ambos

- [ ] Trabajas con sector público y clientes privados
- [ ] Licitas en concursos públicos que exigen ISO 27001
- [ ] Operas en sectores regulados (fintech, salud, telecomunicaciones)
- [ ] Quieres la máxima cobertura regulatoria (ENS + ISO cubre gran parte de NIS2)

---

## 8. Relación con NIS2

| Requisito NIS2 (Art. 21) | ENS | ISO 27001 |
|---------------------------|-----|-----------|
| Análisis de riesgos | op.pl.1 (MAGERIT) | 6.1.2, A.5.31 |
| Gestión de incidentes | op.exp.7 | A.5.24-A.5.28 |
| Continuidad de negocio | op.cont.1-3 | A.5.29-A.5.30 |
| Cadena de suministro | op.ext.1-2 | A.5.19-A.5.22 |
| Gestión de vulnerabilidades | op.exp.5 | A.8.8 |
| Evaluación de eficacia | op.mon.2 | 9.1 (evaluación del desempeño) |
| Formación | mp.per.3-4 | A.6.3 |
| Criptografía | op.exp.10, mp.com.3 | A.8.24 |
| Control de acceso | op.acc.1-5 | A.5.15-A.5.18, A.8.2-A.8.5 |
| MFA | op.acc.5 (nivel alto) | A.8.5 |

> El cumplimiento coordinado de ENS + ISO 27001 cubre la mayor parte de los requisitos de NIS2, quedando pendientes: plazos de notificación específicos (24h/72h/1mes), responsabilidad de la dirección (Art. 20) y seguridad de la cadena de suministro con el nivel de detalle de NIS2.

---

## Notas

- El mapping oficial entre ENS e ISO 27001 está disponible en las guías CCN-STIC 800 (gratuitas para administraciones públicas).
- ISO 27001 es reconocida globalmente. El ENS tiene reconocimiento limitado fuera de España.
- Un mismo auditor puede no cubrir ambas certificaciones: ISO requiere ENAC, ENS acepta auditores del sector público.

---

**Referencia normativa:** RD 311/2022 (ENS), ISO/IEC 27001:2022, Directiva (UE) 2022/2555 (NIS2). Guías CCN-STIC 800.

**Fuente:** L11 NIS2 para PYMEs, IAcademy Press, 2026. Basado en el capítulo 9.

**Licencia:** CC BY-SA 4.0
