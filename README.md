PROYECTO ANALISIS DE OFENSIVA EN FUTBOL AMERICANO

Ideado y realizado por: Daniel Reyes (A01716056)

DESCRIPCION DEL PROYECTO

En el futbol americano cada jugada es una batalla mental donde la estrategia lo es todo. El equipo atacante tiene cuatro oportunidades para avanzar diez yardas con el balon, mientras que el equipo defensivo tiene la mision de detenerlos por completo a toda costa.

Para frenar al rival, la defensa necesita leer la mente del contrincante. Los equipos atacantes suelen dejar huellas y repetir sus jugadas favoritas segun las yardas que les falten o la forma en que se acomoden en la cancha.

Aqui es donde entra la magia de este proyecto. Esta herramienta funciona como el arma secreta del entrenador defensivo: recopila cada movimiento del rival, analiza sus habitos y descifra sus patrones en segundos. Con este sistema, la defensa sabra si el ataque planea correr o lanzar el balon antes de que la jugada comience, dandoles la ventaja tactica perfecta para anticiparse, dominar el campo y ganar el partido.

INFORMACION ANTES DE USAR

1. Usar el equipo GB para pruebas: Recomiendo consultar directamente con las siglas GB (Green Bay Packers), ya que es el unico equipo que ya cuenta con jugadas preestablecidas en todas las opciones y combinaciones del sistema, y asi no se vuelve tedioso crear para ver el funcionamiento. Los demas equipos (KC, SF, DAL, BAL, PHI) no tienen historial precargado, por lo que para analizarlos primero deberas registrar sus jugadas manualmente.

2. Captura numerica estricta: En las opciones de menu, formacion (1 a 4), down (1 a 4), yardas por conseguir y tipo de jugada (1 o 2), ingresa unicamente numeros enteros. Si escribes letras o simbolos en esos campos, el programa se detendra por error de conversion.

3. No modificar manualmente el archivo de datos: El archivo Jugadas_Preseleccionadas.txt guarda cada jugada en una linea con 5 valores separados por comas (Equipo,Formacion,Down,Yardas,Tipo). 

OBJETIVO

Desarrollar una aplicacion de software que automatice el analisis de scouting de equipos rivales de futbol americano. El sistema permite registrar las decisiones ofensivas del rival bajo distintos escenarios de juego (equipo, formacion ofensiva, down, yardas por avanzar y tipo de jugada) para procesar estadisticas descriptivas en tiempo real y entregar recomendaciones defensivas basadas en datos, tendencias y porcentajes.

FUNCIONES DEL PROGRAMA Y REFERENCIAS AL API DE PYTHON

Funciones propias (program.py y recomendaciones_coach.py):

- seleccionar_jugada(): Solicita al usuario por consola las siglas del equipo rival, la formacion ofensiva, el down, las yardas por avanzar y el tipo de jugada, devolviendo una lista con los datos registrados.

- obtener_nombre_equipo(siglas): Recorre la matriz constante EQUIPOS para traducir las siglas ingresadas (por ejemplo, KC) al nombre oficial de la franquicia (Kansas City Chiefs).

- sugerir_defensiva(porcentaje_pase, porcentaje_carrera, down, yardas_rango): Evalua la situacion de juego y los porcentajes historicos calculados para recomendar el paquete y la cobertura defensiva adecuada.


Funciones y metodos de la biblioteca estandar (API de Python):

- open(file, mode): Abre el archivo Jugadas_Preseleccionadas.txt en modo a+ para cargar el historial existente al iniciar el programa y en modo a para guardar nuevas jugadas sin sobrescribir las anteriores.
  Referencia API: https://docs.python.org/3/library/functions.html#open

- file.seek(offset): Reposiciona el cursor de lectura al byte 0 (inicio del archivo) tras abrirlo en modo a+ para poder recorrer todos los registros guardados.
  Referencia API: https://docs.python.org/3/tutorial/inputoutput.html#methods-of-file-objects

- str.strip() y str.split(sep): Eliminan los saltos de linea de cada registro del archivo .txt y dividen los valores separados por comas en una lista.
  Referencia API (strip): https://docs.python.org/3/library/stdtypes.html#str.strip
  Referencia API (split): https://docs.python.org/3/library/stdtypes.html#str.split

- str.upper(): Convierte a mayusculas las siglas del equipo ingresadas por el usuario para evitar errores de coincidencia.
  Referencia API: https://docs.python.org/3/library/stdtypes.html#str.upper

- list.append(x): Agrega cada jugada registrada como una sublista dentro de la matriz base_de_datos en memoria.
  Referencia API: https://docs.python.org/3/tutorial/datastructures.html#more-on-lists

