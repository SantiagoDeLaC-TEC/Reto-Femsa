# Instructivo: dashboard de alertas de inventario (Kardex vs. Balanza)

FEMSA Salud Chile · FCV

Este instructivo explica cómo dejar funcionando el dashboard en los sistemas de FEMSA y cómo actualizarlo cada mes. No requiere programar: todo se hace con archivos Excel en SharePoint y con Power BI.

- **Configuración inicial:** se hace una sola vez (secciones 1 a 6), y toma alrededor de una hora.
- **Actualización mensual:** toma unos minutos (sección 7).

---

## Contenido de la carpeta del proyecto

| Elemento | Qué es |
| --- | --- |
| `powerbi/AlertasInventario.pbip` | El archivo que se abre en Power BI Desktop |
| `powerbi/AlertasInventario.Report/` y `powerbi/AlertasInventario.SemanticModel/` | Las páginas, el modelo y los cálculos del dashboard. **Deben quedar junto al `.pbip`, sin moverlas ni renombrarlas** |
| `templates/Parametros.xlsx` | Tabla con los umbrales de las alertas (90 y 180 días, 5 %, etc.) |
| `templates/formats/` | Archivos de ejemplo con el formato exacto que debe tener cada insumo |
| `tests/frontier_cases/` | Datos inventados para probar las reglas (opcional) |
| `docs/` | Plan de trabajo, reglas de negocio y documentación del proyecto |

---

## 1. Requisitos

1. **Power BI Desktop actualizado**, en una computadora con Windows. Si en *Archivo > Opciones y configuración > Opciones > Características en vista previa* aparecen estas opciones, actívenlas y reinicien Power BI:
   - Guardar como proyecto de Power BI (.pbip).
   - Almacenar el modelo semántico en formato TMDL.
   - Almacenar informes en formato PBIR.
2. **Una cuenta de FEMSA con acceso al sitio de SharePoint** donde estarán los archivos.
3. **Licencia de Power BI** que permita publicar y compartir (Pro, Premium por usuario, o un área de trabajo en capacidad Premium o Fabric).
4. **Una persona responsable del dashboard**: actualizará los archivos cada mes y recibirá los avisos si la actualización falla. Debe ser alguien de planta, porque la actualización automática queda ligada a su cuenta.

---

## 2. Preparar la carpeta en SharePoint

En un sitio de SharePoint de FEMSA, creen una carpeta principal (el nombre es libre; en este instructivo la llamamos `Inventarios`) con esta estructura:

```
Inventarios/
├── Kardex/          kardex_2026-01.xlsx, kardex_2026-02.xlsx, …
├── Balanza/         balanza_2026-01.xlsx, balanza_2026-02.xlsx, …
├── TipoCambio/      tipo_cambio_clp_mxn.xlsx
└── Parametros/      Parametros.xlsx
```

Los nombres de las subcarpetas deben ser **exactamente** esos: con mayúscula inicial, sin acentos y sin espacios.

Den acceso a la carpeta solo a quienes lo necesiten.

---

## 3. Reglas de los archivos

El dashboard encuentra y lee los archivos por su nombre y su formato. Si una regla no se cumple, la actualización falla con un mensaje (ver sección 9) o el mes no aparece.

### Kardex: un archivo por mes

- **Nombre:** `kardex_AAAA-MM.xlsx`, por ejemplo `kardex_2026-08.xlsx` para agosto de 2026. Todo en minúsculas, con guion bajo y guion medio.
- **Hoja:** el archivo debe tener una hoja llamada **DETALLE KARDEX**. Puede tener otras hojas; se ignoran.
- **Encabezados:** en la primera fila de esa hoja, con **los mismos nombres de columna** que el archivo de ejemplo de `templates/formats/`. Si una columna cambia de nombre, la actualización falla.
- **Columnas extra:** se permiten (por ejemplo, columnas calculadas a mano); el dashboard las ignora y recalcula todo por su cuenta.
- **Filas de total o vacías al final:** se permiten; se descartan solas.

### Balanza: un archivo por mes

