# Inspección de Código con SonarQube

## Descripción
En esta sección se documenta la inspección de código realizada con SonarQube (vía SonarCloud)
sobre una sección relevante del proyecto. Se identificaron quality issues, se evaluó su 
severidad y se aplicaron correcciones, documentando los resultados antes y después de la mejora.

---

## Inspección Inicial

Se ejecutó SonarCloud sobre el repositorio público del proyecto. A continuación se presentan
2 quality issues identificados durante la inspección.

### Issue 1 — [Nombre o descripción breve del issue]

| Campo | Detalle |
|---|---|
| Tipo | [Bug / Code Smell / Vulnerability / Security Hotspot] |
| Severidad | [Blocker / Critical / Major / Minor / Info] |
| Archivo afectado | `ruta/al/archivo` |
| Línea | XX |

**Descripción:**  
[Explicar qué detectó SonarQube, por qué es un problema y qué impacto puede tener en el sistema.]

**Screenshot:**  
![Issue 1](ruta/al/screenshot_issue1.png)

---

### Issue 2 — [Nombre o descripción breve del issue]

| Campo | Detalle |
|---|---|
| Tipo | [Bug / Code Smell / Vulnerability / Security Hotspot] |
| Severidad | [Blocker / Critical / Major / Minor / Info] |
| Archivo afectado | `ruta/al/archivo` |
| Línea | XX |

**Descripción:**  
[Explicar qué detectó SonarQube, por qué es un problema y qué impacto puede tener en el sistema.]

**Screenshot:**  
![Issue 2](ruta/al/screenshot_issue2.png)

---

## Recomendaciones y Criterios de Abordaje

A partir de los resultados de la inspección, SonarQube entregó las siguientes recomendaciones:

| Recomendación | ¿Se considera? | Justificación |
|---|---|---|
| [Recomendación 1] | Sí / No | [Justificación] |
| [Recomendación 2] | Sí / No | [Justificación] |
| [Recomendación 3] | Sí / No | [Justificación] |

---

## Corrección de Quality Issues

Se corrigieron los issues seleccionados e incorporaron los cambios al repositorio. 
Los resultados versionados se encuentran en la carpeta `inspections/`.

### Cambios realizados

[Describir brevemente qué se modificó en el código para corregir cada issue.]

---

## Re-inspección del Código

Tras aplicar las correcciones, se ejecutó nuevamente SonarQube para verificar la mejora.

**Screenshot re-inspección:**  
![Re-inspección](ruta/al/screenshot_reinspeccion.png)

**Resultado:**  
[Describir los resultados obtenidos tras la re-inspección y comparar con el estado inicial.]

---

## Navegación

** Volver a:** [[Hito_5]]  
** Home:** [[Home]]