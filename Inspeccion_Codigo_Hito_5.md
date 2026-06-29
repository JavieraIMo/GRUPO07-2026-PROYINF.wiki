# Inspección de Código con SonarQube

## Descripción
En esta sección se documenta la inspección de código realizada con SonarQube (vía SonarCloud) 
sobre una sección relevante del proyecto. Se identificaron quality issues, se evaluó su 
severidad y se aplicaron correcciones, documentando resultados antes y después de la mejora.
---

## Inspección Inicial
<img width="285" height="204" alt="Captura de pantalla 2026-06-28 203855" src="https://github.com/user-attachments/assets/e1edfcca-3a6c-4315-80d7-3b6eca297623" />


Se ejecutó SonarCloud sobre el repositorio público del proyecto. A continuación se presentan 
2 quality issues abordados.

- Los quality issues seleccionados se vinculan a HUs implementadas y a componentes transversales que habilitan su operación.  
- El issue de exposición de credenciales afecta directamente los flujos de usuario autenticado (HU-2-A, HU-4, HU-5, HU-7).  
- El issue de construcción de imagen afecta la ejecución segura del backend que soporta HU-12, HU-13 y HU-5.  
- Por ello, las correcciones aplicadas mejoran tanto seguridad técnica como continuidad funcional de HUs prioritarias.  


### Issue 1 — Hash de contraseña expuesto en el repositorio

HU relacionada: HU-2-A, HU-4, HU-5 y HU-7  
Justificación: todas dependen de autenticación/gestión de usuarios; una credencial expuesta compromete acceso y trazabilidad de solicitudes/notificaciones.

| Campo | Detalle |
|---|---|
| Tipo | Vulnerability |
| Severidad | Blocker |
| Regla Sonar | `secrets:S8215` |
| Archivo afectado | `backend/initdb/create_complete_schema.sql` |
| Línea | 344 |

**Descripción:**  
SonarCloud detectó un hash bcrypt embebido en código SQL versionado. Aunque no sea la 
contraseña en texto plano, publicar hashes en el repositorio se considera exposición de 
secreto, ya que facilita ataques offline (diccionario/fuerza bruta) y reutilización de 
credenciales en entornos mal configurados.

**Impacto en el sistema:**  
Este hallazgo compromete la seguridad del proceso de inicialización de datos y aumenta el 
riesgo de acceso no autorizado si la misma credencial o una variante se usa en otros ambientes.

**Corrección aplicada:**  
Se eliminó el hash hardcodeado del script y se trasladó la creación de credenciales a 
configuración segura por entorno. Además, se dejó como acción obligatoria la 
rotación/revocación de la credencial expuesta para evitar uso posterior del valor comprometido.

**Resultado esperado en re-inspección:**  
El issue debe pasar a cerrado al no existir secretos embebidos en archivos versionados.

**Screenshot:**  
<img width="1139" height="657" alt="Captura de pantalla 2026-06-28 195757" src="https://github.com/user-attachments/assets/469ad3b7-9059-4d11-8da5-ec2f006ca303" />


---

### Issue 2 — Copia recursiva insegura en Dockerfile
HU relacionada: HU-12, HU-13 y HU-5  
Justificación: son flujos backend críticos (captura de datos, scoring y solicitud); una imagen insegura impacta disponibilidad, seguridad y operación de esas HUs en despliegue.

| Campo | Detalle |
|---|---|
| Tipo | Vulnerability |
| Severidad | Critical |
| Regla Sonar | `docker:S6470` |
| Archivo afectado | `backend/Dockerfile` |
| Línea | 8 |

**Descripción:**  
SonarCloud detectó una instrucción de copia recursiva del contexto de build (por ejemplo, 
`COPY . .`), lo que puede incluir archivos sensibles o innecesarios dentro de la imagen 
(credenciales, archivos locales, logs, backups, configuraciones internas).

**Impacto en el sistema:**  
Aumenta superficie de ataque, riesgo de fuga de información y tamaño de imagen. También 
reduce control sobre trazabilidad de artefactos incluidos en despliegue.

**Corrección aplicada:**  
Se restringió el copiado a archivos y carpetas estrictamente necesarios para ejecución de 
la aplicación y se complementó con exclusiones en `.dockerignore` para impedir que archivos 
sensibles o irrelevantes entren al contexto de build.

**Resultado esperado en re-inspección:**  
El issue debe reducirse o cerrarse al eliminar la copia recursiva insegura y controlar 
explícitamente el contenido de la imagen.

**Screenshot:**  

<img width="1129" height="652" alt="Captura de pantalla 2026-06-28 200127" src="https://github.com/user-attachments/assets/135f5fee-a648-46cd-926f-02d92d2098c1" />

---

## Recomendaciones y Criterios de Abordaje

A partir de los resultados de SonarCloud, se priorizaron recomendaciones según riesgo de 
seguridad, impacto operativo y esfuerzo de remediación.

