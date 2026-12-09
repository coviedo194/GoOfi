# Instrucciones para agentes - GoOfi

Este es el **único** archivo de instrucciones del repositorio (válido para cualquier agente/arnés). Contiene las reglas vigentes para trabajar en el proyecto. La descripción funcional está en los README.

**GoOfi** es una Power Apps Code App (React, TypeScript y Vite) con una solución de Dataverse y flujos de Power Automate que coordinan la presencialidad en la oficina entre compañeros de trabajo remotos.

## Acciones que el agente no realiza por su cuenta

Solo se ejecutan cuando el desarrollador lo pide expresamente:

- Hacer commit, push, crear tags o publicar releases.
- Desplegar la app (`build-push`, `build-push-regeneratesolution`) o regenerar la solución.
- Cambiar el entorno de Dataverse (tablas, columnas, flujos, roles, variables de entorno). Una petición de cambio en la solución sí autoriza a hacerlo en el entorno fuente indicado por `.env`.
- Editar `solution/package/` para empaquetar e importar: es un snapshot de solo lectura.
- Fijar correos personales, IDs de entorno, app o tenant como valores predeterminados o publicarlos en el repositorio.

## Estilo de documentación

- Redactar todos los archivos Markdown del repositorio como documentación vigente, en presente y como un diseño definido desde cero.
- No incluir historial de desarrollo, errores corregidos, intentos, reversiones, lecciones aprendidas, pasos completados ni comparativas con estados anteriores.
- Describir qué hace el sistema y cómo está organizado, no el proceso seguido para construirlo o modificarlo.
- Mantener explícitas las limitaciones actuales y las mejoras futuras (en `docs/FUTURE_AUTOMATIONS.md`), sin presentar capacidades pendientes como implementadas.
- Reparto: este archivo contiene reglas para agentes; `README.md` describe el producto; `code-app/README.md` el desarrollo; `solution/README.md` la instalación.

## Estructura del repositorio

| Carpeta | Contenido |
|---------|-----------|
| `code-app/` | Código fuente React/Vite/TS y configuración de Power Apps CLI (`power.config.json`). **Es la única carpeta con lógica.** Los comandos `npm`/`pa` se ejecutan desde aquí. Las rutas `src/...` de este documento son relativas a `code-app/`. |
| `solution/` | Solución de Dataverse **descomprimida** en `solution/package/` (snapshot) y scripts en `solution/scripts/`. El `.zip` se publica por **GitHub Releases**. |
| `docs/` | Mejoras pendientes y material de difusión. |

- `solution/scripts/regenerate-solution.ps1` exporta la solución `OVIGIGOF` como no administrada, la desempaqueta en `solution/package/` y sustituye en los flujos la URL real de la app y los correos de `defaultValue` por plantillas. Borra `solution/package/` antes de regenerarlo. Sus pruebas: `pwsh -NoProfile -File solution/scripts/tests/regenerate-solution.Tests.ps1`.
- Releases: con la solución regenerada y en `master`, se lanza la GitHub Action «Release de la solución» (`gh workflow run release-solution.yml`). Empaqueta `solution/package/` y crea la release `vX.X.X.X` con la versión de `Solution.xml`; si ya existe, no hace nada.
- **No commitear** `node_modules/`, `dist/`, `.playwright-mcp/`, `code-app/power.config.json` (IDs locales; plantilla en `power.config.example.json`), `.env` ni archivos `.zip`. `code-app/.power/schemas/` sí se versiona: el código generado lo importa.

## Configuración local para agentes

- Consultar `.env` en la raíz del repositorio para los valores locales de las herramientas. No asumir nombres de perfiles personales ni deducir el entorno fuente a partir del perfil PAC activo.
- `.env` está ignorado por Git; `.env.example` contiene las claves sin valores personales. No guardar contraseñas ni tokens en estos archivos.
- Si falta `.env`, crearlo copiando `.env.example`. Conservar los valores existentes y solicitar al desarrollador únicamente los datos necesarios para la tarea actual.
- `GOOFI_PAC_PROFILE`: nombre de un perfil de `pac auth list` que apunte al entorno fuente **no administrado**. Si falta, solicitarlo antes de regenerar y guardarlo en `.env`.
- El script lee `.env` sin ejecutar su contenido: acepta valores sin comillas o con comillas simples/dobles y comentarios en líneas separadas; no expande variables ni comandos.
- `-PacProfileName` sobrescribe `.env`; `-PacProfileName ''` usa el perfil activo solo cuando el desarrollador lo pide.
- Antes de desplegar o cambiar Dataverse, comprobar que `power.config.json` y el perfil de `GOOFI_PAC_PROFILE` apuntan al mismo entorno.

