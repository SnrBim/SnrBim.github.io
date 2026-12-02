# ACC navigator — apertura de modelos en la nube
{: .no_toc }

<details open markdown="block">
  <summary>
    Tabla de contenidos
  </summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

El comando abre modelos de Revit en la nube y gestiona automáticamente los avisos conocidos que pueden aparecer durante la apertura. Para encontrar un modelo, utiliza el árbol de Autodesk Docs, la búsqueda en los datos cargados, los favoritos o el historial de carpetas visitadas y modelos abiertos.

## Vídeo de demostración

<video autoplay muted controls playsinline preload="metadata" width="960" style="max-width: 100%; height: auto;">
  <source src="https://github.com/SnrBim/BimTools/releases/download/v26.26/demo.mp4" type="video/mp4">
  Tu navegador no admite vídeo HTML. <a href="https://github.com/SnrBim/BimTools/releases/download/v26.26/demo.mp4">Ver el vídeo de demostración</a>.
</video>

![Ventana principal: árbol, búsqueda, favoritos e historial](ui.png)

## Abrir un modelo

1. Inicia sesión en Autodesk desde Revit y ejecuta **ACC nav** en la cinta de BIMTools.
2. Despliega la cuenta, el proyecto y las carpetas en el árbol. Al abrir una rama por primera vez, su contenido se carga desde Autodesk Docs.
3. Haz doble clic en un modelo de Revit en la nube. También puedes hacer clic derecho sobre él y elegir **Open (same as double-click)**.
4. La ventana del árbol se cerrará y Revit abrirá el modelo.

El comando solo abre modelos de Revit en la nube; otros archivos pueden aparecer en el árbol, pero no se pueden abrir con este comando. La apertura de modelos en la nube es compatible con Revit 2021 y versiones posteriores.

### Gestión automática de avisos

Durante la apertura, el comando pulsa automáticamente los botones de los avisos de Revit para que no interrumpan el proceso.

Si una ventana de Revit permanece abierta, envía al autor de la herramienta una captura y el archivo de registro para ayudar a añadir su gestión automática.

### Apertura con opciones de subproyectos

Haz clic derecho en un modelo y elige una opción:

- **Open (same as double-click)** — abrir el modelo con los parámetros habituales de Revit, sin un modo de subproyectos especificado por el comando.
- **Open with all worksets open** — abrir todos los subproyectos.
- **Open with all worksets closed** — abrir cerrados los subproyectos creados por el usuario.
- **Open with last viewed worksets** — utilizar el último estado guardado de los subproyectos.

En esta ventana no se pueden seleccionar subproyectos individuales.

![Menú contextual del modelo con opciones de apertura](model-menu.png)

## Árbol de Autodesk Docs

En la parte izquierda de la ventana se muestran las cuentas, los proyectos, las carpetas y los archivos correspondientes al año de la versión actual de Revit. El contenido se carga de forma selectiva: al desplegar un proyecto o una carpeta, el comando también puede cargar por adelantado sus subcarpetas inmediatas.

La navegación por carpetas se sincroniza con el navegador de Revit Home. Utiliza el árbol para navegar rápidamente y el navegador integrado para las acciones adicionales que no están disponibles en ACC navigator.

- Haz clic en una cuenta, proyecto o carpeta para desplegarlo o contraerlo. Al desplegarlo, su contenido se actualiza. Si contiene una cadena de carpetas con un único elemento anidado, parte de esa cadena puede desplegarse automáticamente.
- El número después del nombre indica la cantidad de elementos inmediatos encontrados. Un nombre atenuado con un cero indica que el elemento no tenía elementos hijos en la última carga.
- Pasa el cursor sobre un elemento para ver sus detalles: nombre completo, hora de comprobación y, si están disponibles, datos de visita o del archivo.
- El símbolo **↻**, que aparece al pasar el cursor sobre un elemento desplegado, actualiza su contenido, igual que al contraerlo y volver a desplegarlo. Al hacer clic en el año se actualiza la lista de cuentas y proyectos.

### Navegación y control de ramas

