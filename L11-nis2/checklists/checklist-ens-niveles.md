# Checklist ENS: comparativa de niveles Bajo, Medio y Alto

**Versión:** 1.0 | **Fecha:** ___/___/______
**Organización:** _______________________________________________
**Sistema evaluado:** ___________________________________________
**Responsable de cumplimentación:** _____________________________

> Checklist comparativo de los tres niveles del Esquema Nacional de Seguridad (RD 311/2022). Permite evaluar el nivel correcto para cada sistema de información y verificar las medidas exigidas. Más del 40% de las organizaciones públicas categorizan incorrectamente sus sistemas (CCN-CERT).

---

## Instrucciones de uso

1. Evaluar cada sistema en las 5 dimensiones de seguridad (Sección 1).
2. Determinar el nivel global como el máximo de todas las dimensiones.
3. Verificar las medidas exigidas para el nivel resultante (Sección 2).
4. Revisar la categorización al menos cada 2 años o tras cambio significativo.

---

## Sección 1: Categorización del sistema (CCN-STIC 803/804)

### Evaluación por dimensiones

| Dimensión | Bajo (impacto limitado) | Medio (impacto grave) | Alto (impacto muy grave) | Nivel asignado |
|-----------|-------------------------|------------------------|--------------------------|----------------|
| **Confidencialidad** | No gestiona datos sensibles | Datos personales de ciudadanos | Datos de categorías especiales (salud, menores) | |
| **Integridad** | Información pública, no crítica | Trámites administrativos | Infraestructuras críticas, decisiones legales | |
| **Disponibilidad** | Fallo tolerable horas/días | Interrupción afecta servicios públicos | Fallo compromete servicios esenciales | |
| **Autenticidad** | Verificación básica suficiente | Autenticación fehaciente necesaria | Identificación y autenticación reforzada | |
| **Trazabilidad** | Registros básicos | Auditoría de accesos requerida | Trazabilidad completa con integridad garantizada | |

**Nivel global del sistema:** [ ] Bajo | [ ] Medio | [ ] Alto

> **Regla:** El nivel global es el máximo de los niveles asignados a cada dimensión. Ante la duda entre dos niveles, elegir el superior (criterio conservador del CCN).

**Responsable de la categorización:** _________________________
**Fecha de categorización:** ___/___/______

---

## Sección 2: Medidas de seguridad por nivel

### Marco organizativo (común a todos los niveles)

- [ ] Política de seguridad aprobada por la dirección
- [ ] Normativa de seguridad documentada
- [ ] Procedimientos de seguridad operativos
- [ ] Proceso de autorización de acceso definido

**Responsable:** ___  **Fecha:** ___  **Estado:** [ ] OK | [ ] Parcial | [ ] Pendiente

---

### Control de acceso

| Control | Bajo | Medio | Alto | Estado |
|---------|------|-------|------|--------|
| - [ ] Identificación de usuarios | Obligatorio | Obligatorio | Obligatorio | |
| - [ ] Autenticación simple (usuario/contraseña) | Suficiente | Insuficiente | Insuficiente | |
| - [ ] Autenticación de doble factor en accesos remotos | No exigido | Obligatorio | Obligatorio | |
| - [ ] MFA para todos los accesos | No exigido | No exigido | Obligatorio | |
| - [ ] Revisión periódica de permisos | Recomendado | Obligatorio | Obligatorio (trimestral) | |
| - [ ] Principio de mínimo privilegio | Recomendado | Obligatorio | Obligatorio | |

**Responsable:** ___  **Fecha:** ___  **Estado:** [ ] OK | [ ] Parcial | [ ] Pendiente
**Evidencia:** _________________________________________________

---

### Registro de actividad y auditoría

| Control | Bajo | Medio | Alto | Estado |
|---------|------|-------|------|--------|
| - [ ] Registros de actividad básicos | Obligatorio | Obligatorio | Obligatorio | |
| - [ ] Registros detallados con retención mínima 1 año | No exigido | Obligatorio | Obligatorio | |
| - [ ] Auditoría de trazas con integridad garantizada | No exigido | No exigido | Obligatorio | |
| - [ ] Monitorización continua (SOC o equivalente) | No exigido | No exigido | Obligatorio | |

**Responsable:** ___  **Fecha:** ___  **Estado:** [ ] OK | [ ] Parcial | [ ] Pendiente
**Evidencia:** _________________________________________________

---

### Gestión de incidentes

| Control | Bajo | Medio | Alto | Estado |
|---------|------|-------|------|--------|
| - [ ] Gestión de incidentes reactiva | Suficiente | Insuficiente | Insuficiente | |
| - [ ] Procedimientos de gestión formalizados | No exigido | Obligatorio | Obligatorio | |
| - [ ] Capacidad de detección 24/7 | No exigido | No exigido | Obligatorio | |
| - [ ] Simulacros de incidentes periódicos | No exigido | Recomendado | Obligatorio | |

**Responsable:** ___  **Fecha:** ___  **Estado:** [ ] OK | [ ] Parcial | [ ] Pendiente
**Evidencia:** _________________________________________________

