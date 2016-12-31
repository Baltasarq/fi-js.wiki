Localidades
===========

Una localidad es una [[Entidad|referencia-para-entidades]]. Las [[localidades|loc]] tienen los siguientes atributos y métodos:

* *num*

    Se trata del número de la localidad. Todas las localidades (así como los objetos y personas) tienen un número único.

* *id*

    Todas las [[localidades|loc]] tienen un *id* que es el que le proporcionó el usuario en el momento de crearla. Es el usuario el que tiene que preocuparse de que los *id*'s de las diferentes localidades no coincidan.

* *visits*

    El número de veces que se ha visitado la localidad.

* *doEachTurn/hazCadaTurno*:

    Un método que se ejecuta tras cada turno, para esa localidad en concreto.

* *postExamine/postExamina*:

    Un método que se ejecuta tras cada descripción de una localidad. El número de visitas ya se ha actualizado, lo que quiere decir que como mínimo *this.visits* será 1.
