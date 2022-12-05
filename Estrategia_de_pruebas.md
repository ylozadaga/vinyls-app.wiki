# 1. Aplicación Bajo Pruebas

## 1.1 Nombre: Vinyls App

## 1.2 Version: 3.0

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

* Se tienen un total de 23 pruebas que comprenden las HU correspondientes a los 3 sprints, se tiene fallo en 3:

![image](https://user-images.githubusercontent.com/98660561/205559805-9c7f1d0a-6e03-414c-a628-a048b785e670.png)

Se encuentra que el fallo no está asociado a un mal funcionamiento de la aplicación, sino a la mala escritura de la prueba pues se esperaba que el texto se presentara sin tildes y se presentó con tildes:

![image](https://user-images.githubusercontent.com/98660561/205560161-86d0f442-4f30-4e2f-a9cd-de418abc1b54.png)

![image](https://user-images.githubusercontent.com/98660561/205560345-734e3ddc-a197-41ed-935a-dd07155e4e3d.png)

![image](https://user-images.githubusercontent.com/98660561/205560486-49228d9b-0084-4a1a-8c60-4ffe35ced87a.png)

## 3.2 Pruebas E2E manuales
### 3.2.1 Prueba de detalle de albumes como Coleccionista
1. Iniciar la app.

![image](https://user-images.githubusercontent.com/98660561/205562238-30e02b8e-eea1-4795-90b6-ba4035b5fdb9.png)

2. Se debe visualizar el titulo VinilosApp y los botones correspondientes al ingreso. Clic en Coleccionista:

![image](https://user-images.githubusercontent.com/98660561/205562383-f93b8a3b-dbb9-48d5-b80a-224d17ee5fba.png)

3. Se tiene el menú de coleccionista con la palabra "Coleccionista" en la parte superior y dos botones para navegar a las correspondientes listas. Clic en "ÁLBUMES".

![image](https://user-images.githubusercontent.com/98660561/205562465-41bdfc1c-6c66-4817-8c2d-4edeb96c75a7.png)

4. Se cargan los álbumes disponibles a través de un RecyclerView. Clic en el primero que aparece en la lista.

![image](https://user-images.githubusercontent.com/98660561/205562539-e42ae9e6-899d-47e3-a63b-a148c5be8088.png)

5. Se carga una pantalla donde se muestra el detalle del álbum seleccionado.

![image](https://user-images.githubusercontent.com/98660561/205562589-45c00a26-3eaa-45de-bf4a-d70245ae4744.png)

### 3.2.2 Prueba de detalle de artistas como Visitante
1. Iniciar la app.

![image](https://user-images.githubusercontent.com/98660561/205562268-448400bf-b833-459f-9fb9-87cecf88263d.png)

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

![image](https://user-images.githubusercontent.com/98660561/205562290-ed094aa0-7f5b-4c13-bedd-1c3cc893ca64.png)

2. Se debe visualizar el titulo VinilosApp y los botones correspondientes al ingreso. Clic en Visitante:

![image](https://user-images.githubusercontent.com/98660561/202960547-10007b3a-e3bd-4ef4-ac75-8e0c08fa67ee.png)

3. Se tiene el menú de visitante con la palabra "Visitante" en la parte superior y tres botones para navegar a las correspondientes listas. Clic en "COLECCIONISTAS".

![image](https://user-images.githubusercontent.com/98660561/202960976-534a7b8c-4bca-4d09-b0e1-cfc9d4b32cc3.png)

4. Se cargan los coleccionistas disponibles a través de un RecyclerView.

![image](https://user-images.githubusercontent.com/98660561/202961058-a0c29e4a-a167-4ffc-ac0f-cd11799799ee.png)