Pseudocodigo final:
Entrada

Equipo rival: Texto
Down o numero de oportunidad: Numero entero (1, 2, 3 o 4)
Yardas por avanzar: Numero entero
Formacion ofensiva: Numero entero de opcion
Tipo de jugada: Numero entero de opcion

Proceso

1. Inicio
2. Definir variables:
   equipo_rival como texto
   down, yardas, formacion, tipo_jugada como entero
   cont_pase, cont_carrera, total_jugadas como entero
   porcentaje_pase, porcentaje_carrera como decimal
   comenzar, respuesta, ver_resultados, sugerencia como texto
   registro_jugadas como lista vacia
   jugada_registrada como lista
3. Mostrar "Ingrese las siglas del equipo rival:"
4. Leer equipo_rival
5. Asignar comenzar = "Si"
6. Mientras comenzar sea igual a "Si" hacer:
   6.1. Mostrar "Ingrese el numero de Down (1, 2, 3 o 4):"
   6.2. Leer down
   6.3. Mostrar "Ingrese las yardas por avanzar:"
   6.4. Leer yardas
   6.5. Mostrar "Ingrese la opcion de formacion ofensiva:"
   6.6. Leer formacion
   6.7. Mostrar "Ingrese el tipo de jugada (1: Pase, 2: Carrera):"
   6.8. Leer tipo_jugada
   6.9. Agrupar equipo_rival, formacion, down, yardas y tipo_jugada en jugada_registrada
   6.10. Agregar jugada_registrada a registro_jugadas
   6.11. Mostrar "Desea ingresar otra jugada? (Si / No):"
   6.12. Leer respuesta
   6.13. Si respuesta es igual a "No" entonces:
         Asignar comenzar = "No"
   6.14. Fin Si
7. Fin Mientras
8. Asignar cont_pase = 0
9. Asignar cont_carrera = 0
10. Para cada jugada en registro_jugadas hacer:
    10.1. Si el equipo, la formacion y el down de jugada coinciden entonces:
          10.1.1. Si el tipo de jugada es 1 entonces:
                  Asignar cont_pase = cont_pase + 1
          10.1.2. Si el tipo de jugada es 2 entonces:
                  Asignar cont_carrera = cont_carrera + 1
          10.1.3. Fin Si
    10.2. Fin Si
11. Fin Para
12. Asignar total_jugadas = cont_pase + cont_carrera
13. Si total_jugadas es mayor a 0 entonces:
    13.1. Asignar porcentaje_pase = (cont_pase / total_jugadas) * 100
    13.2. Asignar porcentaje_carrera = (cont_carrera / total_jugadas) * 100
    13.3. Si porcentaje_pase es mayor o igual a 65 entonces:
          Asignar sugerencia = "Tendencia fuerte al pase: Mandar paquete Nickel y cobertura de pase"
    13.4. Si porcentaje_carrera es mayor o igual a 65 entonces:
          Asignar sugerencia = "Tendencia fuerte a la carrera: Mandar paquete Base y cerrar huecos"
    13.5. De lo contrario:
          Asignar sugerencia = "Tendencia balanceada: Mantener defensiva equilibrada"
    13.6. Fin Si
14. De lo contrario:
    14.1. Asignar porcentaje_pase = 0.0
    14.2. Asignar porcentaje_carrera = 0.0
    14.3. Asignar sugerencia = "Sin datos suficientes para esta situacion"
15. Fin Si
16. Guardar registro_jugadas en el archivo Jugadas_Preseleccionadas.txt
17. Mostrar "Desea desvelar los porcentajes y la recomendacion? (Si / No):"
18. Leer ver_resultados
19. Si ver_resultados es igual a "Si" entonces:
    19.1. Mostrar "Porcentaje de pase: ", porcentaje_pase
    19.2. Mostrar "Porcentaje de carrera: ", porcentaje_carrera
    19.3. Mostrar "Sugerencia defensiva: ", sugerencia
20. Fin Si
21. Fin

Salida

Porcentaje_Pase: Numero decimal
Porcentaje_Carrera: Numero decimal
Sugerencia: Texto

NOTAS DEL AUTOR

Este proyecto nace de la pasion por el futbol americano y el analisis tactico aplicado al deporte. Aunque esta disenado para analizar jugadas ofensivas de la NFL a nivel de consola, la logica de recopilacion de datos situacionales y calculo de probabilidades es escalable a cualquier disciplina deportiva donde la estrategia y la anticipacion marquen la diferencia entre la victoria y la derrota.
Gracias por usarlo, y por enseñarme todo esto, muchas gracias!!