- **Nombre:** `balanza_AAAA-MM.xlsx`, por ejemplo `balanza_2026-08.xlsx`.
- **Formato:** el informe de balance de comprobación de 8 columnas, igual al de `templates/formats/`:
  - Puede tener filas de título arriba.
  - El encabezado empieza en la fila donde la columna A dice **Cuenta**.
  - El **Débito y Crédito de Balance** deben estar en las columnas **E y F**.
- **La cuenta de existencias** (hoy `CTA_000184`) debe aparecer una sola vez. Su código se toma de `Parametros.xlsx`.

### Tipo de cambio: un solo archivo para todos los meses

- **Nombre:** `tipo_cambio_clp_mxn.xlsx`. **No lleva fecha.**
- **Contenido:** el valor en **pesos mexicanos por cada peso chileno** (alrededor de 0.02), en una hoja llamada **Consulta**, con la fecha en la columna A y el valor en la columna B, debajo de una fila que diga **Fecha**.
- **Cada mes se reemplaza el archivo** por una versión que incluya el mes nuevo. No suban un segundo archivo a la carpeta.
- Si la serie es diaria, el dashboard toma el último día de cada mes (tipo de cambio de cierre).

### Parámetros

`Parametros.xlsx` contiene una **tabla de Excel llamada `Parametros`** con las columnas `parametro`, `valor`, `unidad` y `descripcion`. Usen como base la copia de `templates/`. La sección 8 explica cómo modificarla.

---

## 4. Conectar el dashboard al SharePoint de FEMSA

1. Abran `powerbi/AlertasInventario.pbip` con doble clic. La primera vez se abre **sin datos**; es normal.
2. En la cinta **Inicio**, abran la flecha de **Transformar datos** y elijan **Editar parámetros**:
   - **RutaSharePoint:** la dirección del **sitio**, hasta su nombre y nada más. Ejemplo: `https://femsa.sharepoint.com/sites/Contraloria`. Sin `/Shared Documents/…`, sin `?…` al final, y sin usar enlaces de "Compartir" o "Copiar vínculo".
   - **CarpetaRaiz:** la ruta de la carpeta principal dentro de la biblioteca de documentos, **terminada en `/`**. Ejemplo: `Inventarios/`. Si la carpeta está dentro de otra (por ejemplo, la carpeta de un canal de Teams), inclúyanla: `General/Inventarios/`.
3. **Borren las credenciales anteriores:** *Archivo > Opciones y configuración > Configuración del origen de datos*. Si aparece algún SharePoint que no sea el de FEMSA, selecciónenlo y elijan **Borrar permisos**.
4. En **Inicio**, hagan clic en **Actualizar**. Cuando lo pida, elijan **Cuenta de organización** e inicien sesión con su cuenta de FEMSA.
5. **Nivel de privacidad:** en *Configuración del origen de datos*, seleccionen el SharePoint de FEMSA > **Editar permisos** > **Nivel de privacidad: Organizacional**.

**¿No saben qué poner en CarpetaRaiz?** En *Transformar datos*, seleccionen la consulta `Archivos_SharePoint`, busquen un archivo del Kardex y miren la columna **Folder Path**. `CarpetaRaiz` es el tramo que queda entre la biblioteca de documentos y `Kardex/`. Copien el texto tal como aparece ahí: la biblioteca puede llamarse "Shared Documents" aunque en el navegador diga "Documentos".

---

## 5. Validar que todo cargó bien

Después de la primera actualización:

1. **Indicador de la página 1:** en la esquina superior derecha debe decir **"Datos validados"**. Si dice "Revisar página de control", vean la sección 9.
2. **Meses:** el filtro **Periodo** debe mostrar todos los meses cargados, y la opción "Último mes" debe corresponder al más reciente.
3. **Comparación con los archivos:** para uno o dos meses, comparen contra los Excel originales:
   - La **valorización del Kardex** (página 1) contra la suma de la columna de valorización de ese mes.
   - El **saldo de la balanza** contra el Débito menos el Crédito de Balance de la cuenta de existencias.

Si estas tres revisiones están bien, la conexión quedó correcta.

