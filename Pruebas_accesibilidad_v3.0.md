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
1. Crear álbum: se tiene como recomendación aumentar el contraste de colores, pues se tiene uno relativamente bajo.

![image](https://user-images.githubusercontent.com/98660561/205551418-1c412e36-d761-48c9-9332-ffa31ce58335.png)

2. Crear álbum: recomendación sobre componentes de requerido repetidos

![image](https://user-images.githubusercontent.com/98660561/205551614-5052ddbc-543c-454a-91cd-c913da65cf70.png)

3. Botones de toda la aplicación: hay un contraste un poco bajo entre el fondo del botón y el fondo general de la aplicación.

![image](https://user-images.githubusercontent.com/98660561/205525361-6b8cd45e-be70-49c8-b92c-8d691d407b44.png)



