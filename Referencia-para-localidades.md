Localidades
===========

Una localidad es una [[Entidad|referencia-para-entidades]]. Las [[localidades|loc]] tienen los siguientes atributos y métodos:

* *num*

    Se trata del número de la localidad. Todas las localidades (así como los objetos y personas) tienen un número único.

* *id*

    Todas las [[localidades|loc]] tienen un *id* que es el que le proporcionó el usuario en el momento de crearla. Es el usuario el que tiene que preocuparse de que los *id*'s de las diferentes localidades no coincidan.

* *doEachTurn/hazCadaTurno*:

    Un método que se ejecuta tras cada turno, para esa localidad en concreto.

* *preExamine/preExamina*:

    Un método que se ejecuta antes de cada descripción de una localidad. El número de visitas **no** se ha actualizado, lo que quiere decir que como mínimo (en la primera visita), *this.getTimesExamined()* devolverá 0. Aunque en este método se puede hacer cualquier cosa (llamar a *ctrl.print(s)*, por ejemplo), el principal objetivo es manipular la descripción de la localidad. Si el método devuelve la cadena vacía, "", no se toma ninguna acción, pero si devuelve un texto *t* con al menos un carácter entonces la descripción de la localidad se sustituye por este texto *t*.

* *postExamine/postExamina*:

    Un método que se ejecuta tras cada descripción de una localidad. El número de visitas ya se ha actualizado, lo que quiere decir que como mínimo (en la primera visita), *this.getTimesExamined()* devolverá 1.

* *isLocListingObjectsInside*:

    Este método permite conocer si una localidad determinada está listando los objetos en su interior. El valor por defecto es **true**.

* *setLocListsObjectsInside*:

   Este método permite decidir si una localidad va a listar los objetos en su interior o no. Si no se aporta nada como parámetro, o este es true, entonces listará los objetos en su interior, con **false** no lo hará.


## LocTraits

Este objeto se encarga de los comportamientos por defecto de las localidades. De cara al usuario, los siguientes métodos son interesantes:

* *isLocListingObjectsInside*:

    Este método permite conocer si una localidad determinada está en las descripciones listando los objetos en su interior. El valor por defecto es **true**.

    ```javascript
    if ( LocTraits.isLocListingObjectsInside() ) {
        LocTraits.setLocListsObjectsInside( false );    // Ninguna localidad listará sus objetos.
    }
    ```

* *setLocListsObjectsInside*:

    Este método permite decidir si una localidad va a listar en las descripciones los objetos en su interior o no. Si no se aporta nada como parámetro, o este es true, entonces listará los objetos en su interior, con **false** no lo hará.

    ```javascript
    LocTraits.setLocListsObjectsInside( false );    // Ninguna localidad listará sus objetos.
    ```
