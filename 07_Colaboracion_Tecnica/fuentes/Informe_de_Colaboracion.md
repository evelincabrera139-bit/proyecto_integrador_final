{{portada:Informe de colaboración técnica|Cuatro aportaciones a dos proyectos y colaboración recibida}}

# Informe de colaboración técnica

## 1. Compañeros y repositorios

| # | Compañero | Repositorio | Proyecto |
|---|---|---|---|
| A | Leonardo Alexander (usuario `cuh512510685-png`) | <https://github.com/cuh512510685-png/Actividades-de-segundo-parcial> | Berserker, tienda ficticia de ropa deportiva (carpeta `BerserkerPatrones`) |
| B | José Manuel Carpio Peña (usuario `ManuelPCMX`) | <https://github.com/ManuelPCMX/ProyectoIntegradorFinal> | SIGSOP-Lab, gestión de solicitudes de soporte técnico de laboratorios (proyecto integrador) |

## 2. Contribuciones

No cuentan los comentarios genéricos, las felicitaciones ni los cambios superficiales. Cada contribución debe
ser técnica: revisión de código, pruebas, defectos, arquitectura, seguridad, refactorización o propuesta de mejora.

### Contribución 1 · Proyecto A

| Campo | Detalle |
|---|---|
| Proyecto y estudiante responsable | Berserker · Leonardo Alexander (usuario `cuh512510685-png`) |
| Problema u oportunidad identificada | Object Pool entregaba la misma bolsa a dos clientes: `liberar()` aceptaba dos veces el mismo objeto y lo duplicaba en la cola. |
| Aportación realizada | Pull Request con la corrección en `PruebaObjectPool.java` y 4 casos de prueba en `PruebasObjectPool.java`. Preparado con apoyo de Claude (IA). |
| Justificación técnica | Un Object Pool debe garantizar un solo usuario por objeto. El pool registra las bolsas prestadas y rechaza las repetidas o ajenas. |
| Resultado obtenido o beneficio esperado | Antes de la corrección pasaba 1 de 4 casos; después, 4 de 4 (ejecución local). Abierto el 17/12/2026, pendiente de revisión del responsable. |
| Enlace directo | <https://github.com/cuh512510685-png/Actividades-de-segundo-parcial/pull/7> |
| Evidencia | `Evidencias/contribucion-1.png` |

### Contribución 2 · Proyecto A

| Campo | Detalle |
|---|---|
| Proyecto y estudiante responsable | Berserker · Leonardo Alexander (usuario `cuh512510685-png`) |
| Problema u oportunidad identificada | La fachada de compra cobraba y enviaba pedidos con cantidad o total negativos (por ejemplo, -3 piezas por -$500). |
| Aportación realizada | Pull Request con la validación en `PruebaFacade.java` y 6 casos de valores límite en `PruebasFacade.java`. Preparado con apoyo de Claude (IA). |
| Justificación técnica | Validar en el punto de entrada (*fail-fast*) evita llamar a inventario, pago y envío con datos inválidos. |
| Resultado obtenido o beneficio esperado | Antes de la corrección pasaba 1 de 6 casos; después, 6 de 6 (ejecución local). Abierto el 17/12/2026, pendiente de revisión del responsable. |
| Enlace directo | <https://github.com/cuh512510685-png/Actividades-de-segundo-parcial/pull/8> |
| Evidencia | `Evidencias/contribucion-2.png` |

### Contribución 3 · Proyecto B

