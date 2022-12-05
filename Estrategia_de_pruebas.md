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
- Desarrollar un set de pruebas de integración automatizadas utilizando la herramienta _Espresso_.
- Desarrollar pruebas E2E manuales.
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
## 3.1 Pruebas de integración automatizadas
### 3.2 Preparación previa
Para correcta ejecución de las pruebas automatizadas se requiere lo siguiente:
* El emulador o dispositivo físico sobre el cual se realizarán las pruebas debe tener una versión de API mínima de 21 y máxima de de 32 (siendo ésta la objetivo).
* Como se recomienda por la documentación de Android y para evitar fragilidad en las pruebas con Espresso realizar unos ajustes relacionados con la escala de animación en las opciones de desarrollador en el emulador o dispositivo físico a usar tal como se indica en el siguiente [enlace](https://developer.android.com/training/testing/espresso/setup#set-up-environment).
* Estando en la vista Android dirigirse al paquete com.example.vinyls (androidTest)/navigation tal como se muestra a continuación:

![image](https://user-images.githubusercontent.com/98660561/202955567-a0ef165a-b0fe-4af3-9696-32d6b0e5a447.png)
* Sobre el paquete navigation dar clic derecho y seleccionar la opción "Run Tests ...":
![image](https://user-images.githubusercontent.com/98660561/202955831-fcf04744-4fcb-4b33-80c1-6a4e66f0b297.png)

* Se tienen un total de 21 pruebas que comprenden las HU correspondientes a los dos primeros sprints, deben ejecutarse con éxito:

![image](https://user-images.githubusercontent.com/98660561/202956537-eceb480f-13c6-42fc-9f14-a20b1b2714c5.png)


## 3.2 Pruebas E2E manuales
### 3.2.1 Prueba de detalle de albumes como Coleccionista
1. Iniciar la app.

![image](https://user-images.githubusercontent.com/98660561/202960318-fd20fa31-3a5e-45e2-9d48-008f45af0cab.png)

2. Se debe visualizar el titulo VinilosApp y los botones correspondientes al ingreso. Clic en Coleccionista:

![image](https://user-images.githubusercontent.com/98660561/202960031-66701403-c011-49b9-8160-31bd8006b0e9.png)

3. Se tiene el menú de coleccionista con la palabra "Coleccionista" en la parte superior y dos botones para navegar a las correspondientes listas. Clic en "ALBUMES".

![image](https://user-images.githubusercontent.com/98660561/202960083-19d3ad28-15dc-4584-8c90-a6c9e2578fdf.png)

4. Se cargan los álbumes disponibles a través de un RecyclerView. Clic en el primero que aparece en la lista.

![image](https://user-images.githubusercontent.com/98660561/202960182-5e6b3219-31bc-4b6f-9cf8-656fce16d80b.png)

5. Se carga una pantalla donde se muestra el detalle del álbum seleccionado.

![image](https://user-images.githubusercontent.com/98660561/202960401-324b86aa-3cad-4504-9e7f-333d8e434a60.png)

### 3.2.2 Prueba de detalle de artistas como Visitante
1. Iniciar la app.

![image](https://user-images.githubusercontent.com/98660561/202960318-fd20fa31-3a5e-45e2-9d48-008f45af0cab.png)

2. Se debe visualizar el titulo VinilosApp y los botones correspondientes al ingreso. Clic en Visitante:

![image](https://user-images.githubusercontent.com/98660561/202960547-10007b3a-e3bd-4ef4-ac75-8e0c08fa67ee.png)

3. Se tiene el menú de visitante con la palabra "Visitante" en la parte superior y tres botones para navegar a las correspondientes listas. Clic en "ARTISTAS".

![image](https://user-images.githubusercontent.com/98660561/202960622-cec170dd-afee-4ef5-bc68-4ee2ec70c79a.png)

4. Se cargan los artistas disponibles a través de un RecyclerView. Clic en el primero y único que aparece en la lista.

![image](https://user-images.githubusercontent.com/98660561/202960703-4d089f40-6a59-49e5-89b5-1f49aedabdea.png)

5. Se carga una pantalla donde se muestra el detalle del artista seleccionado.

![image](https://user-images.githubusercontent.com/98660561/202960746-dc927395-e141-46bb-9dbe-ac5910121d6d.png)

### 3.2.3 Prueba de lista de coleccionistas como Visitante
1. Iniciar la app.

![image](https://user-images.githubusercontent.com/98660561/202960318-fd20fa31-3a5e-45e2-9d48-008f45af0cab.png)

2. Se debe visualizar el titulo VinilosApp y los botones correspondientes al ingreso. Clic en Visitante:

![image](https://user-images.githubusercontent.com/98660561/202960547-10007b3a-e3bd-4ef4-ac75-8e0c08fa67ee.png)

3. Se tiene el menú de visitante con la palabra "Visitante" en la parte superior y tres botones para navegar a las correspondientes listas. Clic en "COLECCIONISTAS".

![image](https://user-images.githubusercontent.com/98660561/202960976-534a7b8c-4bca-4d09-b0e1-cfc9d4b32cc3.png)

4. Se cargan los coleccionistas disponibles a través de un RecyclerView.

![image](https://user-images.githubusercontent.com/98660561/202961058-a0c29e4a-a167-4ffc-ac0f-cd11799799ee.png)

## 3.3 Pruebas de accesibilidad
###3.3.1 Pruebas con AccesibilityScanner
Se realiza un barrido general por todas las HU implementadas encontrándose los siguientes errores:
1. Menu inicial: se tiene como recomendación aumentar el contraste de colores, pues se tiene uno muy bajo.

![image](https://user-images.githubusercontent.com/98660561/205525134-861e1446-9aed-41b8-be0d-bc8b304de491.png)

2. Menu inicial y todas las demás: se encuentra como sugerencia hacer más grande el botón que realiza el retorno al home.

![image](https://user-images.githubusercontent.com/98660561/205525175-f5d72e47-b7a3-4269-8ae3-a7bba95586a6.png)

3. Botones de toda la aplicación: hay un contraste un poco bajo entre el fondo del botón y el fondo general de la aplicación.

![image](https://user-images.githubusercontent.com/98660561/205525361-6b8cd45e-be70-49c8-b92c-8d691d407b44.png)

4. 

###3.3.2 Solución a los problemas usados:
1. Se utiliza un color amarillo más claro #FFC107 que permite un mayor contraste del label y el fondo de la aplicación.

![image](https://user-images.githubusercontent.com/98660561/205525553-943e5745-80cf-4c54-ae9b-646185ecaad2.png)

2. Se incrementa el tamaño del botón para retornar al home a 48dp x 48 dp.

![image](https://user-images.githubusercontent.com/98660561/205525695-a7686959-a988-4f23-af2c-32d05aa86812.png)

3. Se opta por colocar un color claro para el fondo de los botones #DBDCE0.

![image](https://user-images.githubusercontent.com/98660561/205525786-7fec75d4-bbee-4883-9e34-098dcb65572a.png)