## Cambios en Dataverse

- Los cambios en la solución (tablas, columnas, formularios, flujos, roles, variables de entorno) se hacen **en el entorno fuente** con `pac`, la Web API o las herramientas de los plugins de Power Platform, y después se regenera el snapshot. Nunca editando `solution/package/`.
- Los componentes nuevos se crean dentro de la solución `OVIGIGOF` (cabecera `MSCRM.SolutionUniqueName` en la Web API).
- Antes de modificar un flujo, guardar una copia de su definición. Validar la definición antes de guardarla y dejar el flujo en el mismo estado (activado o desactivado) en que estaba.
- Tras cambiar Dataverse, avisar al desarrollador de que falta regenerar el snapshot.

## Flujo de trabajo y recordatorios (solo recordar, no ejecutar sin que lo pida)

1. **Tras cambios en `code-app/`** (con o sin cambios en Dataverse): recomendar `npm run build-push-regeneratesolution` desde `code-app/`. Ejecuta lint, incrementa el parche, compila, despliega y regenera `solution/package/` en ese orden; se detiene si falla algún paso. No crea commits ni tags.
2. **Tras cambios solo en Dataverse, o tras un despliegue sin regeneración**: recomendar `pwsh solution/scripts/regenerate-solution.ps1` desde la raíz. No volver a desplegar ni incrementar la versión.
3. **Antes de un `git commit`**: recordar el ciclo pendiente según los puntos anteriores.
4. **Al empezar una sesión**: mirar `git log -1 --format=%cd`. Si pasó una semana o más y hay cambios sin commitear, recordarlo una sola vez por sesión.
5. **Verificación de cambios en la app**: `npm run lint && npm run build` deben pasar sin errores.

## Acceso a datos desde la Code App

- Usar siempre los servicios generados (`src/generated/services/<Tabla>Service.ts`, por ejemplo `Ovg_avisodegofsService.getAll({ filter, select })`). No usar `fetch`, `axios`, MSAL ni la Web API directamente: el SDK de Power Apps gestiona la autenticación y la conexión.
- `src/generated/` es autogenerado y no se edita. Si cambian columnas o se añade una tabla, regenerar con `pa app add data-source --connector dataverse --table <nombre lógico singular>`.
- Todas las consultas de avisos y eventos se filtran por la oficina del usuario (`_ovg_oficina_value eq ${officeId}`) y por `statecode eq 0`. Sin oficina configurada no se consultan.
- `ownerid` es polimórfico (usuario o equipo) y `owneridname` no se devuelve: usar `_owninguser_value` y consultar `systemusers` para el nombre.
- Lookups: asignar con `'<navegación>@odata.bind': '/<entityset>(<id>)'` y vaciar con `'<navegación>@odata.bind': null`; `_<campo>_value` es de solo lectura. Como el tipo generado solo admite string, vaciar requiere una aserción a `Record<string, unknown>`.
- Campos `bit`: Dataverse devuelve `true`/`false`; comprobar `valor === true || valor === 1`.
- Multiselect (`ovg_diasparaavisosautomaticosengof`): el servicio generado serializa y deserializa; en TypeScript es un array de números.
- Privilegios: crear registros con lookups exige **Append** en la tabla origen y **AppendTo** en la destino. Al añadir tablas o lookups, revisar los roles `GOF-Usuarios` y `GOF-Administradores`.

## Modelo de datos (Dataverse)