| Campo | Detalle |
|---|---|
| Proyecto y estudiante responsable | SIGSOP-Lab · José Manuel Carpio Peña (usuario `ManuelPCMX`) |
| Problema u oportunidad identificada | Cambiar o restablecer la contraseña no cerraba las sesiones abiertas: quien hubiera entrado con la anterior seguía dentro (tarea #31 de su repositorio). |
| Aportación realizada | Pull Request que cierra las demás sesiones del usuario, con la prueba CP-60 por HTTP. Preparado con apoyo de Claude (IA). |
| Justificación técnica | Seguridad de sesiones (RNF-03 de su SRS): una contraseña nueva debe dejar sin acceso a quien usó la anterior. El cierre está en la capa web, donde viven las sesiones. |
| Resultado obtenido o beneficio esperado | CP-60 fallaba antes del cambio y pasa después; 44 de 44 pruebas aprobadas (ejecución local). **Aprobado e integrado** por el responsable el 17/12/2026, con la comprobación de que la prueba fallaba antes del cambio. |
| Enlace directo | <https://github.com/ManuelPCMX/ProyectoIntegradorFinal/pull/51> |
| Evidencia | `Evidencias/contribucion-3.png` |

### Contribución 4 · Proyecto B

| Campo | Detalle |
|---|---|
| Proyecto y estudiante responsable | SIGSOP-Lab · José Manuel Carpio Peña (usuario `ManuelPCMX`) |
| Problema u oportunidad identificada | El cálculo de minutos hábiles descartaba los segundos de cada día: una solicitud Alta asignada a los 31 minutos, al día siguiente, contaba como 30 y no se marcaba vencida. Además, ninguna prueba combinaba los seis filtros del reporte (tarea #37). |
| Aportación realizada | Issue #50 con el defecto y Pull Request con la corrección en `HorarioAtencion.java` y las pruebas CP-61 y CP-62. Preparado con apoyo de Claude (IA). |
| Justificación técnica | Para no acumular error de redondeo, la duración se suma completa y se convierte a minutos una sola vez, al final. Afectaba a RN-03 y RF-08 de su SRS. |
| Resultado obtenido o beneficio esperado | CP-61 fallaba antes del cambio y pasa después; 45 de 45 pruebas aprobadas (ejecución local). **Aprobado e integrado** por el responsable el 17/12/2026, con la comprobación de que la prueba fallaba antes del cambio. |
| Enlace directo | <https://github.com/ManuelPCMX/ProyectoIntegradorFinal/pull/52> (defecto: <https://github.com/ManuelPCMX/ProyectoIntegradorFinal/issues/50>) |
| Evidencia | `Evidencias/contribucion-4.png` |

## 3. Colaboración recibida en este repositorio

Los compañeros registran sus aportaciones en `07_Colaboracion_Tecnica/Aportaciones_Recibidas.md`, siguiendo
`CONTRIBUTING.md`. Estado al 17/12/2026:

| # | Compañero(a) | Aportación | Enlace | Qué se hizo con ella |
|---|---|---|---|---|
| 1 | José Manuel Carpio Peña (usuario `ManuelPCMX`) | Corrige la compilación en Windows cuando la ruta de la carpeta tiene espacios, y en Git Bash | <https://github.com/evelincabrera139-bit/proyecto_integrador_final/pull/9> | Probada en Windows 11 en una carpeta con espacios (53 de 53 pruebas), aprobada e integrada el 17/12/2026 (SC-08) |
| 2 | José Manuel Carpio Peña (usuario `ManuelPCMX`) | Completa el Javadoc de 10 clases para que el control de calidad del pipeline pase con Java 17 | <https://github.com/evelincabrera139-bit/proyecto_integrador_final/pull/10> | Comprobada en GitHub Actions con Java 17, aprobada e integrada el 17/12/2026 (SC-09); el pipeline quedó en verde |

Capturas: `Evidencias/recibida-1.png` y `Evidencias/recibida-2.png`.

## 4. Reflexión
Aporté a Berserker, de Leonardo Alexander, y a SIGSOP-Lab, de José Manuel Carpio Peña. En Berserker, una misma bolsa
se podía entregar a dos clientes y se aceptaba una compra de -3 piezas. En SIGSOP-Lab, cambiar la contraseña no
cerraba las otras sesiones y una solicitud de 31 minutos se contaba como 30. Me apoyé en Claude para encontrar los
errores y preparar las correcciones y sus pruebas. Envié cuatro Pull Requests: José Manuel
revisó, aprobó e integró los dos suyos; los de Leonardo siguen en revisión al escribir esto. Revisar el código de otras personas me enseñó que un programa puede funcionar bien con sus ejemplos y
fallar con un dato que nadie probó.

En mi proyecto, José Manuel encontró dos problemas que yo no había notado: The Bear no compilaba en Windows si la
carpeta tenía espacios en el nombre, y el pipeline fallaba en GitHub porque Java 17 pide más documentación que la
versión con la que yo lo había revisado. Me envió las dos correcciones y ya están integradas. Con eso entendí por qué sirve que otra
persona pruebe tu proyecto en su propia computadora.
