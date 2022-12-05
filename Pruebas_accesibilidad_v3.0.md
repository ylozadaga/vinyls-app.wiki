# 1. Aplicación Bajo Pruebas

## 1.1 Nombre: Vinyls App

## 1.2 Version: 2.0

## 1.3 Descripcion: 

Vinyls es una aplicacion movil android, que permite a coleccionistas de vinilos, gestionar los mismos. 

## 1.4 Funcionalidades a desarrollar

| Sprint | Duración | Funcionalidades a testear
|--|--|--
|S1| 2 semanas| HU01-HU02
|S2| 2 semanas| HU03-HU04-HU05
|S3| 2 semanas| HU06-HU07-HU08

# 2. Contexto de la Estrategia de Pruebas

## 2.1 Objetivos
- Evaluar la accesibilidad de la aplicación por medio de AccesibilityScanner y TallBack de Android.

## 2.2 Duracion de la Iteracion de Pruebas

Las pruebas se diseñarán/desarrollarán durante los Sprints planteados de desarrollo. Se tendrá un ingeniero asignado para esta tarea, por lo que la duración total de la iteración de pruebas equivaldría a 2 semanas por Sprint (3 Sprints - 6 semanas).

## 2.3 Presupuesto de Pruebas
### 2.3.1 Recursos Humanos
- (1) QA engineer junior, 8 horas semanales _(ad honoris)_.
### 2.3.2 Recursos Computacionales
- (1) Máquina personal-local, Intel Core i7 32gb-ram _(sin costos asociados)_.
## 2.4 Tecnicas, Niveles y Tipos de Pruebas 

Nivel | Tipo | Tecnica  
-- | -- | -- 
Integracion | Funcionales | API - Automatizadas 
Sistema| Funcionales| Manuales

## 2.5 Distribucion del Esfuerzo 

El 50% del esfuerzo semanal de QA engineer estará enfocado en las pruebas funcionales. El 50% restante se dividirá en partes iguales para la realización de pruebas tipo Positivas y Negativas.

# 3 Desarrollo de pruebas
## 3.1 Pruebas de accesibilidad
### 3.1.1 Pruebas con AccesibilityScanner
Se realiza un barrido general por todas las HU implementadas encontrándose los siguientes errores:
1. Menu inicial: se tiene como recomendación aumentar el contraste de colores, pues se tiene uno muy bajo.

![image](https://user-images.githubusercontent.com/98660561/205525134-861e1446-9aed-41b8-be0d-bc8b304de491.png)

2. Menu inicial y todas las demás: se encuentra como sugerencia hacer más grande el botón que realiza el retorno al home.

![image](https://user-images.githubusercontent.com/98660561/205525175-f5d72e47-b7a3-4269-8ae3-a7bba95586a6.png)

3. Botones de toda la aplicación: hay un contraste un poco bajo entre el fondo del botón y el fondo general de la aplicación.

![image](https://user-images.githubusercontent.com/98660561/205525361-6b8cd45e-be70-49c8-b92c-8d691d407b44.png)


### 3.1.2 Solución a los problemas usados:
1. Se utiliza un color amarillo más claro #FFC107 que permite un mayor contraste del label y el fondo de la aplicación.

![image](https://user-images.githubusercontent.com/98660561/205525553-943e5745-80cf-4c54-ae9b-646185ecaad2.png)

2. Se incrementa el tamaño del botón para retornar al home a 48dp x 48 dp.

![image](https://user-images.githubusercontent.com/98660561/205525695-a7686959-a988-4f23-af2c-32d05aa86812.png)

3. Se opta por colocar un color claro para el fondo de los botones #DBDCE0.

![image](https://user-images.githubusercontent.com/98660561/205525786-7fec75d4-bbee-4883-9e34-098dcb65572a.png)

![image](https://user-images.githubusercontent.com/98660561/205536542-e84fda41-372d-4679-9b52-797fe791e309.png)


