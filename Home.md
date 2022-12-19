Welcome to the Bingo wiki!


![image](https://user-images.githubusercontent.com/111749007/208065834-a90875a6-4b11-44bf-8ba6-b875df1284dc.png)

# Desarrollo de Software

## Análisis
![image](https://user-images.githubusercontent.com/87098611/208068842-401067d0-a643-4a7a-8cfc-923d68876705.png)

1. Casos de uso

![74j22z](https://user-images.githubusercontent.com/87098611/208069615-29e39285-5175-433e-bd7f-257832c9c225.jpg)

## Diseño

### De datos
### Arquitectura

1. Función Bola():
   Array con todas las posibilidades (bolas)
   Numero de bolas que se han sacado
   Se escoge un numero aleatorio que tenga como máximo el numero de bolas menos el numero de bolas que se han sacado
   Se escoge como bola la que hay en la posición del array que se ha generado
   Se intercambia la posición que se ha sacado con la posición máximo numero de bolas menos el numero de bolas que se han sacado
   Se suma uno al numero de bolas que se han sacado
   Y se devuelve la bola :)

2. Función Generar_Carton():
   Se generan las posiciones bloqueadas, teniendo en cuenta que no haya ninguna columna bloqueada, y haya cuatro bloqueadas por fila
   Por cada columna:
     Si se esta estableciendo a partir de la segunda columna, se generan tres números aleatorios diferentes entre el 0 y el 9
     Si no, se generan tres números aleatorios y diferentes entre el 0 y el 8
     Se ordenan los números de menor a mayor
     Se recorre el cartón estableciendo el valor de las casillas de la columna con el valor de la posición equivalente de los números generados de forma 
     aleatoria siempre que esa casilla no este bloqueada, si esta bloqueada su valor se mantendrá en 0.
   
   
### Diseño de interfaz
### Diseño a nivel de componentes

## Construcción
## Pruebas
## Explotación y mantenimiento