---

## 6. Publicar y programar la actualización automática

1. En Power BI Desktop: **Inicio > Publicar** y elijan un área de trabajo de FEMSA.
2. En Power BI Service (app.powerbi.com), abran el área de trabajo y, en el **modelo semántico** `AlertasInventario`, entren a **Configuración**:
   - **Credenciales del origen de datos:** editen las del SharePoint, elijan **OAuth2**, inicien sesión con la cuenta de la persona responsable y elijan nivel de privacidad **Organizacional**.
   - **Actualización programada:** actívenla, por ejemplo diaria en la madrugada. No se necesita puerta de enlace (gateway), porque SharePoint está en la nube.
   - **Notificaciones de error:** que lleguen a la persona responsable.
3. **Compartir con los usuarios:** lo más ordenado es publicar una **aplicación** desde el área de trabajo y dar acceso a quienes deben consultarla.
4. **Opcional:** una **suscripción por correo** a la página "Resumen del cierre", para recibirla después de cada actualización.

---

## 7. Actualización mensual

Cada mes, después del cierre:

1. **Suban a SharePoint** el Kardex y la balanza del mes, con su nombre correcto:
   - `Kardex/kardex_AAAA-MM.xlsx`
   - `Balanza/balanza_AAAA-MM.xlsx`
2. **Reemplacen** `TipoCambio/tipo_cambio_clp_mxn.xlsx` por la versión que ya incluya el tipo de cambio de cierre del mes nuevo.
3. **Actualicen:** esperen la actualización programada o, en Power BI Service, en el modelo semántico elijan **Actualizar ahora**.
4. **Revisen la página 1:** el indicador debe decir **"Datos validados"** y el título debe mostrar el mes nuevo ("Cierre de ago. 2026").

No hay que modificar nada en Power BI: el mes nuevo aparece solo y el filtro "Último mes" pasa automáticamente a él.

**Para corregir un mes anterior:** reemplacen su archivo por la versión corregida, con el mismo nombre, y actualicen. El dashboard recalcula ese mes. Las cifras de ese mes cambiarán respecto de lo que se vio antes; el historial de versiones de SharePoint permite saber qué archivo cambió y cuándo.

---

## 8. Cambiar los umbrales de las alertas

Los umbrales están en `Parametros/Parametros.xlsx`, no dentro del dashboard. Para cambiar uno, editen la columna `valor` en SharePoint y actualicen el dashboard.

| parametro | Valor actual | Qué controla |
| --- | --- | --- |
| dias_verde | 90 | Verde si los días desde la última compra son 90 o menos |
| dias_rojo | 180 | Rojo si son más de 180; Ámbar entre 91 y 180 |
| dias_proximo_rojo | 150 | "Próximo a Rojo" entre 151 y 180 días |
| tol_conciliacion | 0.001 | Conciliado si la diferencia Kardex vs. Balanza es de 0.1 % o menos |
| tol_valorizacion | 1 | Alerta si la valorización difiere de stock × costo en más de 1 CLP |
| tol_conversion | 0.000001 | Margen para considerar que el factor de conversión es 1 |
| umbral_variacion | 0.05 | Revisar si el saldo cambia 5 % o más contra el mes anterior |
| pareto_pct | 0.8 | Porcentaje del Pareto de productos en Rojo |
| cuenta_existencias | CTA_000184 | Cuenta de la balanza que se concilia contra el Kardex |

Cuidados:

- **No cambien la columna `parametro`** ni el nombre de la tabla: el dashboard busca los valores por ese nombre.
- **Porcentajes en decimal:** 5 % se escribe `0.05`, no `5`.
- **`dias_proximo_rojo` depende de `dias_rojo`:** si cambian `dias_rojo`, ajusten este a 30 días menos.
- **El cambio aplica a todos los meses**, no solo a los nuevos. Anoten la fecha del cambio, porque las cifras ya presentadas no coincidirán con las nuevas.

---

## 9. Si algo falla

### Mensajes de error al actualizar

