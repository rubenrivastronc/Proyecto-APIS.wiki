# Proyecto de integración de APIS (Sistemas Distribuidos)

## Introducción

![Logo del proyecto](https://www.imageupload.co.uk/images/2015/05/18/google-drive.jpg)

El objetivo de este proyecto es que, mediante la realización de lo que conocemos como una "minería de datos” (Data Mining), conocer las principales tendencias en Twitter y representarlas de forma clara mediante un diagrama de barras.

Este diagrama de barras (Una imagen .png generada por la propia aplicación) será subido a nuestra cuenta de Google Drive utilizando la API de dicha plataforma.

## Módulos necesarios

Como vimos en el primer párrafo, la aplicación se encargar ́a de realizar las siguientes funciones:

* Información acerca de aquellos tweets realizados segun en que idioma. (Siendo éstos Ingles,Japonés,Francés,Ruso y Español)

* Información acerca de aquellos tweets sobre los que se traten temas de algún lenguaje de programación como: Ruby, Javascript y Python.

La utilización es relativamente sencilla. Consistirá en escribir el siguiente comando de seguridad: **python twitter_streaming.py > tweet_data.txt**. Esto generará en el fichero de texto "**tweet_data.txt**" un JSON con la información solicitada.

Esta información será leída posteriormente del fichero de texto mediante otro código en Python del siguiente modo:

**python analyzetweets.py**

Dicho código se encargará de trabajar con el fichero mencionado, y haciendo uso de módulos de Python como pandas y matplot, generará unas gráficas en formato .png sobre la información obtenida.

Finalmente el fichero de código en Python, **drive_uploader.py**, se encargará de hacer la subida de dichas imagenes generadas a Google Drive, haciendo uso de dicha API de Drive, pasando por el tema de la autenticación hasta acabar realizando la subida.


## Demostración de funcionamiento


Una vez ejecutada la aplicación, nos dará como resultado estas dos imágenes:

![Número de tweets / Lenguaje de programación](https://www.imageupload.co.uk/images/2015/05/18/lkokl.png)

![Número de tweets / Idioma](https://www.imageupload.co.uk/images/2015/05/18/3828a0c4-f991-11e4-8f0a-ffd6955e9698.png)


## Enlaces a las imágenes subidas

Los enlaces a las imágenes subidas en nuestra cuenta de Google Drive son las siguientes:

* https://drive.google.com/open?id=0B_WJV0AQDmwlaS1JaEoxYVFoV0E&authuser=0
* https://drive.google.com/open?id=0B_WJV0AQDmwlQ2gyUnQwcEpFd2s&authuser=0

