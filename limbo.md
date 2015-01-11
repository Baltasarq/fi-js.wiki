El limbo
========

El **limbo** es una [[localidad|loc]] especial, disponible desde el comienzo del juego. No tiene sentido que el juego se desarrolle allí, claro está. Esta localidad es el lugar donde colocar un [[objeto|obj]] que no aparece hasta que se produce alguna circunstancia especial.

**Ejemplo**

```javascript
objBotella.preDrop = function() {
    var toret = "";

    if ( parser.sentencia.obj2 === naufrago ) {
        objBotellaVacia.moveTo( naufrago );
        objBotella.moveTo( ctrl.lugares.limbo );                             // o incluso "objBotella.moveTo()"
        toret = "El n&aacute;ufrago se ha bebido el agua.";
    } else {
        // ejecutar la acción normalmente, pero sin preXXX() ni postXXX()
        toret = acciones.getAccion( "drop" ).exe( objBotella );
    }

    return toret;
}
```
