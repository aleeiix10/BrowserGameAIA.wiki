## UserRol
Este modelo representa la relación entre los usuarios y sus roles dentro del sistema. Cada registro en este modelo se refiere a un usuario y su rol dentro del sistema.

* **user**: campo que establece una relación con el modelo de usuario predeterminado de Django a través de una clave externa (ForeignKey).
* **rol**: campo que almacena el rol del usuario en el sistema, con dos opciones (user y admin).

## Player
Este modelo representa la información del jugador dentro del sistema. Cada registro en este modelo se refiere a un jugador en particular, que está asociado con un usuario.

* **user**: campo que establece una relación uno a uno con el modelo de usuario predeterminado de Django (OneToOneField).
* **level**: campo que almacena el nivel del jugador en el juego.
* **experience**: campo que almacena la cantidad de experiencia del jugador.
* **current_life**: campo que almacena la cantidad actual de puntos de vida del jugador.
* **current_mana**: campo que almacena la cantidad actual de puntos de maná del jugador.

## GlobalOption
Este modelo representa las opciones globales del sistema, como la fecha de inicio y finalización de un evento, que no están asociadas con un usuario o jugador específico.

* **start_date**: campo que almacena la fecha y hora de inicio de un evento.
* **end_date**: campo que almacena la fecha y hora de finalización de un evento.

## Action
Este modelo representa las acciones que los jugadores pueden realizar dentro del sistema. Cada registro en este modelo representa una acción.

* **name**: campo que almacena el nombre de la acción.
* **category**: campo que almacena la categoría de la acción, que puede ser "Agressiva", "Defensiva" o "Neutra".
* **cost**: campo que almacena el costo de la acción.
* **succesPercentage**: campo que almacena el porcentaje de éxito de la acción.
* **points**: campo que almacena la cantidad de puntos otorgados por la acción.

## Event
Este modelo representa los eventos que ocurren en el sistema. Cada registro en este modelo representa un evento en particular.

* **action**: campo que establece una relación con el modelo Action a través de una clave externa (ForeignKey).
* **player**: campo que establece una relación con el modelo Player a través de una clave externa (ForeignKey).
* **timestamp**: campo que almacena la fecha y hora en que se realizó el evento.
* **success**: campo que indica si el evento fue exitoso o no.

## Log
Este modelo representa los registros de registro del sistema. Cada registro en este modelo representa un registro de registro.

* **user**: campo que establece una relación con el modelo de usuario predeterminado de Django a través de una clave externa (ForeignKey).
* **typeLog**: campo que almacena el tipo de registro, que puede ser "Info", "Warging", "Error" o "Fatal".
* **message**: campo que almacena el mensaje de registro.
* **created_at**: campo que almacena la fecha y hora en que se creó el registro. El argumento auto_now_add establece que este campo se establecerá automáticamente en la fecha y hora actual cuando se cree el registro. Además, la clase Meta especifica el orden en que se ordenarán los registros de registro (ordering).