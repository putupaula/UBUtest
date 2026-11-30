ESTA BRANCH ES COMIENZA CON EL INDEX DE MI PAGINA WEB, dentro hay un link que redirecciona a esta con el juego hosteado ahi



El css define el body de todo el texto y añade tags para la caja de record, marcador, pantalla, paleta, pelota, ladrillo y botón
define estos con width, heigth, padding, color, bordes, fuentes, etc.

El HTML lo usa para definir las divisiones, variables y orden del texto en la pagina y etc.

JavaScript introduce todas las variables de pantalla, pelota, vidas, define los records en el localStorage del browser

define los valores que puede tener la paleta para que no se salga de la pantalla, failsafes por si no esta iniciado el juego, checks de vidas, además de asegurar que no se actualize el high score por si es menor al que ya hay.
También define los valores de velocidad que tiene la pelota al rebotar con las paredes, ladrillos o techo y states para checkear si la pelota esta en colision con un ladrillo. Una vez que se  rompen todos los ladrillos se acaba el juego y da un mensaje final antes de reiniciar, personalizado con tus vidas y score.
