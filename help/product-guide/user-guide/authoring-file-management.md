---
title: Administración de archivos y carpetas
description: Obtenga información sobre cómo administrar archivos y carpetas en AEM Guides. Copiar y pegar, arrastrar y soltar, eliminar, mover archivos y carpetas de forma masiva y buscar contenido DITA.
exl-id: e5b44286-7ac3-49e4-9e6f-7bc8ae2fc935
feature: Content Management
role: User
TQID: 'https://experienceleague.adobe.com/mI3V4UN3L9sHBCY89xOyOmR5UANb0Ko7Fg1CWi4Tkhc'
product_v2:
  - id: fae5e35a-80c9-4b94-9352-1a060a6aab1d
    internal-label: Experience Manager Guides
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: a3bd6397-2eb2-4908-a61c-226e26855dca
    internal-label: Publishing
  - id: ab01a588-7dea-43f2-a699-0b3f128465d6
    internal-label: Authoring
  - id: cb8c6a2a-3c38-4e40-867c-756f8c36bb0e
    internal-label: Configuration
  - id: 2afda568-c433-5cad-ab97-19b8847286b0
    internal-label: Content Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 042d1c46026ea8994a2b639f64b1dc2bde344cd4
workflow-type: tm+mt
source-wordcount: '3550'
ht-degree: 0%
---
# Administración de archivos y carpetas {#id2116G0L08XA}

En esta sección se explica cómo administra Adobe Experience Manager Guides las operaciones básicas de archivo, como copiar, pegar, arrastrar y soltar y eliminar archivos. Los siguientes escenarios son posibles:

## Copiar y pegar archivos

**Si el archivo tiene un nombre de archivo en lenguaje natural**

- *Si el archivo con el mismo nombre no existe en la carpeta de destino*: se crea una copia nueva del archivo y también se le asigna un UUID. En este caso, el nombre de archivo es el mismo que el nombre de archivo original.
- *Si el archivo con el mismo nombre ya existe en la carpeta de destino*: se crea una nueva copia del archivo con el sufijo \(like filename0.extension\). También se asigna un UUID al archivo recién creado.


**Si el nombre de archivo está basado en un patrón UUID**

- *Si el archivo con el mismo nombre no existe en la carpeta de destino*: se crea una nueva copia del archivo y también se le asigna un nuevo UUID en la nueva ubicación. En este caso, el nombre de archivo es el mismo que el UUID.
- *Si el archivo con el mismo nombre ya existe en la carpeta de destino*: se crea una nueva copia del archivo y también se le asigna un nuevo UUID. El nombre de archivo es el mismo que el UUID.

## Copiar y pegar carpetas

**Copiar y pegar la carpeta en la misma ubicación**

- *La carpeta tiene archivos con nombres de archivo legibles por humanos*: Se crea una nueva copia de la carpeta con el sufijo \(like foldername0\). También se asigna un nuevo UUID a los archivos de la carpeta. Sin embargo, no hay cambios en los nombres de archivo.

- *La carpeta tiene archivos con nombres de archivo basados en un patrón UUID*: se crea una nueva copia de la carpeta con el sufijo \(like foldername0\). También se asigna un nuevo UUID a todos los archivos de la nueva carpeta. Los nombres de archivo también cambian; los nombres de archivo son los mismos que el nuevo UUID.


**Copiar y pegar la carpeta en otra ubicación**

- *La carpeta tiene archivos con nombres de archivo en lenguaje natural*: se crea una copia nueva de la carpeta y también se asigna un nuevo UUID a todos los archivos de la carpeta en la nueva ubicación. Aquí no hay ningún cambio en los nombres de carpeta o archivo.

- *La carpeta tiene archivos con nombres de archivo basados en un patrón UUID*: se crea una nueva copia de la carpeta con el mismo nombre que la carpeta original. También se asigna un nuevo UUID a todos los archivos de la nueva carpeta. Los nombres de archivo también cambian; los nombres de archivo son los mismos que el nuevo UUID.

