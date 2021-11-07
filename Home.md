# Web scraping salarios públicos 
Práctica 1 de la asignatura Tipología y ciclo de vida de los datos. El objetivo del caso practico es la utilización de técnicas de web scraping mediante el lenguaje de programación Python para la generación de un dataset de carácter público. El dataset generado se compone de un conjunto de atributos asociados a los diferentes cargos públicos obtenidos del portal de trasparencia de la empresa Newtral (https://transparentia.newtral.es/).

## 1. Contexto. 
En diciembre de 2018 nacía el primer buscador de sueldos públicos de España, Trasparentia creado por la startup Newtral. El buscador se alimenta de fuentes oficiales y se encuentra en constante evolución. El portal ha publicado la información con el objetivo de aportar datos y transparencia a las preguntas que se pueda hacer la ciudadanía sobre los sueldos de diferentes cargos públicos. 
Partiendo de esta base, nuestro trabajo ha consistido en recopilar toda la información posible en un dataset de carácter público para que la comunidad científica pueda realizar una labor de análisis más exhaustiva sobre la gestión del dinero público.

## 2. Título. 
El dataset se ha generado bajo el nombre: SPANISH_POLITICIANS_SALARIES

##3. Información general
Para ejecutar el script es necesario instalar las siguientes bibliotecas:
 pip install selenium
La ejecución del fichero se lleva a cabo mediante el job de python scraper.py sin necesidad de incluir parámetros.
En la carpeta docs/ se puede encontrar el resultado de la extracción en formato csv bajo el nombre "SPANISH_POLITICIANS_SALARIES.csv"

##4. Distribución
 
├── LICENSE
├── Makefile           
├── README.md          
├── data
│   └── SPANISH_POLITICIANS_SALARIES.csv            <- Dataset generado
│
├── docs               <- A default Sphinx project; see sphinx-doc.org for details
│   └── resultado_html <- En esta carpeta puede encontrar la descarga del notebook de jupyter ejecutado de principio a fin
├── notebooks          <- En la carpeta notebooks encontramos un acceso vía notebook al código
│
├── pec1src            <- Código fuente empleado en este proyecto
│   ├── __init__.py    <- Creación del módulo Python
│   │
│   ├── scrapper.py   	<- Módulo principal para ejecutar el proceso de extracción
│   │				   		
│   ├── writer  	<-  Módulo python encargado de generar el fichero de salida a partir de una lista proporcionada por el módulo scrapper.py


## 5. Descripción del dataset. 
El dataset generado recoge un conjunto de atributos asociados a diferentes cargos públicos. Se compone de una clave natural que es el nombre y una clave primaria autogenerada de manera automática en base al orden en el que está incluido en la página.
El dataset se compone de un total de --- registros y --- atributos asociados a cada registro.

## 6. Representación gráfica.



## 7. Contenido.
Los campos que componen el dataset son:
* Id:(Clave primaria) Identificador numérico asociado al orden de aparición en la página
* Name: Nombre y apellidos de cada persona
* Active: Indicador que identifica si el político se encuentra actualmente en activo (fecha 2021/07/11)
* JobTitle: Cargo público ostentado
* Affiliation: Partido o institución a la que pertenece
* Salary: Salario Bruto que recibe
* Date: Fecha de extracción de la información

## 8. Agradecimientos. 
Presentar al propietario del conjunto de datos. Es necesario
incluir citas de análisis anteriores o, en caso de no haberlas, justificar esta
búsqueda con análisis similares. Justificar qué pasos se han seguido para
actuar de acuerdo a los principios éticos y legales en el contexto del proyecto.


## 9. Inspiración.
La generación de este dataset surge bajo la premisa de poder disponer de una herramienta de análisis de la gestión de los fondos públicos.
El portal de Newtral resulta de gran utilidad para realizar búsquedas individuales pero gracias a este dataset se pueden realizar análisis sobre todo el conjunto de datos. La página se encuentra en constante evolución incluyendo nuevos datos, nuevas personas o actualizando los existentes. Debido a esta actualización es necesario disponer de un código capaz de generar el dataset de un modo automático para disponer de la información actualizada en todo momento.

## 10. Licencia. 
● Database released under Open Database License, individual contents under Database Contents License


## 11. Dataset. 
Publicar el dataset obtenido(*) en formato CSV en Zenodo


