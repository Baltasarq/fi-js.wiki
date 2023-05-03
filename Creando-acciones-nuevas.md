## Registrando la acción

La acción debe ser registrada con sus sinónimos en `actions`. En el siguiente ejemplo, tomando de `vampiro.js` se crea una nueva acción para poder afilar una estaca.


```javascript
const sharpenAction = actions.crea(
    "sharpen",
    [ "afila", "afilar", "afilo", "pule", "pulir", "pulo"]
);
```

Una vez creada la acción, es necesario indicar qué va a permitir hacer al jugador. `fi.js` rellena una estructura `sentence`/`sentencia` con el verbo y la acción correspondiente, los objetos y los términos utilizados.

<ul>
    <li></li>
    <li></li>
    <li></li>
</ul>


```javascript
sharpenAction.exe = function(s) {
    var toret = "No veo de eso en derredor.";

    if ( s.term1 === null ) {
        toret = "Deber&iacute;as especificar qu&eacute;.";
    }
    else
    if ( s.obj1 !== null ) {
        if ( s.obj1.isReachable() ) {
            toret = "La violencia no es la soluci&oacute;n.";
        } else {
            toret = "Demasiado lejos.";
        }
    }

    return toret;
};

sharpenAction.doIt = function(s) {
    var toret = "No veo de eso en derredor.";

    if ( s.term1 === null ) {
        toret = "Deber&iacute;as especificar qu&eacute;.";
    }
    else
    if ( s.obj1 != null ) {
        if ( typeof( s.obj1.preSharpen ) === "function" ) {
            toret = s.obj1.preSharpen();
        } else {
            toret = this.exe( s );
        }

        if ( typeof( s.obj1.postSharpen ) === "function" ) {
            s.obj1.postSharpen();
        }
    }

    return toret;
};
```
