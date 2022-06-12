# Personajes

Los personajes, incluyendo al jugador, son objetos de la clase **ctrl.personas.Persona**, y se utiliza la función *ctrl.personas.creaPersona()* para crearlos. Admite el nombre del personaje, los nombres que el jugador puede utilizar para referirse a él (como un vector simple), la descripción, y la localidad inicial (que puede ser **loc.lugares.limbo** si no queremos "traerlo" al juego hasta que se cumpla alguna condición).

El siguiente ejemplo está tomado de la aventura [Montecristo](https://baltasarq.github.io/montecristo/).

```javascript
const pnjNaufrago = ctrl.personas.creaPersona( "naufrago",
                    [ "hombre", "persona", "marino" ],
                    "Tiene pinta de llevar mucho tiempo aqu&iacute;.",
                    locCantiles
);
```

Ini
---

Puede redefinirse una función *ini()* que será ejecutada antes del comienzo del juego. Por defecto, esta función no hace nada.

```javascript
const pnjNaufrago = ctrl.personas.creaPersona( "naufrago",
                    [ "hombre", "persona", "marino" ],
                    "Tiene pinta de llevar mucho tiempo aqu&iacute;.",
                    locCantiles
);

pnjNaufrago.ini = function() {
    this.preTalk = function() {
        return "Ohhhh...";
    };
};
```

