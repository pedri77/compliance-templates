# Checklist de seguridad de IA en producción

**Versión:** 1.0 | **Fecha:** ___/___/______
**Organización:** _______________________________________________
**Sistema IA evaluado:** ________________________________________
**Responsable de seguridad:** ___________________________________

> Checklist para validar la seguridad de un sistema de inteligencia artificial antes y durante su despliegue en producción. Cubre infraestructura, modelo, datos, acceso y monitorización.

---

## 1. Seguridad de la infraestructura

| Estado | Control | Responsable | Fecha | Evidencia |
|--------|---------|-------------|-------|-----------|
| - [ ] | El endpoint de inferencia del LLM es accesible solo desde la red interna (no expuesto a internet directamente) | | | |
| - [ ] | TLS 1.3 activo en todas las comunicaciones entre servicios | | | |
| - [ ] | mTLS implementado entre el backend y el endpoint de inferencia | | | |
| - [ ] | Los pesos del modelo están cifrados en reposo (AES-256 o equivalente) | | | |
| - [ ] | Los volumes de almacenamiento del vector store están cifrados (LUKS o equivalente) | | | |
| - [ ] | Los secretos y API keys se gestionan mediante secrets manager (no en .env en producción) | | | |
| - [ ] | Segregación de red entre el entorno de inferencia y otros servicios | | | |
| - [ ] | Backups cifrados con GPG antes de transferir a almacenamiento externo | | | |
| - [ ] | Certificados TLS con auto-renewal configurado (Let's Encrypt/Caddy) | | | |

---

## 2. Soberanía de datos (ENS Alto / NIS2)

| Estado | Control | Responsable | Fecha | Evidencia |
|--------|---------|-------------|-------|-----------|
| - [ ] | Ningún dato sensible de cliente sale de la infraestructura controlada (UE) | | | |
| - [ ] | La inferencia LLM se realiza en infraestructura self-hosted, no en APIs externas con datos sensibles | | | |
| - [ ] | Los logs de operaciones se almacenan exclusivamente en servidores UE | | | |
| - [ ] | Los embeddings no contienen PII reversible | | | |
| - [ ] | El enriquecimiento de IOCs se hace solo con hashes, no con payloads completos | | | |
| - [ ] | Existe inventario de flujos de datos que identifica qué sale de la infraestructura controlada | | | |

---

## 3. Seguridad del modelo

| Estado | Control | Responsable | Fecha | Evidencia |
|--------|---------|-------------|-------|-----------|
| - [ ] | El modelo ha sido evaluado contra ataques de prompt injection (directo e indirecto) | | | |
| - [ ] | Se han realizado pruebas de red teaming sobre el sistema IA | | | |
| - [ ] | Existe un system prompt robusto con límites claros de comportamiento | | | |
| - [ ] | Las salidas del modelo se sanitizan antes de uso en sistemas downstream | | | |
| - [ ] | Se ha verificado la integridad del modelo descargado (checksums) | | | |
| - [ ] | El modelo no tiene acceso directo a bases de datos de producción sin capa intermedia | | | |
| - [ ] | Se han documentado las limitaciones conocidas del modelo | | | |

---

## 4. Control de acceso y autenticación

| Estado | Control | Responsable | Fecha | Evidencia |
|--------|---------|-------------|-------|-----------|
| - [ ] | Autenticación requerida para acceder al endpoint de inferencia | | | |
| - [ ] | Rate limiting configurado por usuario, sesión e IP | | | |
| - [ ] | MFA habilitado para acceso administrativo a la infraestructura IA | | | |
| - [ ] | Principio de mínimo privilegio aplicado a las herramientas/plugins del agente | | | |
| - [ ] | Rotación periódica de API keys y credenciales de acceso al modelo | | | |
| - [ ] | Control de acceso basado en roles (RBAC) para diferentes niveles de interacción con el sistema IA | | | |

---

## 5. Monitorización y observabilidad

| Estado | Control | Responsable | Fecha | Evidencia |
|--------|---------|-------------|-------|-----------|
| - [ ] | Trazas OpenTelemetry activas en todas las tool calls de agentes | | | |
| - [ ] | Métricas de latencia y consumo de tokens exportadas y monitorizadas | | | |
| - [ ] | Alertas configuradas para circuit breakers, timeouts HITL y VRAM | | | |
| - [ ] | Logs de auditoría que registran quién consultó qué al modelo y cuándo | | | |
| - [ ] | Dashboard de monitorización del sistema IA accesible para el equipo de seguridad | | | |
| - [ ] | Retención de logs operacionales: mínimo 90 días | | | |
| - [ ] | Retención de logs de auditoría: mínimo 5 años (requisito ENS Alto) | | | |
| - [ ] | Trazas de agentes: retención mínima 90 días | | | |

---

## 6. Supervisión humana (HITL)

| Estado | Control | Responsable | Fecha | Evidencia |
|--------|---------|-------------|-------|-----------|
| - [ ] | Definidos los checkpoints HITL para acciones de alto impacto | | | |
| - [ ] | El sistema permite a un humano ignorar o revertir decisiones del modelo | | | |
| - [ ] | Existe un botón de parada o kill switch para detener el sistema IA | | | |
| - [ ] | Las personas asignadas a supervisión tienen formación sobre las capacidades y limitaciones del sistema | | | |
| - [ ] | Las acciones destructivas o irreversibles requieren aprobación humana explícita | | | |

---

## 7. Gestión de incidentes IA

| Estado | Control | Responsable | Fecha | Evidencia |
|--------|---------|-------------|-------|-----------|
| - [ ] | Existe un procedimiento de respuesta a incidentes específico para sistemas IA | | | |
| - [ ] | Definidos los criterios para clasificar un incidente como "grave" (art. 73 AI Act) | | | |
| - [ ] | Canal de notificación de incidentes configurado con la autoridad competente | | | |
| - [ ] | Procedimiento de rollback del modelo a versión anterior en caso de comportamiento anómalo | | | |
| - [ ] | Simulacros de incidentes IA realizados al menos anualmente | | | |

---

## 8. Privacidad y protección de datos

| Estado | Control | Responsable | Fecha | Evidencia |
|--------|---------|-------------|-------|-----------|
| - [ ] | EIPD (Evaluación de Impacto en Protección de Datos) realizada para el sistema IA | | | |
| - [ ] | Base jurídica del tratamiento de datos documentada | | | |
| - [ ] | Mecanismo de ejercicio de derechos (acceso, rectificación, supresión) operativo | | | |
| - [ ] | Política de retención de datos implementada con auto-purge | | | |
| - [ ] | Datos de entrenamiento revisados para eliminar PII innecesario | | | |
| - [ ] | Endpoint de borrado RGPD operativo (/api/v1/gdpr/erasure o equivalente) | | | |

---

## Resumen de estado

| Sección | Controles | Implementados | Pendientes | % |
|---------|-----------|---------------|------------|---|
| Infraestructura | 9 | | | |
| Soberanía de datos | 6 | | | |
| Seguridad del modelo | 7 | | | |
| Control de acceso | 6 | | | |
| Monitorización | 8 | | | |
| Supervisión humana | 5 | | | |
| Gestión de incidentes | 5 | | | |
| Privacidad | 6 | | | |
| **TOTAL** | **52** | | | |

---

## Aprobación para paso a producción

| Rol | Nombre | Firma | Fecha |
|-----|--------|-------|-------|
| Responsable de seguridad | | | |
| DPO | | | |
| CTO / Responsable técnico | | | |
| Responsable de compliance | | | |

**Decisión:** [ ] APROBADO para producción [ ] APROBADO con condiciones [ ] NO APROBADO

**Condiciones (si aplica):** _______________________________________________

---

## Historial de revisiones

| Fecha | Versión | Autor | Cambios |
|-------|---------|-------|---------|
| | 1.0 | | Versión inicial |

---

**Fuente:** Libro "IA Segura: AI Act + ENS + OWASP" (David Moya García, IAcademy Press)
**Referencia:** AI Act (Reg. 2024/1689), ENS (RD 311/2022), NIS2 (Dir. 2022/2555), RGPD (Reg. 2016/679)
**Licencia:** CC BY-SA 4.0