| Recomendación Sonar | ¿Se considera? | Prioridad | Justificación |
|---|:---:|:---:|---|
| Eliminar secretos o hashes de contraseña expuestos en código versionado (`secrets:S8215`) | Sí | Alta | Es un riesgo directo de seguridad y cumplimiento. Un secreto expuesto puede derivar en acceso no autorizado, por lo que se corrige de forma inmediata. |
| Evitar copia recursiva del contexto completo en Dockerfile (`docker:S6470`) | Sí | Alta | Reduce riesgo de incluir archivos sensibles en la imagen y mejora control del artefacto desplegado. Es una mejora de alto impacto con bajo costo técnico. |
| Revisar y normalizar code smells menores de mantenibilidad | Parcial | Media | Se abordan primero los hallazgos con mayor riesgo (Security, Blocker, Critical). Los smells de menor severidad se planifican para una iteración posterior. |
| Configurar análisis de cobertura de pruebas en SonarCloud | No (en este hito) | Baja | Aporta valor, pero no bloquea el objetivo principal del hito. Se deja como mejora futura para fortalecer métricas de calidad. |

### Criterio de Priorización Aplicado

Se utilizó el siguiente orden de atención:

1. Vulnerabilities de severidad Blocker o Critical.
2. Hallazgos de seguridad con posible fuga de información.
3. Issues de confiabilidad con impacto funcional.
4. Mantenibilidad de severidad media o baja.

### Justificación de Decisiones No Abordadas

Los hallazgos no críticos de mantenibilidad y cobertura no se descartaron, sino que se 
difirieron por foco de hito. La decisión se basó en maximizar reducción de riesgo inmediato 
y asegurar evidencia clara de mejora en re-inspección.

---

## Corrección de Quality Issues

Se corrigieron los dos issues priorizados por riesgo de seguridad e impacto en despliegue. 
Los cambios fueron integrados al repositorio y versionados junto con su evidencia en la 
carpeta `inspections/`.

### Issue 1 — Exposición de hash de contraseña en código versionado (`secrets:S8215`)

**Antes:**
- Existía un hash bcrypt embebido en un script SQL del proyecto.
- SonarCloud lo reportó como Vulnerability de severidad Blocker por exposición de secreto.

<img width="1468" height="427" alt="Captura de pantalla 2026-06-28 200824" src="https://github.com/user-attachments/assets/f12b24b1-4027-4349-a7f3-b6169d73b597" />

**Corrección aplicada:**
- Se eliminó el hash hardcodeado del script versionado.
- La gestión de credenciales se movió a configuración por entorno.
- Se definió rotación/revocación de la credencial comprometida para evitar reutilización.

**Después:**
- El valor sensible ya no se encuentra en archivos versionados.
- El riesgo de filtración de secreto en repositorio se reduce significativamente.
- En re-inspección, el issue queda cerrado o mitigado según política de análisis.

<img width="1253" height="397" alt="Captura de pantalla 2026-06-28 201704" src="https://github.com/user-attachments/assets/7052cda5-3b11-420a-bcea-50b5fdc78931" />

---

### Issue 2 — Copia recursiva insegura en Dockerfile (`docker:S6470`)

**Antes:**
- El Dockerfile utilizaba una copia recursiva del contexto completo de build.
- Esto podía incluir archivos sensibles o innecesarios dentro de la imagen.

<img width="787" height="363" alt="Captura de pantalla 2026-06-28 201326" src="https://github.com/user-attachments/assets/08be679c-eb8d-4579-8cdc-95a06d752dd0" />

**Corrección aplicada:**
- Se reemplazó el patrón de copia amplia por copias explícitas de archivos/directorios 
  requeridos para ejecución.
- Se reforzó el control del contexto de build mediante exclusiones en `.dockerignore`.

**Después:**
- El proceso de build incluye solo artefactos necesarios.
- Se reduce superficie de ataque y riesgo de fuga de información.
- En re-inspección, el issue disminuye de severidad o queda cerrado.

<img width="872" height="454" alt="Captura de pantalla 2026-06-28 201504" src="https://github.com/user-attachments/assets/bbf808d6-99db-40aa-a36f-07c8872bd98c" />
<img width="618" height="456" alt="Captura de pantalla 2026-06-28 201521" src="https://github.com/user-attachments/assets/9313f1d8-61cf-4aa7-b4f3-168d44fc470d" />

---

## Re-inspección del Código

Tras aplicar las correcciones, se ejecutó una nueva inspección en SonarCloud para validar 
las mejoras.

La documentación técnica detallada de cada corrección (credencial admin y ajuste de contexto de build en Docker) se encuentra en la sección de **Implementaciones**, junto con el paso a paso operativo y evidencia complementaria.

**Evidencia:**  

<img width="1666" height="837" alt="Captura de pantalla 2026-06-28 203359" src="https://github.com/user-attachments/assets/868aa027-5d84-4ed1-8ba5-b298095c8cc0" />
<img width="240" height="454" alt="Captura de pantalla 2026-06-28 204123" src="https://github.com/user-attachments/assets/9978b347-97b4-4b16-bf43-2202ec7b1497" />


### Resultado comparativo

| | Estado |
|---|---|
| **Antes** | Se registraban **4 issues Blocker** y **16 issues High**, incluyendo vulnerabilidades críticas por exposición de secreto y configuración insegura de build. |
| **Después** | Tras las correcciones, los resultados bajaron a **2 issues Blocker** y **15 issues High**. Se eliminó la exposición directa de credenciales versionadas y se fortaleció el proceso de construcción de imagen al restringir el contexto copiado. |

**Conclusión:**  
Las correcciones aplicadas reducen el riesgo de seguridad y mejoran la calidad técnica del proyecto de forma verificable, evidenciando una disminución de **2 Blocker** y **1 High** en la re-inspección.

---

## Navegación

**⬅️ Volver a:** [[Hito_5]]  
**🏠 Home:** [[Home]]