- Arrastra el árbol con el botón izquierdo del ratón; usa la rueda para cambiar la escala.
- Haz doble clic con el botón central del ratón para ajustar el árbol visible a la ventana.
- Utiliza el minimapa para ver una vista general del árbol y arrastrarlo hasta la zona deseada.
- **Ctrl + clic** o **Shift + clic** en una cuenta, proyecto o carpeta contrae la rama junto con todos sus descendientes.
- **Alt + clic** o sacudir un elemento aísla su rama. Las demás ramas se contraen y la rama seleccionada conserva su estado.

Ambas acciones también están disponibles en el menú contextual.

### Marcadores de visita

El círculo junto a una carpeta muestra cuándo se visitó; junto a un archivo, cuándo se abrió el modelo:

- verde — los últimos 15 minutos;
- azul — hoy, excepto los últimos 15 minutos;
- morado — hasta hace 7 días;
- gris — hasta hace 30 días;
- gris claro — hace más de 30 días;
- círculo vacío — no hay registro de visita o apertura.

Entre carpetas o archivos vecinos del mismo grupo de color, un tono más intenso indica una visita o apertura más reciente; uno más pálido, una más antigua.

### Menú contextual

Haz clic derecho en una cuenta, proyecto, carpeta o archivo. El contenido del menú depende del elemento seleccionado.

- **View online in web browser** — abrir la carpeta en Autodesk Docs en el navegador.
- **Copy name** y **Copy path** — copiar el nombre original o la ruta en Autodesk Docs.
- **Copy identifiers** — copiar los identificadores disponibles de la carpeta o el archivo; pueden ser útiles al solicitar asistencia.
- **Set alias…** — establecer un nombre para mostrar. Deja el campo vacío para eliminar el alias.
- **Favorite flag color** — marcar el elemento con una bandera de color o quitar la marca con **×**.

El alias y la bandera se guardan localmente y no cambian el nombre de los elementos en Autodesk Docs. El usuario elige el color de la bandera, que no está relacionado con el color del marcador de visita.

![Menú contextual de carpeta: alias, bandera y acciones de rama](folder-menu.png)

## Panel derecho

Arrastra el separador entre el panel y el árbol para cambiar su anchura. Al hacer clic en un resultado de búsqueda o una entrada de la lista, el elemento se muestra en el árbol. Para abrir un modelo, haz doble clic en él dentro del árbol.

### Búsqueda

Introduce parte de un nombre o alias en **Search cached items**. La búsqueda utiliza solo los datos que ya están en la caché local, incluidas las ramas contraídas que se hayan cargado anteriormente. No busca en todo Autodesk Docs ni carga automáticamente carpetas desconocidas.

Al pasar el cursor sobre un resultado se resalta su ruta disponible en el árbol.

![Búsqueda en caché y ruta resaltada en el árbol](search.png)

### Favorites

En **Favorites** se muestran los elementos marcados con una bandera o que tienen un alias.

### Visit history

**Visit history** muestra hasta 1000 de las últimas carpetas visitadas y modelos abiertos.

Al pasar el cursor sobre una entrada de favoritos o del historial, se resaltan su ruta en el árbol y las entradas de carpetas relacionadas del mismo proyecto. **Short names** acorta los nombres largos en ambas secciones; pasa el cursor para ver el nombre y la ruta completos.

## Tree settings

En **Tree settings** puedes elegir un tema, ajustar su fondo, acortar los nombres, ocultar el minimapa y la leyenda o borrar la caché. Los temas con imagen de fondo están marcados con un punto **•**. **Soft** suaviza los colores de los dos temas básicos, claro y oscuro.

![Configuración del árbol: tema, fondo, anchura de nombres y borrado de caché](settings.png)

## Caché

El comando muestra primero los datos locales disponibles, que pueden no reflejar los últimos cambios en Autodesk Docs. Actualiza la rama correspondiente si su contenido ha cambiado.

## Si los datos no se cargan

Comprueba si los datos están disponibles en el navegador integrado de Autodesk Docs en Revit Home.

- Si tampoco están disponibles allí, comprueba el inicio de sesión en Autodesk y tus permisos de acceso al proyecto.
- Si están disponibles en Revit Home pero no se cargan en el árbol, contacta con el desarrollador y adjunta el archivo de registro.

La integración con Revit Home es experimental por ahora y puede ser inestable.

