# Proyecto-Analisis-de-Ofensiva-en-Futbol-Americano

## Herramienta de scouting y analisis tactico defensivo

Ideado y realizado por: Daniel Reyes (A01716056)

### Contexto

En el futbol americano cada jugada es una batalla mental donde la estrategia lo es todo. El equipo atacante tiene cuatro oportunidades para avanzar diez yardas con el balon, mientras que el equipo defensivo tiene la mision de detenerlos por completo a toda costa.

Para frenar al rival, la defensa necesita leer la mente del contrincante. Los equipos atacantes suelen dejar huellas y repetir sus jugadas favoritas segun las yardas que les falten o la forma en que se acomoden en la cancha.

Aqui es donde entra la magia de este proyecto. Esta herramienta funciona como el arma secreta del entrenador defensivo: recopila cada movimiento del rival, analiza sus habitos y descifra sus patrones en segundos. Con este sistema, la defensa sabra si el ataque planea correr o lanzar el balon antes de que la jugada comience, dandoles la ventaja tactica perfecta para anticiparse, dominar el campo y ganar el partido.

### Objetivo

Desarrollar una aplicacion de software que automatice el analisis de scouting de equipos rivales de futbol americano. El sistema permite registrar las decisiones ofensivas del rival bajo distintos escenarios de juego (equipo, formacion ofensiva, down, yardas por avanzar y tipo de jugada) para procesar estadisticas descriptivas en tiempo real y entregar recomendaciones defensivas basadas en datos, tendencias y porcentajes.

## Algoritmo

### Entrada

* `equipo_rival` (str): siglas del equipo rival en texto.
* `down` (int): numero entero de oportunidad (`1`, `2`, `3` o `4`).
* `yardas` (int): numero entero de yardas por avanzar.
* `formacion` (int): numero entero de opcion de formacion ofensiva (`1` a `4`).
* `tipo_jugada` (int): numero entero de opcion de jugada (`1` o `2`).

### Proceso

Inicio

1. Definir variables:
   - `equipo_rival` (str)
   - `down`, `yardas`, `formacion`, `tipo_jugada` (int)
   - `cont_pase`, `cont_carrera`, `total_jugadas` (int)
   - `porcentaje_pase`, `porcentaje_carrera` (float)
   - `comenzar`, `respuesta`, `ver_resultados`, `sugerencia` (str)
   - `registro_jugadas` (list vacia)
   - `jugada_registrada` (list)
2. Mostrar `"Ingrese las siglas del equipo rival:"`.
3. Leer `equipo_rival`.
4. Asignar `comenzar = "Si"`.
5. Mientras `comenzar` sea igual a `"Si"` hacer:
   - 5.1. Mostrar `"Ingrese el numero de Down (1, 2, 3 o 4):"`.
   - 5.2. Leer `down`.
   - 5.3. Mostrar `"Ingrese las yardas por avanzar:"`.
   - 5.4. Leer `yardas`.
   - 5.5. Mostrar `"Ingrese la opcion de formacion ofensiva:"`.
   - 5.6. Leer `formacion`.
   - 5.7. Mostrar `"Ingrese el tipo de jugada (1: Pase, 2: Carrera):"`.
   - 5.8. Leer `tipo_jugada`.
   - 5.9. Agrupar `equipo_rival`, `formacion`, `down`, `yardas` y `tipo_jugada` en `jugada_registrada`.
   - 5.10. Agregar `jugada_registrada` a `registro_jugadas`.
   - 5.11. Mostrar `"Desea ingresar otra jugada? (Si / No):"`.
   - 5.12. Leer `respuesta`.
   - 5.13. Si `respuesta` es igual a `"No"` entonces:
     - 5.13.1. Asignar `comenzar = "No"`.
   - 5.14. Fin Si.
6. Fin Mientras.
7. Asignar `cont_pase = 0`.
8. Asignar `cont_carrera = 0`.
9. Para cada `jugada` en `registro_jugadas` hacer:
   - 9.1. Si el equipo, la formacion y el down de `jugada` coinciden entonces:
     - 9.1.1. Si el tipo de jugada es `1` entonces:
       - 9.1.1.1. Asignar `cont_pase = cont_pase + 1`.
     - 9.1.2. Si el tipo de jugada es `2` entonces:
       - 9.1.2.1. Asignar `cont_carrera = cont_carrera + 1`.
     - 9.1.3. Fin Si.
   - 9.2. Fin Si.
10. Fin Para.
11. Asignar `total_jugadas = cont_pase + cont_carrera`.
12. Si `total_jugadas` es mayor a `0` entonces:
    - 12.1. Asignar `porcentaje_pase = (cont_pase / total_jugadas) * 100`.
    - 12.2. Asignar `porcentaje_carrera = (cont_carrera / total_jugadas) * 100`.
    - 12.3. Si `porcentaje_pase` es mayor o igual a `65` entonces:
      - 12.3.1. Asignar `sugerencia = "Tendencia fuerte al pase: Mandar paquete Nickel y cobertura de pase"`.
    - 12.4. Si `porcentaje_carrera` es mayor o igual a `65` entonces:
      - 12.4.1. Asignar `sugerencia = "Tendencia fuerte a la carrera: Mandar paquete Base y cerrar huecos"`.
    - 12.5. De lo contrario:
      - 12.5.1. Asignar `sugerencia = "Tendencia balanceada: Mantener defensiva equilibrada"`.
    - 12.6. Fin Si.
