Lista de acciones
=================
Las siguientes son todas las acciones soportadas por la librería.

|Acción|Significado|Verbos
|------|-----------|------
*examine*|examinar un objeto|"x", "ex", "examina", "examinar", "examino"
*attack*|| golpear un personaje o un objeto|"ataca", "atacar", "ataco", "mata", "matar", "mato", "golpea", "golpear", "golpeo", "patea", "patear", "pateo", "rompe", "romper", "rompo"
*look*|describir la localidad|"m", "mira", "mirar", "miro"
*inv*|inventario de objetos llevados|"i", "inv", "inventario"
*go*|moverse de una localidad a otra|"ir", "ve", "vete", "voy"
*exits*|listar las salidas|"salida", "salidas", "exits"
*enter*| entrar por un objeto|"entra", "entrar", "entro"
*exit*|salir de un objeto|"sal", "salir", "salgo"
*push*|empujar un objeto|"empuja", "empujar", "empujo", "mueve", "mover", "muevo"
*pull*|tirar de un objeto|"tira", "tirar", "tiro", "arrastra", "arrastrar", "arrastro"
*drop*|dejar un objeto|"deja", "dejar", "dejo", "tira", "tirar", "tiro", "suelta", "soltar", "suelto", "lanzar", "lanza", "lanzo"
*take*|coger un objeto|"coge", "coger", "cojo", "toma", "tomar", "tomo"
*open*|abrir un objeto|"abre", "abrir", "abro"
*close*|cerrar un objeto|"cierra", "cerrar", "cierro"
*swim*|nadar|"nada", "nadar", "nado", "bucear", "bucea", "buceo"
*talk*|hablar con algo o alguien|"habla", "hablar", "hablo"
*search*|registrar algo|"registra", "registrar", "registro", "busca", "buscar", "busco", "rebusca", "rebuscar", "rebusco"
*listen*|escuchar|"escucha", "escuchar", "escucho", "oir", "oye", "oigo"
*jump*|saltar|"salta", "saltar", "salto"
*shout*|gritar|"grita", "gritar", "grito"
*sleep*|dormir|"duerme", "dormir", "duermo"
*taste*|probar algo|"prueba", "probar", "pruebo", "lame", "lamer", "lamo"
*touch*|tocar o acariciar|"toca", "tocar", "toco", "acaricia", "acariciar", "acaricio"
*smell*|oler|"huele", "huelele", "oler", "olerle", "huelo"
*have*|comer o beber algo|"come", "comer", "como", "bebe", "beber", "bebo"
*descend*|bajarse de algo|"bajar", "baja", "bajo", "destrepar", "destrepa", "destrepo", "descender", "desciende", "desciendo"
*climb*|subirse a algo|"sube", "subete", "subir", "subirse", "subo", "escala", "escalar", "escalo", "trepar", "trepa", "trepo"||
*shake*|agitar algo|"agita", "agitar", "agito", "sacude", "sacudir", "sacudo"||
*show*|mostrar algo|"muestra", "mostrar", "muestro"
*give*|dar algo|"da", "dale", "dar", "darle", "doy", "entrega", "entregale", "entregar", "entregarle", "entrego"||
*tie*|atar algo con algo más|"ata", "atale", "atar", "atarle", "ato"||
*dig*|cavar algo con algo más|"cava", "cavar", "cavo", "excava", "excavar", "excavo"
*insert*|introducir algo en algo más|"mete", "meter", "meto", "inserta", "insertar", "inserto"||
*extract*|sacar algo de algún sitio|"saca", "sacar", "saco", "extrae", "extraer", "extraigo"
*wear*|vestirse con algo|"viste", "vestir", "vestirse", "visto", "ponte", "ponerse", "ponerte", "pongo"
*disrobe*|desvestirse de algo|"desviste", "desvestir", "desvestirse", "desvisto", "quitate", "quitarse", "quitate", "quito", "quita"
*start*|arrancar o encender algo|"arranca", "arrancar", "arranco", "enciende", "encender", "enciendo"
*shutdown*|apagar algo|"apaga", "apagar", "apago"

Por supuesto, existen varias transformaciones (automáticas, el autor no tiene forma de prevenirlas):

Acción   |Diferencia                         |Se traduce a
---------|-----------------------------------|------------
*look*   |mirar algo                         |*examine*
*look*   |mirar en algo                      |*search*
*put*    |ponerse algo                       |*wear*
*put*    |poner algo sobre algo o en algo más|*drop*
*insert* |insertar algo en algo más          |*drop*
*extract*|sacar algo de algo más             |*take*
*pull*   |tirar algo                         |*drop*
*jump*   |saltar a/sobre algo                |*climb*
*descend*|bajar (sin más)                    |*go*
*climb*  |subir (sin más)                    |*go*