| Mensaje | Causa probable | Qué hacer |
| --- | --- | --- |
| "Se esperaba exactamente un archivo Parametros.xlsx" | El archivo no está en `Parametros/`, tiene otro nombre, o `CarpetaRaiz` está mal | Revisen el nombre, la carpeta y que `CarpetaRaiz` termine en `/` |
| "La clave no coincidió con ninguna fila de la tabla" | `Parametros.xlsx` no tiene una tabla de Excel llamada `Parametros`, o falta un parámetro | En Excel: *Diseño de tabla > Nombre de la tabla* = `Parametros`; revisen que estén todos los parámetros de la sección 8 |
| "El archivo no tiene la hoja DETALLE KARDEX" | Un Kardex trae la hoja con otro nombre | Renombren la hoja en ese archivo |
| "No se encontró la columna …" | Un Kardex trae un encabezado distinto | Corrijan el encabezado para que sea igual al archivo de ejemplo |
| "No se encontró la fila 'Cuenta' en la balanza" | La balanza no tiene "Cuenta" en la columna A del encabezado | Comparen el archivo con el ejemplo de `templates/formats/` |
| "La balanza no tiene las columnas de Balance donde se esperan" | El Débito y Crédito de Balance no están en las columnas E y F | Ajusten el formato al del ejemplo |
| "El archivo no tiene la hoja Consulta" | El tipo de cambio trae la hoja con otro nombre | Renombren la hoja |
| "No se encontró la fila 'Fecha' en el tipo de cambio" | Cambió el formato del archivo de tipo de cambio | Comparen con el archivo de ejemplo |
| "Se esperaba exactamente un archivo tipo_cambio_clp_mxn.xlsx" | Hay dos archivos de tipo de cambio en la carpeta, o el nombre cambió | Dejen solo uno, con ese nombre |
| Un error que menciona "Formula.Firewall" | Niveles de privacidad distintos entre orígenes | Pongan el SharePoint en nivel **Organizacional** (sección 4, paso 5, y sección 6) |
| Error de credenciales en Power BI Service | La sesión expiró o la cuenta perdió acceso al SharePoint | Vuelvan a iniciar sesión en *Credenciales del origen de datos* |

### El indicador dice "Revisar página de control"

La actualización terminó, pero algo en los datos no está completo. Las causas posibles:

| Problema | Qué revisar |
| --- | --- |
| Un mes sin balanza, o con la cuenta de existencias repetida | Que exista `balanza_AAAA-MM.xlsx` para cada Kardex y que la cuenta aparezca una sola vez |
| Un mes sin tipo de cambio | Que `tipo_cambio_clp_mxn.xlsx` incluya ese mes |
| Tipo de cambio igual o mayor a 1 | El archivo viene en pesos chilenos por peso mexicano (alrededor de 50), al revés de lo esperado. Pidan la serie en pesos mexicanos por peso chileno |
| Registros con periodo inconsistente | Un archivo tiene el nombre de un mes y los datos de otro. Revisen que el nombre corresponda al contenido |
| Registros sin categoría | No debería ocurrir. Si aparece, revisen si cambió el formato de las fechas del Kardex |

### Otros problemas

- **Un mes no aparece en el filtro Periodo:** el nombre del archivo del Kardex no sigue el formato `kardex_AAAA-MM.xlsx`, o está en otra carpeta.
- **Los montos en MXN de un mes salen vacíos:** falta ese mes en el archivo de tipo de cambio.
- **La actualización tarda cada vez más:** es normal que crezca con los meses, porque cada actualización lee todos los archivos. Si llega a ser un problema, pueden mover los meses más antiguos a otra carpeta fuera de `Inventarios/`.

---

## 10. Qué no hacer

- **No cambien el nombre de las subcarpetas, las hojas ni los encabezados de columna.**
- **No dejen archivos extra** (copias, versiones anteriores, borradores) dentro de las subcarpetas.
- **No editen las consultas ni las medidas** del modelo. Los umbrales se cambian en `Parametros.xlsx`.
- **No muevan las carpetas `.Report` y `.SemanticModel`** fuera de la ubicación del archivo `.pbip`.