13. De lo contrario:
    - 13.1. Asignar `porcentaje_pase = 0.0`.
    - 13.2. Asignar `porcentaje_carrera = 0.0`.
    - 13.3. Asignar `sugerencia = "Sin datos suficientes para esta situacion"`.
14. Fin Si.
15. Guardar `registro_jugadas` en el archivo `Jugadas_Preseleccionadas.txt`.
16. Mostrar `"Desea desvelar los porcentajes y la recomendacion? (Si / No):"`.
17. Leer `ver_resultados`.
18. Si `ver_resultados` es igual a `"Si"` entonces:
    - 18.1. Mostrar `"Porcentaje de pase: "`, `porcentaje_pase`.
    - 18.2. Mostrar `"Porcentaje de carrera: "`, `porcentaje_carrera`.
    - 18.3. Mostrar `"Sugerencia defensiva: "`, `sugerencia`.
19. Fin Si.

Fin

### Salida

* `porcentaje_pase` (float): porcentaje historico de jugadas de pase.
* `porcentaje_carrera` (float): porcentaje historico de jugadas de carrera.
* `sugerencia` (str): recomendacion tactica defensiva en texto.

## Informacion antes de usar

1. **Usar el equipo GB para pruebas:** Recomiendo consultar directamente con las siglas `GB` (Green Bay Packers), ya que es el unico equipo que ya cuenta con jugadas preestablecidas en todas las opciones y combinaciones del sistema, y asi no se vuelve tedioso crear para ver el funcionamiento. Los demas equipos (`KC`, `SF`, `DAL`, `BAL`, `PHI`) no tienen historial precargado, por lo que para analizarlos primero deberas registrar sus jugadas manualmente.
2. **Captura numerica estricta:** En las opciones de menu, formacion (`1` a `4`), down (`1` a `4`), yardas por conseguir y tipo de jugada (`1` o `2`), ingresa unicamente numeros enteros. Si escribes letras o simbolos en esos campos, el programa se detendra por error de conversion.
3. **No modificar manualmente el archivo de datos:** El archivo `Jugadas_Preseleccionadas.txt` guarda cada jugada en una linea con 5 valores separados por comas (`Equipo,Formacion,Down,Yardas,Tipo`).
4. **SIEMPRE**: utilizar los numeros que esta pidiendo, si se ingresa un numero o letra diferente automaticamente marcara error. Recuerda que va por rangos, asegurarse de ver el rango bien antes de ingresar.

## Funciones del programa

Funciones propias (`program.py` y `recomendaciones_coach.py`):

* `seleccionar_jugada()`: Solicita al usuario por consola las siglas del equipo rival, la formacion ofensiva, el down, las yardas por avanzar y el tipo de jugada, devolviendo una lista con los datos registrados.
* `obtener_nombre_equipo(siglas)`: Recorre la matriz constante `EQUIPOS` para traducir las siglas ingresadas (por ejemplo, `KC`) al nombre oficial de la franquicia (`Kansas City Chiefs`).
* `sugerir_defensiva(porcentaje_pase, porcentaje_carrera, down, yardas_rango)`: Evalua la situacion de juego y los porcentajes historicos calculados para recomendar el paquete y la cobertura defensiva adecuada.

## Referencias al API de Python 3

* `open(file, mode)`: Abre el archivo `Jugadas_Preseleccionadas.txt` en modo `"a+"` para cargar el historial existente al iniciar el programa y en modo `"a"` para guardar nuevas jugadas sin sobrescribir las anteriores.  
  https://docs.python.org/3/library/functions.html#open
* `file.seek(offset)`: Reposiciona el cursor de lectura al byte `0` (inicio del archivo) tras abrirlo en modo `"a+"` para poder recorrer todos los registros guardados.  
  https://docs.python.org/3/tutorial/inputoutput.html#methods-of-file-objects
* `str.strip()` y `str.split(sep)`: Eliminan los saltos de linea de cada registro del archivo `.txt` y dividen los valores separados por comas en una lista.  
  https://docs.python.org/3/library/stdtypes.html#str.strip  
  https://docs.python.org/3/library/stdtypes.html#str.split
* `str.upper()`: Convierte a mayusculas las siglas del equipo ingresadas por el usuario para evitar errores de coincidencia.  
  https://docs.python.org/3/library/stdtypes.html#str.upper
* `list.append(x)`: Agrega cada jugada registrada como una sublista dentro de la matriz `base_de_datos` en memoria.  
  https://docs.python.org/3/tutorial/datastructures.html#more-on-lists

## Notas del autor

Este proyecto nace de la pasion por el futbol americano y el analisis tactico aplicado al deporte. Aunque esta disenado para analizar jugadas ofensivas de la NFL a nivel de consola, la logica de recopilacion de datos situacionales y calculo de probabilidades es escalable a cualquier disciplina deportiva donde la estrategia y la anticipacion marquen la diferencia entre la victoria y la derrota.

Gracias por usarlo, y por enseñarme todo esto, muchas gracias!!