---

### Cifrado y protección de datos

| Control | Bajo | Medio | Alto | Estado |
|---------|------|-------|------|--------|
| - [ ] Cifrado de datos en tránsito (TLS) | Recomendado | Obligatorio | Obligatorio | |
| - [ ] Cifrado de datos en reposo | No exigido | Recomendado | Obligatorio | |
| - [ ] Gestión formal de claves criptográficas | No exigido | Recomendado | Obligatorio | |

**Responsable:** ___  **Fecha:** ___  **Estado:** [ ] OK | [ ] Parcial | [ ] Pendiente
**Evidencia:** _________________________________________________

---

### Seguridad en red y comunicaciones

| Control | Bajo | Medio | Alto | Estado |
|---------|------|-------|------|--------|
| - [ ] Protección de perímetro básica (firewall) | Obligatorio | Obligatorio | Obligatorio | |
| - [ ] Segregación de redes | No exigido | Recomendado | Obligatorio | |
| - [ ] Protección frente a código dañino | Obligatorio | Obligatorio | Obligatorio (con gestión centralizada) | |
| - [ ] IDS/IPS | No exigido | Recomendado | Obligatorio | |

**Responsable:** ___  **Fecha:** ___  **Estado:** [ ] OK | [ ] Parcial | [ ] Pendiente
**Evidencia:** _________________________________________________

---

### Continuidad y copias de seguridad

| Control | Bajo | Medio | Alto | Estado |
|---------|------|-------|------|--------|
| - [ ] Copias de seguridad periódicas | Obligatorio | Obligatorio | Obligatorio | |
| - [ ] Verificación periódica de las copias | Recomendado | Obligatorio | Obligatorio | |
| - [ ] Plan de continuidad documentado | Recomendado | Obligatorio | Obligatorio | |
| - [ ] Pruebas de recuperación ante desastres | No exigido | Recomendado | Obligatorio (anual) | |

**Responsable:** ___  **Fecha:** ___  **Estado:** [ ] OK | [ ] Parcial | [ ] Pendiente
**Evidencia:** _________________________________________________

---

### Pruebas de seguridad

| Control | Bajo | Medio | Alto | Estado |
|---------|------|-------|------|--------|
| - [ ] Escaneos de vulnerabilidades | Recomendado | Obligatorio | Obligatorio (trimestral) | |
| - [ ] Pruebas de penetración | No exigido | Recomendado | Obligatorio (anual) | |
| - [ ] Revisión de configuraciones seguras | Recomendado | Obligatorio | Obligatorio | |

**Responsable:** ___  **Fecha:** ___  **Estado:** [ ] OK | [ ] Parcial | [ ] Pendiente
**Evidencia:** _________________________________________________

---

## Sección 3: Tipo de auditoría requerida

| Nivel | Tipo de auditoría | Periodicidad |
|-------|-------------------|--------------|
| Bajo | Autoevaluación | Continua (sin ciclo formal) |
| Medio | Auditoría formal | Bienal (cada 2 años) |
| Alto | Auditoría formal + certificación | Bienal (cada 2 años) |

- [ ] La auditoría está planificada conforme al ciclo del nivel correspondiente
- [ ] Se utiliza la herramienta PILAR del CCN para la categorización
- [ ] Se reporta el estado de cumplimiento en INES

**Responsable:** ___  **Fecha próxima auditoría:** ___/___/______

---

## Sección 4: Costes de referencia (mercado español 2026)

| Concepto | Nivel Bajo | Nivel Medio | Nivel Alto |
|----------|-----------|-------------|------------|
| Consultoría y gap analysis | 5.000 - 15.000 EUR | 15.000 - 40.000 EUR | 30.000 - 80.000 EUR |
| Implementación de medidas | 3.000 - 10.000 EUR | 20.000 - 60.000 EUR | 50.000 - 200.000 EUR |
| Auditoría | Autoevaluación (interno) | 8.000 - 15.000 EUR | 12.000 - 25.000 EUR |
| Mantenimiento anual | 2.000 - 5.000 EUR | 10.000 - 25.000 EUR | 25.000 - 60.000 EUR |
| **Total primer año** | **10.000 - 30.000 EUR** | **43.000 - 115.000 EUR** | **92.000 - 305.000 EUR** |

---

## Notas

- El ENS es obligatorio para el sector público y proveedores que gestionan sistemas de información para la administración (RD 311/2022).
- Las herramientas CCN (PILAR, INES, LUCIA, microCLAUDIA) son gratuitas para administraciones públicas.
- El cumplimiento del ENS cubre parte sustancial de los requisitos de NIS2 para el sector público.
- Una organización certificada en ISO 27001 tiene entre un 60% y 70% del camino recorrido para el ENS.

---

**Referencia normativa:** Real Decreto 311/2022 (Esquema Nacional de Seguridad). Guías CCN-STIC 803, 804.

**Fuente:** L11 NIS2 para PYMEs, IAcademy Press, 2026. Basado en el capítulo 3.

**Licencia:** CC BY-SA 4.0
