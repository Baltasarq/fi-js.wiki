Hay dos maneras de crear aventuras usando <b>fi.js</b>. En la primera, digamos, estática o local, será necesario descargarse el <i>framework</i> de la [http://github.com/baltasarq/fi-js/releases/ web dedicada a fi.js] del autor, [http://baltasarq.info/ baltasarq]. Debes descomprimir los archivos en un directorio de tu elección, en donde vayas a crear tu aventura. Por ejemplo, puede ser <i>Documentos/aventura</i>. En la cabecera <i>head</i> de <i>index.html</i> deberás tener la siguientes referencias <b>script</b>:

```HTML
<script type="text/javascript" src="fi.js"></script>
<script type="text/javascript" src="verbs.js"></script>
```

La segunda forma es modificar el archivo HTML para que referencie el framework a su localización en GitHub. En la sección <i>head</i>, deberás modificar las líneas de referencia <b>script</b> por las siguientes:

```HTML
<script type="text/javascript" src="https://baltasarq.github.io/fi-js/lib/fi.js"></script>
<script type="text/javascript" src="https://baltasarq.github.io/fi-js/lib/verbs.js"></script>
```

La ventaja de la primera es que no depende en exceso de una conexión a Internet. La ventaja de la segunda es que cualquier mejora en el *framework* automáticamente será aplicada a tu aventura. Nunca habrá cambios que provoquen incompatibilidades en tu obra (todos los cambios serán siempre **aditivos**). 

Por defecto, el proyecto viene con una aventura de prueba, <i>Vampiro</i>. Puedes borrar <i>vampiro.js</i>, o guardarlo como referencia, como desees.

Para poder trabajar con el <i>framework</i> será necesario:
* un navegador web, por ejemplo, [http://www.mozilla.org/es-ES/firefox/new/ Firefox].
* un editor de textos. Aunque sirve cualquiera, es mejor uno especializado en edición para programadores, como por ejemplo, [https://code.visualstudio.com/ Visual Studio Code], [http://www.geany.org/ Geany] (para cualquier plataforma, como [http://windows.microsoft.com/es-es/windows/home Windows] o [http://lubuntu.net/ Lubuntu Linux]), o [http://notepad-plus-plus.org/ Notepad++] (sólo [http://windows.microsoft.com/es-es/windows/home Windows]).

Para comenzar, debes crear un archivo de texto llamado <i>aventura.js</i>, y en <i>index.html</i>, modificar en el comienzo donde se incluye <i>vampiro.js</i>, por <i>aventura.js</i>.

Ahora abre <i>aventura.js</i>, en el editor que hayas instalado, y... ¡[[El inicio|a comenzar]]!