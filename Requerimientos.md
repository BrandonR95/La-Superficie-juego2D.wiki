ID | Módulo | Requerimiento | Descripción
-- | -- | -- | --
RQ01 | Jugador | Movimiento horizontal | El jugador puede moverse hacia la izquierda y hacia la derecha utilizando el teclado.
RQ02 | Jugador | Salto y gravedad | El jugador puede saltar y está sujeto a la gravedad, que lo hace caer.
RQ03 | Jugador | Colisiones con plataformas | El jugador colisiona con las plataformas y no puede atravesarlas.
RQ04 | Jugador | Sistema de vida | El jugador tiene una vida máxima definida en la tabla de parámetros. Si su vida llega a 0, pierde la partida.
RQ05 | Jugador | Invulnerabilidad temporal | Cuando el jugador recibe daño, obtiene un breve período de invulnerabilidad durante el cual no puede recibir daño nuevamente.
RQ06 | Filtros | Consumo del filtro | El filtro activo de la máscara se desgasta progresivamente con el paso del tiempo.
RQ07 | Filtros | Cambio automático de filtro | Cuando el filtro activo llega a 0, se reemplaza automáticamente por otro filtro disponible en el inventario.
RQ08 | Filtros | Daño por falta de filtros | Si el jugador se queda sin filtros, pierde vida cada segundo hasta conseguir otro filtro o morir.
RQ09 | Arma y munición | Disparo de proyectiles | El jugador dispone de un arma que dispara proyectiles en la dirección hacia la que está mirando.
RQ10 | Arma y munición | Consumo de munición | Cada disparo consume una unidad de munición. Si no tiene munición disponible, el jugador no puede disparar.
RQ11 | Arma y munición | Tiempo entre disparos | El arma establece un tiempo de espera entre disparos consecutivos.
RQ12 | Recolectables | Tipos de recolectables | Existen tres tipos de objetos recolectables: filtros, munición y comida.
RQ13 | Recolectables | Recolección de objetos | Cuando el jugador toca un recolectable, este se agrega a su inventario y desaparece del nivel.
RQ14 | Enemigos | Variantes de mutantes | Existen tres variantes de mutantes que comparten el mismo comportamiento y se diferencian únicamente por su textura.
RQ15 | Enemigos | Patrullaje de mutantes | Los mutantes se desplazan de un lado a otro sobre la plataforma en la que se encuentran.
RQ16 | Enemigos | Vida y daño de los mutantes | Los mutantes tienen puntos de vida y reciben daño de los proyectiles. Cuando su vida llega a 0, desaparecen.
RQ17 | Enemigos | Contacto con enemigos | Cuando el jugador toca a un mutante, recibe daño.
RQ18 | Trampas y caídas | Trampas ambientales | Existen dos tipos de trampas: charco radiactivo y viga rota. Ambas causan daño al jugador al entrar en contacto con ellas.
RQ19 | Trampas y caídas | Caída al vacío | Si el jugador cae al vacío, pierde la partida.
RQ20 | Objetivo y fin | Objetivo del nivel | El nivel termina en una entrada al metro.
RQ21 | Objetivo y fin | Condición de acceso | La entrada al metro solo se abre si el jugador posee la cantidad mínima de comida requerida.
RQ22 | Objetivo y fin | Condiciones de victoria y derrota | El jugador gana al entrar por la entrada abierta del metro. Pierde si su vida llega a 0 o cae al vacío.
RQ23 | Interfaz (HUD) | Visualización de información | La pantalla muestra la información de vida, filtro, munición y comida del jugador.

OJO!! Los requerimientos son cambiantes, y esto se vera reflejado a medida que avance el proyecto y sea necesario
