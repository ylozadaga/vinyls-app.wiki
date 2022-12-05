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

![image](https://user-images.githubusercontent.com/98660561/205563096-b77eefcf-e3a6-47ac-b6c8-0394178d1ea3.png)

3. Se tiene el menú de visitante con la palabra "Visitante" en la parte superior y tres botones para navegar a las correspondientes listas. Clic en "ARTISTAS".

![image](https://user-images.githubusercontent.com/98660561/205563152-883bd3f1-e2db-4994-b3f3-05e72b0e359b.png)

4. Se cargan los artistas disponibles a través de un RecyclerView. Clic en el primero y único que aparece en la lista.

![image](https://user-images.githubusercontent.com/98660561/205563229-357b0ed3-31f7-4b89-91e9-b461c002a49d.png)

5. Se carga una pantalla donde se muestra el detalle del artista seleccionado.

![image](https://user-images.githubusercontent.com/98660561/202960746-dc927395-e141-46bb-9dbe-ac5910121d6d.png)

### 3.2.3 Prueba de detalle coleccionista como Visitante
1. Iniciar la app.

![image](https://user-images.githubusercontent.com/98660561/205562290-ed094aa0-7f5b-4c13-bedd-1c3cc893ca64.png)

2. Se debe visualizar el titulo VinilosApp y los botones correspondientes al ingreso. Clic en Visitante:

![image](https://user-images.githubusercontent.com/98660561/205563646-158bec67-6f84-4d3e-83aa-cdd006d982bb.png)

3. Se tiene el menú de visitante con la palabra "Visitante" en la parte superior y tres botones para navegar a las correspondientes listas. Clic en "COLECCIONISTAS".

![image](https://user-images.githubusercontent.com/98660561/205563713-2405f934-5690-4dcf-b13f-87794d337777.png)

4. Se cargan los coleccionistas disponibles a través de un RecyclerView. Se selecciona el segundo en la lista:

![image](https://user-images.githubusercontent.com/98660561/205563780-fcb6dcd8-9f79-44ff-abb7-7f9bb2006d6c.png)

5. Se observa el detalle del coleccionista seleccionado:

![image](https://user-images.githubusercontent.com/98660561/205563901-48d4af27-5e33-4c33-ae0c-6e5171a88d95.png)


### 3.2.4 Prueba de crear álbum como Coleccionista
1. Iniciar la app.

![image](https://user-images.githubusercontent.com/98660561/205562238-30e02b8e-eea1-4795-90b6-ba4035b5fdb9.png)

2. Se debe visualizar el titulo VinilosApp y los botones correspondientes al ingreso. Clic en Coleccionista:

![image](https://user-images.githubusercontent.com/98660561/205562383-f93b8a3b-dbb9-48d5-b80a-224d17ee5fba.png)

3. Se tiene el menú de coleccionista con la palabra "Coleccionista" en la parte superior y dos botones para navegar a las correspondientes listas. Clic en "CREAR ÁLBUM".

![image](https://user-images.githubusercontent.com/98660561/205564564-c43a0329-e44a-440d-80d2-60b27d023aa2.png)

4. Se cargan el formulario para crear álbum. Diligenciar los datos correctamente:


![image](https://user-images.githubusercontent.com/98660561/205564755-28d61de8-85e1-4a37-8641-fd1c753a56b1.png)


![image](https://user-images.githubusercontent.com/98660561/205564822-371d9711-e6cb-4276-98b7-bf4340710e6f.png)


5. Se muestra mensaje de confirmación en la pantalla:


![image](https://user-images.githubusercontent.com/98660561/205564945-221a3caa-d01e-4e22-8670-b78aa78f1fc9.png)


5. Se dirige a la vista anterior, se ingresa en "ÁLBUMES" y se busca el álbum agregado.

![image](https://user-images.githubusercontent.com/98660561/205565103-5542df07-1a16-49d6-b31c-64a27cb559ca.png)