| Tabla | Nombre lógico (EntitySet) | Campos clave |
|-------|---------------------------|--------------|
| Oficina | `ovg_oficinaparagof` (`ovg_oficinaparagofs`) | `ovg_nombre`; `ovg_permiteeventos` (bit, por defecto 1: si es 0 la app oculta Eventos y no los consulta; si no se puede leer, se asume 1); `ovg_idconversacionteams` (chat de grupo para la alerta de apertura) |
| Aviso | `ovg_avisodegof` (`ovg_avisodegofs`) | `ovg_fecha` (solo fecha); `ovg_oficina` (lookup); `ownerid`; `ovg_creadomedianteregla` (bit) |
| Evento | `ovg_eventoparagof` (`ovg_eventoparagofs`) | `ovg_asunto`; `ovg_fecha` y `ovg_fechahasta` (fecha y hora); `ovg_oficina` (lookup); `ovg_descripcion` (texto enriquecido); `ownerid` = organizador |
| Asistente | `ovg_asistentedeeventoparagof` (`ovg_asistentedeeventoparagofs`) | `ovg_evento` (lookup); `ownerid` = asistente |
| Usuario | `systemuser` (`systemusers`) | `ovg_oficinaparagof` (lookup); `ovg_permisodeaperturadeoficina` (bit, vacío = sin llave); `ovg_diasparaavisosautomaticosengof` (multiselect: Lunes=1 … Viernes=5) |

Roles: `GOF-Usuarios` y `GOF-Administradores`. Los indicadores de apertura de la vista semanal se muestran a quienes tienen el permiso de apertura o el rol de administrador (directo o por equipo); esta visibilidad no sustituye los permisos de Dataverse.

## Flujos de Power Automate

- `(GOF) Crear avisos x reglas`, `(GOF) Recordatorio avisos` y el hijo `(GOF) Notificar error de flujo` forman parte de `OVIGIGOF` y usan referencias de conexión de la solución.
- Los flujos programados mantienen la lógica de negocio en `ScpPrincipal`; las inicializaciones de variables que Power Automate exige en el nivel raíz quedan fuera del scope.
- `ScpError` se ejecuta cuando `ScpPrincipal` falla, agota el tiempo o queda omitido. Llama al hijo con `string(workflow())`, sin reintentos, y finaliza como **Fallido** con independencia del resultado de la notificación.
- El hijo usa `ovg_GOF_Outlook` con una conexión incorporada y envía un correo HTML que identifica GoOfi, el flujo, el entorno y la URL de ejecución. Si no puede notificar, también termina como fallido. No cubre flujos desactivados, fallos del desencadenador ni cancelaciones manuales.

### Variables de entorno

Son variables **de Dataverse** (no del `.env` local). Las definiciones viajan en la solución; los valores actuales son de cada entorno y no se distribuyen. Al cambiar un valor actual, guardar o reactivar el flujo que la usa para que Power Automate actualice su parámetro.

| Variable | Uso |
|----------|-----|
| `ovg_GOF_UrlCanvasApp` | URL de la app en los mensajes de Teams. |
| `ovg_GOF_Hora` | Hora local del recordatorio diario. |
| `ovg_GOF_EmailNotificacionErrores` | Destinatarios de los errores de flujo, separados por `;`. Sin valor predeterminado. |
| `ovg_GOF_EmailsExcluidosNotificaciones` | Correos, separados por `;`, excluidos del recordatorio diario personal. `FiltrarUsuariosExcluidos` los quita del resultado de `GetUsers` antes de `loopUsers`, sin distinguir mayúsculas ni espacios y comparando el correo completo. Su valor predeterminado `;` no excluye a nadie y existe porque Power Automate exige un valor. No afecta al aviso de apertura del chat grupal ni a los listados. |

La exclusión del recordatorio es una decisión de administración: no se expone en la app ni se convierte en una preferencia personal.

## Convenciones de código

- Prefijo de publisher: `ovg_`.
- Componentes React en PascalCase; hooks en camelCase con prefijo `use`; servicios en camelCase.
- Estructura de `src/`: `components/` (UI), `hooks/`, `services/` (lógica sobre los servicios generados), `utils/`, `generated/` (no editar).
- Para reiniciar el estado de un diálogo al abrirlo, el padre lo vuelve a montar con `key`; no sincronizar estado con `setState` dentro de un `useEffect`.
- TypeScript en modo estricto: los imports sin usar rompen la compilación.

## Recursos

- [Power Apps Code Apps](https://learn.microsoft.com/power-apps/maker/code-apps/)
- [Dataverse Web API](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/overview)
- [Fluent UI React](https://react.fluentui.dev/)
- [Power Platform skills](https://github.com/microsoft/power-platform-skills)
