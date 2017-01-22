Miscelánea
==========
Hay varias funciones del módulo **ctrl** que son interesantes desde el punto de vista del autor para la interacción con los objetos, personajes y localidades.

- Módulo lugares/places. *doDesc()*/*hazDesc()*: Fuerza la redescripción de la localidad. En el siguiente ejemplo, al examinar el armario se encuentran los pantalones.

```javascript
objArmario.preExamine = function() {
    var toret = objArmario.desc;

    if ( ctrl.lugares.limbo.tiene( objPantalones ) ) {
        objPantalones.moveTo( locHabitacion );
        ctrl.lugares.hazDesc();
        toret = "¡Has encontrado unos ${pantalones, coger pantalones} en el armario!";
    }

    return toret;
}
```
- *updateDesc(desc)*/*actualizaDesc()*: Actualiza la descripción de la localidad. No borra el área de respuestas, y si se le pasa una descripción alternativa, la utiliza en lugar de emplear la propia de la localidad. Si en el ejemplo anterior, la localidad tiene un *preLook()*, no va a ser disparado con *hazDesc()* ni con *updateDesc()*. Así, se puede simular de la siguiente forma:

```javascript
objArmario.preExamine = function() {
    var toret = objArmario.desc;

    if ( ctrl.lugares.limbo.tiene( objPantalones ) ) {
        objPantalones.moveTo( locHabitacion );
        ctrl.lugares.updateDesc( ctrl.lugares.getCurrentLoc().preLook() );
        toret = "¡Has encontrado unos ${pantalones, coger pantalones} en el armario!";
    }

    return toret;
}
```

- *goto()*/*irA()*: Permite llevar al jugador a otra localidad diferente de la que se encuentra, forzando una redescripción.

```javascript
objTunel.preEnter = function() {
    ctrl.goto( locEntradaTunel );
    return "Te has adentrado en las profundidades...";
}
```

- *isPresent()*/*estaPresente()*: Devuelve verdadero cuando el objeto pasado por parámetro es llevado por el jugador o está en la localidad actual. No tiene en cuenta que el objeto esté dentro de un contenedor, aunque esté en la localidad actual.

```javascript
objArmario.preOpen = function() {
    var toret = "No puedes abrirlo.";

    if ( ctrl.estaPresente( objLlave ) ) {
        toret = "¡Lo has abierto!";
        objCuchillo.moveTo( objArmario.owner );
    }

    return toret;
}
```

* *isObjAround()*/*estaObjPresente()*: Devuelve el objeto cuando cuando el nombre (o un sinónimo) de ese objeto pasado por parámetro es llevado por el jugador o está en la localidad actual. No tiene en cuenta que el objeto esté dentro de un contenedor, aunque esté en la localidad actual.

```javascript
objArmario.preOpen = function() {
    var toret = "No puedes abrirlo.";

    if ( ctrl.estaObjPresente( "llave" ) !== null ) {
        toret = "¡Lo has abierto!";
        objCuchillo.moveTo( objArmario.owner );
    }

    return toret;
}
```

* *print(s)*: Muestra un mensaje en el área de respuestas de la pantalla.

```javascript
pnjPuma.daemon = function() {
    if ( pnjPuma.owner == ctrl.lugares.devLocActual() ) {
        ctrl.print( "Contemplas horrorizado como un puma te observa, encaramado a un gran árbol." );
    }

    return;
}
```

* *clearAnswers()/eliminaRespuestas()*: Limpia el área de respuestas de la pantalla.

```javascript
pnjPuma.daemon = function() {
    if ( pnjPuma.owner == ctrl.lugares.devLocActual() ) {
        ctrl.clearAnswers();
        ctrl.print( "Contemplas horrorizado como un puma te observa, encaramado a un gran árbol." );
    }

    return;
}
```

* *endGame(txt, pic)/terminaJuego(txt, pic)*: Termina el juego, mostrando un texto y una imagen.

```javascript
objTesoro.preTake = function() {
    ctrl.endGame( "¡Has conseguido el tesoro!¡Has ganado!", "res/fin.jpg" );
}
```
