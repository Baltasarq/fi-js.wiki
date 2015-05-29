Turnos jugados
==============

Cada vez que el jugador teclea una orden, se incrementan dos contadores de turnos: uno general, que es accesible mediante *ctrl.getTurns()*, que, en general, no está pensado para ser modificado directamente, y otro por el jugador que esté usando el usuario en ese momento. A este se accede directamente mediante la propiedad *turns*, y puede ser modificado como se desee.

Finalmente, cada vez que describe una localidad (bien sea porque se ha llegado a ella, o por que el usuario ha ejecutado una redescripción), el atributo *visits*, libremente accesible, se incrementa en uno.

- *ctrl.getTurns()/ctrl.devTurnos()*: Devuelve el número de turnos global.
- *ctrl.setNewTurn()/ctrl.ponNuevoTurno()*: Incrementa el número de turnos consumidos global, y el del jugador actual. Comprueba las alarmas.
- *ctrl.personas.getPlayer().turns*: Devuelve el número de turnos consumidos por el jugador actual.
- *ctrl.lugares.getCurrentLoc().visits*: Devuelve el número de visitas a la localidad actual.
