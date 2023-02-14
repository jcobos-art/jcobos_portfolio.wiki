Para editar el contenido de la web se puede hacer directamente desde github o desde la interfaz de administración.

## Acceder a la interfaz de administración

1. Acceder a https://jcobos.netlify.app/admin
2. Introducir tu email y contraseña (si no la recuerdas, la puedes resetear)

## Carpetas y archivos importantes

* [`assets/`](https://github.com/jcobos-art/jcobos_portfolio/tree/main/assets): contiene algunas imágenes (dentro de la carpeta `/assets/media`) y estilos de css que se utilizan para cambiar la manera en que se ve el sitio (dentro de la carpeta /assets/scss -aunque no creoq ue lo toques)
* **[`config/_default`](https://github.com/jcobos-art/jcobos_portfolio/tree/main/config/_default)**: esta carpeta contiene la configuración del sitio, como el nombre de la web, colores principales, menús... Son importantes los siguientes archivos:
  * [`config.yaml`](https://github.com/jcobos-art/jcobos_portfolio/blob/main/config/_default/config.yaml): contiene varias configuraciones importantes pero que no creo que necesites cambiar.
  * [`languages.yaml`](https://github.com/jcobos-art/jcobos_portfolio/blob/main/config/_default/languages.yaml): para añadir idiomas adicionales. Lo he configurado para que el idioma por defecto sea el español, y solo tenga ese idioma. No creo que lo toques más.
  * [`menus.yaml`](https://github.com/jcobos-art/jcobos_portfolio/blob/main/config/_default/menus.yaml): controlas los textos y enlaces que aparecen en el menú superior.
  * [`params.yaml`](https://github.com/jcobos-art/jcobos_portfolio/blob/main/config/_default/params.yaml): configuraciones para cambiar parte de cómo se ve la web.
* **[`content`](https://github.com/jcobos-art/jcobos_portfolio/tree/main/content)**: esta carpeta contiene todo el contenido y es la que seguramente más vas a usar. Dentro de esa carpeta hay varias subcarpetas, una por tipo de contenido. Cada tipo de contenido tiene unas propiedades distintas y se visualiza en zonas concretas de la web. Para esta web solo usamos los siguientes tipos de contenido:
  * Work (`/content/work`): pensada para colgar las obras de Javier. Lo más importante es que cuando subas una imagen, tiene que haber una que se llame `featured.png` o `featured.jpg`, que es la que se mostrará de forma destacada en el portfolio
  * Page: son páginas sueltas.
* [`data`](https://github.com/jcobos-art/jcobos_portfolio/tree/main/data)
* [`static/uploads`](https://github.com/jcobos-art/jcobos_portfolio/tree/main/static/uploads)


## Editar menús

Edita el archivo `[config/_default/menus.yaml](https://github.com/jcobos-art/jcobos_portfolio/blob/main/config/_default/menus.yaml)`. Copia la estructura que hay y modificala teniendo cuidado en mantener el mismo número de espacios en blanco para indentar las entradas. El orden va en función del número de weight y, a mismo número, orden alfabético.

## Añadir obras

Desde la administración web:

1. Accede a https://jcobos.netlify.app/admin
2. Haz clic en Works
3. Crea una nueva
4. Rellena los campos del lateral izquierdo. Solo el título es obligatorio. Ten presente lo siguiente:
   - Cuando subas la imagen que quieras que se vea en la portada, asegúrate de que se llama `featured.png` o `featured.jpg`. 
   - Si quieres añadir más, ponlas dentro del body.
   - Añade una o más etiquetas en "tags". Eso servirá para poder tener un filtro en la portada (documentar luego)
