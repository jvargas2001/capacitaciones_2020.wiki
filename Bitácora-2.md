Para cumplir el desafío semanal, lo primero que hice fue crearme una cuenta en GitHub (evidentemente) para obtener una copia del repositorio de las Capacitaciones y luego descargarla en mi computador. En este proceso no hubieron inconvenientes debido a que las instrucciones estuvieron bastante claras en el tutorial entregado por docencia.
Posteriormente, utilizando el template “mov_duckiebot.py” del repositorio, modifiqué el código agregándole acciones al duckiebot para que tenga un movimiento más completo apretando las teclas del teclado.
Tras correr el archivo “mov_duckiebot.py” varias veces, y probando distintos valores para la velocidad lineal y angular, la parte de mi código que define el movimiento del duckiebot es la siguiente:

    #Acción predeterminada
    if key == ord('w'):
        action = np.array([0.44, 0.0])

    #Acciones agregadas
    if key == ord('s'):
        action = np.array([-0.44, 0.0])      #Avanzar en línea recta hacia atras

    if key == ord('d'):
        action = np.array([0.22, -0.66])     #Avanzar y doblar hacia la derecha

    if key == ord('a'):
        action = np.array([0.22, 0.66])      #Avanzar y doblar hacia la izquierda

    if key == ord('e'):
        action = np.array([0.0, -0.44])      #Girar quieto sobre su propio eje hacia la derecha

    if key == ord('q'):
        action = np.array([0.0, 0.44])       #Girar quieto sobre su propio eje hacia la izquierda

Puedo concluir que la misión fue cumplida con completo éxito, ya que durante la capacitación fue muy bien explicado el uso de GitHub y los repositorios, además que las instrucciones del material entregado por docencia estaban bien detalladas y el template del repositorio de Capacitaciones muy completo.