**Mensaje y notificación de éxito**

La operación de copiar y pegar para carpetas en la interfaz de usuario de Assets se ejecuta asincrónicamente en segundo plano, lo que le permite seguir trabajando mientras el sistema procesa la solicitud. Se muestra un mensaje emergente para indicar que el proceso se ha iniciado.

![](images/copy-folders-success-popup.png){width="350"}

Una vez finalizada la operación, se activa una notificación de éxito o error para indicar si la operación se realizó correctamente o no.

![](images/copy-folders-success-notification.png){width="650"}


## Arrastrar y soltar archivos

**Arrastrar y soltar con nombres de archivo legibles por humanos**

- *Arrastrar y soltar en la misma ubicación*: Se le dan las opciones para **Sobrescribir archivo existente\(s\)**, **Conservar ambos archivos\(s\)**.

  ![](images/uuid-human-readable-drag-drop-same-location.PNG){width="650" align="center"}

  Si elige la opción **Sobrescribir archivo existente\(s\)**, el archivo que se está cargando reemplaza la versión de trabajo actual del archivo existente en la ubicación original. El UUID no se crea ni cambia.

  Si elige la opción **Conservar ambos archivos\(s\)**, se crea una nueva copia del archivo con el sufijo \(como filename0.extension\). También se asigna un nuevo UUID al archivo recién copiado.

  >[!NOTE]
  >
  ><i>Nota: Se creará una nueva versión para el archivo cargado.</i> Este mensaje aparece cuando el administrador habilita la característica **Crear nueva versión para el archivo cargado (create.ver.new.content)**. Cuando esta función está habilitada, se crea una nueva versión para el archivo cargado. Para obtener más información, consulte la sección [Crear nueva versión para el archivo cargado](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) en el artículo Administración de versiones.


  Si un archivo ya está desprotegido para ediciones por otro usuario e intenta cargar y sobrescribir el archivo existente, se producirá un error y se mostrará un error.

  >[!NOTE]
  >
  >El administrador debe deshabilitar la característica **Sobrescribir archivo desprotegido al cargar**. Si esta característica está habilitada, puede sobrescribir los archivos desprotegidos. Si la función no está habilitada, no se podrá sobrescribir un archivo desprotegido. Para obtener más información, vea la sección [Sobrescribir archivo desprotegido al cargar](../install-conf-guide/version-management.md#overwrite-checked-out-file-on-upload) en el artículo Administración de versiones.


- *Arrastrar y soltar archivos en una ubicación diferente*: Se crea una copia nueva del archivo y también se le asigna un nuevo UUID en la nueva ubicación. En este caso, el nombre de archivo es el mismo que el nombre de archivo original.


**Arrastrar y soltar con nombres de archivo basados en un patrón UUID**

*Arrastrar y soltar archivo en la misma ubicación*: se le dan las opciones para **Sobrescribir archivo existente\(s\)**.

![](images/uuid-drag-drop-same-location.PNG){width="650" align="center"}

Cuando se sobrescribe el archivo, no se produce ningún cambio en el nombre del archivo o en su UUID.

><i>Nota: Se creará una nueva versión para el archivo cargado.</i> Este mensaje aparece cuando el administrador habilita la característica **Crear nueva versión para el archivo cargado (create.ver.new.content)**. Cuando esta función está habilitada, se crea una nueva versión para el archivo cargado. Para obtener más información, consulte la sección [Crear nueva versión para el archivo cargado](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) en el artículo Administración de versiones.


*Arrastrar y soltar archivo en otra ubicación*: se le dan las opciones para **Sobrescribir archivo existente\(s\)**, **Mover archivo\(s\) a una nueva ubicación**.

![](images/uuid-drag-drop-different-location.PNG){width="650" align="center"}

Si elige la opción **Sobrescribir archivo existente\(s\)**, el archivo que se está cargando reemplazará al archivo existente en la ubicación original. El UUID no se crea ni cambia.

Si elige la opción **Mover archivo\(s\) a la nueva ubicación**, el archivo existente se mueve a la ubicación actual y luego se sobrescribe con el archivo que se está cargando. Al mover un archivo a la nueva ubicación, no se rompen las referencias existentes desde o hacia el archivo.

><i>Nota: Se creará una nueva versión para el archivo cargado.</i> Este mensaje aparece cuando el administrador habilita la característica **Crear nueva versión para el archivo cargado (create.ver.new.content)**. Cuando esta función está habilitada, se crea una nueva versión para el archivo cargado. Para obtener más información, consulte la sección [Crear nueva versión para el archivo cargado](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) en el artículo Administración de versiones.

## Mover archivos por lotes {#move-files-bulk}

Experience Manager Guides incluye la herramienta de movimiento masivo de archivos que ayuda a un administrador a mover una carpeta que tiene un gran número de archivos de una ubicación a otra. Esta herramienta puede mover fácilmente archivos dentro de una o más carpetas a una carpeta diferente en su repositorio de Adobe Experience Manager. Una de las características principales de esta herramienta es que no solo mueve un gran número de archivos, sino que también mantiene las referencias hacia y desde los archivos que se mueven. Puede modificar el número de archivos que puede mover por lotes sin obstaculizar las tareas de creación y publicación.

>[!NOTE]
>
> La herramienta de movimiento masivo solo funciona en el nivel de carpeta. Si desea mover archivos de tema o asignación individuales, utilice la herramienta de movimiento normal de la interfaz de usuario de Assets de Adobe Experience Manager.

Estas son algunas de las funciones que proporciona la herramienta de movimiento masivo:

- Puede modificar el número de archivos para procesar en cada lote. Esto puede requerir la ejecución de algunas pruebas antes de obtener un número óptimo que el sistema pueda gestionar fácilmente.
- Los servicios de creación y publicación se ejecutan sin problemas ni interrupciones durante la operación de movimiento.
- Tener control total sobre el intervalo de tiempo entre los siguientes procesos por lotes \(ejecución de\). Este intervalo de tiempo garantiza que la operación posterior al procesamiento se complete antes de iniciar el siguiente lote de archivos.

- Gestión automática de carpetas con el mismo nombre. Esta función garantiza que, aunque haya carpetas con el mismo nombre en movimiento, no se sobrescriban.

- Gestión automática de referencias desde y hacia los archivos que se están moviendo.


Debe tener en cuenta los siguientes puntos antes de ejecutar el proceso por lotes:

- Si planea mover temas que están actualmente en revisión, debe cerrar el proceso de revisión de todos esos temas antes de moverlos. Si no se cierra la tarea de revisión, se interrumpirá el proceso de revisión.
- Sólo debe ejecutar una operación de movimiento masivo en el sistema en cualquier momento. Esto garantiza el manejo adecuado de las referencias hacia y desde los temas que se están moviendo.


Para mover archivos de forma masiva, realice los siguientes pasos:

1. Select el logotipo de Adobe Experience Manager en la parte superior y elige **Herramientas**.
1. Select **Guías** de la lista de herramientas.
1. Select el mosaico **Herramienta de movimiento en lotes**.
1. La página Herramienta de movimiento en lote se muestra en función de la configuración. Proporcione los siguientes detalles en la página **Herramienta de movimiento masivo**:

   <details>

   <summary> Cloud Services y sistema de archivos basado en UUID On-Premise </summary>

   ![](images/bulk-move-tool-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > Seleccionar <img src="images/info-icon.svg" width="25"> cerca de cualquier campo para ver más detalles al respecto.


   - **Agregar sufijo a carpetas duplicadas**: Si está moviendo carpetas que tienen el mismo nombre, debe seleccionar esta opción. Por ejemplo, en la captura de pantalla anterior, la **ruta de Source** contiene el nombre de las carpetas que se van a mover. La carpeta denominada tema existe en dos ubicaciones diferentes: prueba A y prueba B. Al seleccionar esta opción, las carpetas se moverán correctamente. La primera carpeta que se mueva recibirá el nombre de tema, mientras que la segunda carpeta recibirá el nombre de tema0. La operación de mover agrega un sufijo en la serie secuencial \(0, 1, 2, etc.\) a las carpetas con el mismo nombre.

     Si está moviendo carpetas con el mismo nombre sin seleccionar esta opción, la operación se anulará con un mensaje.

   - **Ruta de Source\(s\)**: especifique la ubicación de las carpetas que desea mover.

     - Select **Examinar carpeta**  <img src="images/browse-folder-icon.svg" width="25"> para abrir el cuadro de diálogo **Ruta de Select**. Select usa las carpetas que deseas mover y elige **Select** para completar el proceso. Puede seleccionar varias carpetas colocadas en diferentes ubicaciones en el explorador de rutas. Se conservará la ruta de las carpetas seleccionadas, lo que le permite revisarlas o modificarlas fácilmente cuando vuelva a abrir el cuadro de diálogo.

     - También puede escribir o copiar y pegar la ubicación de origen. Pulse Intro para añadir la carpeta a la lista.

       Las carpetas seleccionadas se muestran junto con su ruta. Pase el ratón sobre la etiqueta de carpeta para ver la ruta completa.
     - También puede quitar cualquier carpeta seleccionando **Quitar** <img src="images/remove-folder.svg" width="25"> cerca de la carpeta.


   - **Ruta de destino**: especifique la ubicación a la que desea mover las carpetas de origen.

     - Select **Examinar carpeta** <img src="images/browse-folder-icon.svg" width="25"> para abrir el cuadro de diálogo examinar archivo. Select especifica la ubicación a la que desea mover las carpetas de origen. y elija Select para completar el proceso.
     - También puede escribir o copiar y pegar la ruta de destino.

     La carpeta seleccionada se muestra junto con su ruta en el cuadro de texto.


   - Select **movimiento masivo**.

     El sistema comienza a mover archivos desde la ubicación de origen a la de destino. Una vez finalizado el proceso, se muestra un resumen del proceso de movimiento a la derecha de la página.

     ![](images/bulk-move-summary-uuid.png){width="650" align="center"}

   </details>

   <details>

   <summary> Sistema de archivos local no basado en UUID </summary>

   ![](images/bulk-move-tool-non-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > Seleccionar <img src="images/info-icon.svg" width="25"> cerca de cualquier campo para ver más detalles al respecto.

   - **Tamaño de lote**: especifique el número de archivos que se moverán en un solo lote. Los valores predeterminados son 50 archivos.
   - **Intervalo de suspensión (segundos)**: especifique el tiempo en segundos que el proceso esperará antes de iniciar el siguiente lote. Durante este intervalo de tiempo de suspensión, el sistema corrige las referencias hacia y desde los archivos movidos. El intervalo de suspensión predeterminado es de 60 segundos.


   - **Agregar sufijo a carpetas duplicadas**: Si está moviendo carpetas que tienen el mismo nombre, debe seleccionar esta opción. Por ejemplo, en la captura de pantalla anterior, **Ruta de Source** contiene el nombre de las carpetas que se van a mover. La carpeta denominada tema existe en dos ubicaciones diferentes: prueba A y prueba B. Al seleccionar esta opción, las carpetas se moverán correctamente. La primera carpeta que se mueva recibirá el nombre de tema, mientras que la segunda carpeta recibirá el nombre de tema0. La operación de mover agrega un sufijo en la serie secuencial \(0, 1, 2, etc.\) a las carpetas con el mismo nombre.

     Si está moviendo carpetas con el mismo nombre sin seleccionar esta opción, la operación se anulará con un mensaje.

   - **Actualizar referencias de archivos desprotegidos**: Si está moviendo carpetas que contienen archivos desprotegidos, se recomienda seleccionar esta opción. Si selecciona esta opción, todos los ficheros extraídos se guardarán y archivarán con una nueva revisión. Esta nueva revisión se mueve a la ubicación de destino.

     Si no selecciona esta opción, los archivos desprotegidos se mueven a la carpeta de destino con el mismo estado de desprotección. Sin embargo, podría haber alguna pérdida de datos en este proceso de movimiento.


   - **Ruta de Source\(s\)**: especifique la ubicación de las carpetas que desea mover.

     - Select **Examinar carpeta**  <img src="images/browse-folder-icon.svg" width="25"> para abrir el cuadro de diálogo **Ruta de Select**. Select usa las carpetas que deseas mover y elige **Select** para completar el proceso. Puede seleccionar varias carpetas colocadas en diferentes ubicaciones en el explorador de rutas. Se conservará la ruta de las carpetas seleccionadas, lo que le permite revisarlas o modificarlas fácilmente cuando vuelva a abrir el cuadro de diálogo.

     - También puede escribir o copiar y pegar la ubicación de origen. Pulse Intro para añadir la carpeta a la lista.

       Las carpetas seleccionadas se muestran junto con su ruta. Pase el ratón sobre la etiqueta de carpeta para ver la ruta completa.
     - También puede quitar cualquier carpeta seleccionando **Quitar** <img src="images/remove-folder.svg" width="25"> cerca de la carpeta.


   - **Ruta de destino**: especifique la ubicación a la que desea mover las carpetas de origen.

     - Select **Examinar carpeta** <img src="images/browse-folder-icon.svg" width="25"> para abrir el cuadro de diálogo examinar archivo. Select especifica la ubicación a la que desea mover las carpetas de origen. y elija Select para completar el proceso.
     - También puede escribir o copiar y pegar la ruta de destino.

       La carpeta seleccionada se muestra junto con su ruta en el cuadro de texto.

   - Select **movimiento masivo**.

     El sistema comienza a mover archivos desde la ubicación de origen a la de destino. Una vez finalizado el proceso, se muestra un resumen del proceso de movimiento a la derecha de la página.
     ![](images/bulk-move-summary-non-uuid.png){width="650" align="center"}
</details>

## Buscar contenido DITA

De forma predeterminada, Adobe Experience Manager no reconoce el contenido DITA, por lo que no proporciona ningún mecanismo para buscar contenido DITA dentro de su repositorio. Experience Manager Guides agrega una capa sobre Adobe Experience Manager, que permite a Adobe Experience Manager comprender y procesar el contenido DITA. La función Buscar contenido DITA de Experience Manager Guides permite buscar contenido DITA en el repositorio de Adobe Experience Manager.

>[!NOTE]
>
>El administrador del sistema puede configurar el componente de búsqueda **DITA Element** y, a continuación, puede utilizar la función desde la interfaz de usuario de Adobe Experience Manager Assets. Para obtener más información, vea la sección *Agregar componente de búsqueda de elementos DITA en la interfaz de usuario de Assets* en Instalar y configurar Adobe Experience Manager Guides as a Cloud Service.

Con la función de búsqueda, puede:

- Buscar contenido DITA basado en un valor de elemento; por ejemplo, `author`= xml
- Buscar contenido DITA basado en un valor de atributo; por ejemplo, `@platform`= windows
- Utilice una combinación de elemento DITA y valor de atributo; por ejemplo, `author`= xml `AND` `@platform`= windows

Siga estos pasos para buscar contenido DITA en el repositorio de Adobe Experience Manager:

1. Abra la IU de Assets.

1. En el carril izquierdo, seleccione **Filtros**.

   ![](images/left-rail-filter.png){width="450" align="center"}

   Las opciones de filtrado de contenido se muestran en el carril izquierdo. También encontrará la opción de filtrado Elemento DITA, que se utiliza para filtrar contenido DITA.

   ![](images/dita-element-search.png){width="450" align="center"}

1. *\(Opcional\)* En el campo **Directorio de búsqueda de Select**, busque la ubicación en la que desea buscar.

1. En el filtro **Elemento DITA**, proporcione **Nombre de elemento**, **Atributo** y un valor que desee buscar. Por ejemplo, para buscar documentos que tengan `author` elemento que sea del creador `@type`, debe proporcionar la información que se muestra en la siguiente captura de pantalla:

   ![](images/search-params.png){width="650" align="center"}

   Los criterios de búsqueda introducidos en el filtro **DITA Element** se muestran en la parte superior de la barra de búsqueda. Los archivos que coinciden con los criterios de búsqueda se muestran en el área **Resultados de búsqueda**.

   Tenga en cuenta los siguientes puntos al especificar los criterios de búsqueda:

   - Para buscar una frase exacta, escriba la frase en el campo Valor entre comillas `"`búsqueda de frase`"`.
   - Se pueden añadir hasta tres criterios de búsqueda de elementos DITA.
   - Si especifica varios criterios de búsqueda, todos se combinarán con la lógica AND.
   - No puede utilizar caracteres comodín en los criterios de búsqueda. Por ejemplo, para buscar la plataforma \(attribute\) con el valor de Windows, no puede especificar \*form o Windows?.

**Filtro de estado de cierre de compra en la búsqueda**

Además del filtro Elemento DITA, Experience Manager Guides también permite buscar contenido en función de su estado de cierre de compra. Esto resulta útil cuando desea filtrar rápidamente los archivos que está desprotegiendo actualmente y desea volver a protegerlos.

Realice los siguientes pasos para buscar archivos en función de su estado de cierre de compra:

1. Abra la IU de Assets.

1. Select **Filter** en el carril izquierdo.
1. Escriba la palabra clave de búsqueda en la barra de búsqueda.
1. Aplique los filtros necesarios desde el carril izquierdo.

   Por ejemplo, puede aplicar el filtro **Estado de desprotección** para mostrar los temas desprotegidos o desprotegidos. Puede restringir aún más esta lista eligiendo el usuario o grupo de la lista Extraído por.

   Se muestra el resultado de la búsqueda.


## Eliminar archivos

La eliminación de archivos del repositorio de Adobe Experience Manager es una función restringida que controla el administrador del sistema. En función de las configuraciones, la eliminación de archivos podría restringirse si:

- Desprotegido
- Tener referencias entrantes o salientes

También puede eliminar archivos sólo si pertenece a un grupo de usuarios específico que tenga privilegios para eliminar archivos.

>[!NOTE]
>
> Para obtener más información sobre las configuraciones de administración de archivos, vea las secciones *Impedir la eliminación de archivos desprotegidos* y *Impedir la eliminación de archivos a los que se hace referencia* en Instalar y configurar Adobe Experience Manager Guides as a Cloud Service.

Si el administrador ha concedido el permiso de eliminación de archivos a todos los usuarios, se mostrará el siguiente mensaje cuando elimine archivos que contengan referencias:

![](images/allow_unsafe_delete-force-delete.PNG){width="650" align="center"}

En esta situación, puede eliminar archivos a la fuerza sin quitar las referencias entrantes o salientes de los archivos.

Si se conceden permisos de eliminación a un grupo de usuarios específico, también aparecerá el mensaje anterior para los usuarios que pertenezcan a ese grupo. Sin embargo, para otros usuarios, se muestra el siguiente mensaje:

![](images/allow_unsafe_delete_for_delete_assets_group.PNG){width="650" align="center"}

En esta situación, los usuarios no podrán eliminar archivos hasta que se hayan eliminado todas las referencias entrantes y salientes.

## Trabajo con medios y otros archivos que no son DITA

Los archivos que no son DITA, como imágenes, archivos multimedia, archivos ZIP, PDF y archivos DOCX, son parte integral del contenido. Al cargar y administrar el contenido, es posible que también deba consultar las versiones anteriores de estos archivos.

Adobe Experience Manager Guides permite obtener una vista previa de los archivos que no son DITA, ver su historial de versiones y administrar las etiquetas de versiones. Puede utilizar etiquetas de versión para identificar versiones específicas de archivos para versiones de contenido y administración de línea de base.

Puede administrar las versiones de los archivos que no son DITA a través de la interfaz de usuario de Assets o directamente desde el Editor.

### Uso del editor

Puede abrir archivos que no sean DITA directamente en el Editor para obtener una vista previa del contenido y administrar las versiones sin tener que navegar a la interfaz de usuario de Assets.

>[!NOTE]
>
> Los archivos que no son DITA, como imágenes, archivos multimedia, archivos ZIP, PDF y archivos DOCX, se abren en modo no editable en el Editor. Puede ver sus versiones y administrar las etiquetas de versión, pero no puede modificar su contenido directamente desde el Editor.


Realice los siguientes pasos para ver y administrar el historial de versiones y las etiquetas de un archivo que no es DITA:

1. Abra **Editor** y vaya al archivo no DITA requerido en el Explorador.
2. Haga doble clic en el archivo para abrirlo en el Editor.

   El archivo se abre en una nueva pestaña y muestra su previsualización.

   >[!NOTE]
   >
   > En el caso de los archivos que no se pueden representar, se muestra una miniatura o una representación disponible en el Editor. Si una vista previa no está disponible, se muestra un mensaje de marcador de posición apropiado.

   La información de la versión actual del archivo seleccionado se muestra en [Barra de herramientas](./web-editor-toolbar.md).

   ![](images/version-management-non-dita-files-editor.png){width="650" align="center"}

3. Select el menú desplegable **Menú** de la barra de herramientas y elija una de las siguientes opciones:

   - **Historial de versiones**: Abre el cuadro de diálogo Historial de versiones, donde puede ver las versiones disponibles del archivo, junto con sus etiquetas y comentarios asociados. Puede comparar versiones y revertirlas a una versión anterior.

   - **Etiqueta de versión**: abre el cuadro de diálogo Etiqueta de versión, donde puede seleccionar una versión del menú desplegable y ver sus etiquetas asociadas. Puede agregar o actualizar etiquetas de versión utilizando las opciones disponibles. El cuadro de diálogo también muestra una previsualización de la versión del archivo seleccionado, si está disponible.

   Para obtener más información, vea las secciones Historial de versiones y Etiquetas de versiones en [Barra de herramientas en el Editor](./web-editor-toolbar.md#menu-dropdown).

4. Realice los cambios necesarios en las etiquetas de versión o revise la información de la versión.

### Uso de la IU de Assets

Realice los siguientes pasos para ver el historial de versiones de un archivo que no es DITA:

1. Obtenga acceso al archivo en **IU de Assets**.
1. Select el archivo para el que desea ver el historial de versiones.
1. En el carril izquierdo, seleccione **Historial de versiones** y elija una versión.
1. También puede ver las miniaturas de las diferentes versiones en Historial de versiones.

   Por ejemplo, la opción de administración de versiones disponible para un archivo de imagen se muestra de la siguiente manera:

   ![](images/media-version-history-icon.png){align="center"}

   Del mismo modo, la opción de administración de versiones para un archivo PDF se muestra de la siguiente manera:

   ![](images/pdf-version-management.png){align="center"}

1. De las versiones enumeradas, seleccione la que desee usar como versión base y seleccione **Vista previa**. La vista previa de la versión seleccionada se muestra en la ventana Version Preview.

   ![](images/media-version-preview.png){width="650" align="center"}

También puede administrar las etiquetas de versión del archivo desde el panel Historial de versiones.





**Tema principal:**&#x200B;[&#x200B; Administrar contenido](authoring.md)
