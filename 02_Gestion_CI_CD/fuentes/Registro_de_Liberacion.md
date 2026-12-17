{{portada:Registro de liberación|Gestión de CI/CD · Liberación}}

# Registro de liberación

## 1. Versión liberada

| Campo | Valor |
|---|---|
| Producto | The Bear · Sistema de cafetería |
| Versión | 1.0.0 |
| Tipo | Primera versión (MAJOR) |
| Etiqueta Git | `v1.0.0` |
| Commit liberado | `ddbc669f6715c504cf85c75c358f4de9a5e6b4fe` |
| URL de la Release | <https://github.com/evelincabrera139-bit/proyecto_integrador_final/releases/tag/v1.0.0> |
| Ejecución del pipeline | <https://github.com/evelincabrera139-bit/proyecto_integrador_final/actions/runs/50126718040> (7 etapas en verde) |
| Fecha | 17/12/2026 |
| Responsable | Evelin Cabrera Cabello |

## 2. Contenido
Ver `Registro_de_Cambios/CHANGELOG.md`, sección 1.0.0: RF-01 a RF-13, refactorización State, cambio de
contraseñas y pipeline CI/CD.

## 3. Artefactos y verificación

| Artefacto | SHA-256 |
|---|---|
| thebear-cafeteria-1.0.0.jar | `fbaa9645e0679bc7fbc68f6fc1733ade73afd694b05d7af2aadd677c58a1018a` |
| thebear-cafeteria-1.0.0.zip | `bfe43d92d961b83a4cf924f54f227af086e2c3eff6198a88eb88d6eda75aa112` |

> Los SHA-256 cambian en cada construcción porque el JAR incluye fechas; por eso se registran los de la Release.

## 4. Calidad verificada antes de liberar

| Verificación | Resultado local (16/12/2026) | Resultado en GitHub Actions |
|---|---|---|
| Compilación sin advertencias | OK | OK (17/12/2026) |
| Pruebas automatizadas | 53/53 en verde | 53/53 en verde |
| Controles de calidad y seguridad | 6/6 OK | 6/6 OK |
| Prueba de humo del paquete | OK | OK, en empaquetado, despliegue y operación |
| Simulacro de respaldo y reversión | OK | Reversión manual OK ([ejecución](https://github.com/evelincabrera139-bit/proyecto_integrador_final/actions/runs/50127119399)); el respaldo solo se probó en local |
| Prueba de usabilidad con usuario (CP-21) | Falló: 5 min reportados el 17/12/2026 (meta ≤ 3); DEF-07 | — |

## 5. Defectos conocidos en esta versión

{{tabla:defectos_conocidos}}

## 6. Aprobación de la liberación

<table class="firma">
<tr><th>Rol</th><th>Nombre</th><th>Decisión</th><th>Fecha</th></tr>
<tr><td>Responsable técnico (estudiante)</td><td>Evelin Cabrera Cabello</td><td>Liberar</td><td>17/12/2026</td></tr>
<tr><td>Usuario / aceptación</td><td colspan="3">Sin aceptación formal de un usuario externo. Aceptada con observaciones por la estudiante: CP-21 no cumplida (DEF-07)</td></tr>
</table>
