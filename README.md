# Compliance Templates

Plantillas, checklists y frameworks de cumplimiento normativo de los libros de [IAcademy](https://iacedemy.com) y [MalwareIntel](https://malwareintel.es).

## Indice de plantillas

### L02 IA Segura (AI Act + ENS + OWASP)

| # | Archivo | Descripción |
|---|---------|-------------|
| 1 | [checklist-owasp-llm-top10.md](L02-ia-segura/checklists/checklist-owasp-llm-top10.md) | OWASP LLM Top 10: 10 riesgos con controles, evidencias y referencias AI Act/ENS |
| 2 | [checklist-seguridad-ia-produccion.md](L02-ia-segura/checklists/checklist-seguridad-ia-produccion.md) | 20 controles de seguridad para IA en produccion (infra, modelo, datos, acceso, monitorización) |
| 3 | [plantilla-evaluacion-riesgos-ia.md](L02-ia-segura/checklists/plantilla-evaluacion-riesgos-ia.md) | Matriz de evaluación de riesgos de IA (probabilidad x impacto) |
| 4 | [guia-ens-ia.md](L02-ia-segura/checklists/guia-ens-ia.md) | Guía de aplicación del ENS a sistemas de inteligencia artificial |
| 5 | [plantilla-pia-ia.md](L02-ia-segura/checklists/plantilla-pia-ia.md) | Privacy Impact Assessment (PIA) para sistemas de IA |

### L10 AI Act para PYMEs

| # | Archivo | Descripción |
|---|---------|-------------|
| 6 | [checklist-ai-act-clasificacion.md](L10-ai-act/checklists/checklist-ai-act-clasificacion.md) | Arbol de decisión para clasificación de riesgo de sistemas IA (Art. 6, Anexo III) |
| 7 | [checklist-ai-act-alto-riesgo.md](L10-ai-act/checklists/checklist-ai-act-alto-riesgo.md) | Requisitos para sistemas de IA de alto riesgo (Arts. 8-15, Anexo III) |
| 8 | [plantilla-dpia-ia.md](L10-ai-act/checklists/plantilla-dpia-ia.md) | Evaluación de impacto en protección de datos (DPIA) para sistemas de IA |
| 9 | [checklist-transparencia-art50.md](L10-ai-act/checklists/checklist-transparencia-art50.md) | Obligaciones de transparencia del Art. 50 del AI Act |
| 10 | [plan-cumplimiento-6-meses.md](L10-ai-act/checklists/plan-cumplimiento-6-meses.md) | Plan de cumplimiento del AI Act en 6 meses |
| 11 | [registro-sistemas-ia.md](L10-ai-act/checklists/registro-sistemas-ia.md) | Registro centralizado de sistemas de IA de la organización |

### L11 NIS2 para PYMEs

| # | Archivo | Descripción |
|---|---------|-------------|
| 12 | [checklist-nis2-10-medidas.md](L11-nis2/checklists/checklist-nis2-10-medidas.md) | Las 10 medidas mínimas de gestión de riesgos del Art. 21 NIS2 |
| 13 | [checklist-rgpd-12-puntos.md](L11-nis2/checklists/checklist-rgpd-12-puntos.md) | Checklist RGPD de 12 puntos clave (con coordinación NIS2) |
| 14 | [checklist-ens-niveles.md](L11-nis2/checklists/checklist-ens-niveles.md) | Comparativa ENS Bajo/Medio/Alto con medidas por nivel |
| 15 | [plantilla-plan-respuesta-incidentes.md](L11-nis2/checklists/plantilla-plan-respuesta-incidentes.md) | Plan de respuesta a incidentes con plazos NIS2 (24h/72h/1mes) y RGPD |
| 16 | [plantilla-gap-analysis-nis2.md](L11-nis2/checklists/plantilla-gap-analysis-nis2.md) | Gap analysis NIS2 con escala de madurez (0-4) por medida |
| 17 | [guia-ens-vs-iso27001.md](L11-nis2/checklists/guia-ens-vs-iso27001.md) | Crosswalk ENS vs ISO 27001 con correspondencia de controles |

## Estructura

```
compliance-templates-repo/
  L02-ia-segura/
    checklists/          OWASP LLM Top 10, seguridad IA producción, riesgos, ENS, PIA
  L10-ai-act/
    checklists/          Clasificación riesgo, alto riesgo, DPIA, Art.50, plan 6 meses, registro
  L11-nis2/
    checklists/          NIS2 10 medidas, RGPD, ENS niveles, incidentes, gap analysis, ENS vs ISO
```

## Uso

Las plantillas son documentos Markdown editables. Para cada una:

1. Copiar el archivo y renombrarlo con el nombre de tu organización.
2. Rellenar los campos de cabecera (organización, responsable, fecha).
3. Marcar los controles implementados con `[x]`.
4. Documentar evidencias y asignar responsables para los pendientes.
5. Revisar periódicamente segun la frecuencia indicada en cada plantilla.

## Normativa cubierta

- **EU AI Act** (Reglamento 2024/1689): clasificación de riesgo, alto riesgo (Anexo III), transparencia (Art. 50), GPAI
- **NIS2** (Directiva 2022/2555): 10 medidas Art. 21, notificación incidentes Art. 23, gobernanza Art. 20
- **ENS** (RD 311/2022): niveles bajo/medio/alto, 36 familias de medidas, categorización PILAR
- **RGPD** (Reglamento 2016/679): RAT, bases jurídicas, derechos, brechas, DPIA, DPO
- **ISO/IEC 27001:2022**: 93 controles Anexo A, SGSI, crosswalk con ENS
- **OWASP LLM Top 10** (2025): 10 riesgos específicos de modelos de lenguaje

## Autor

David Moya Garcia - [iacedemy.com](https://iacedemy.com) | [riskitera.com](https://riskitera.com)

## Licencia

Este material se distribuye bajo licencia [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

Puedes compartir y adaptar el material para cualquier propósito, incluso comercial, siempre que:
- Atribuyas la autoría a David Moya Garcia / IAcademy Press.
- Distribuyas las obras derivadas bajo la misma licencia CC BY-SA 4.0.
