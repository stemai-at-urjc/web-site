---
author: ["Héctor Rodrigo Iglesias-Goldaracena", "Emanuele Schiavi"]
title: Contribución al Congreso de Innovación Docente CIVINEDU 2026
date: 2026-07-18
# description: Prueba 
ShowBreadCrumbs: false
---

Los recientes eventos hidrológicos extremos en España, tales como las DANA y constantes borrascas en el sureste peninsular, indican la urgencia de entrenar a futuros profesionales en las tareas de interpretación de grandes conjuntos de data medioambientales y de aplicación de herramientas modernas de predicción. 

Recientemente fue publicada en el décimo **Congreso Internacional Virtual en Investigación e Innovación Educativa (CIVINEDU 2026)** una práctica de Innovación Docente ([DOI y texto de la contribución](https://doi.org/10.58909/adc26543777)) desarrollada por dos miembros del grupo de innovación docente STEM-AI, Héctor Rodrigo Iglesias-Goldaracena y Emanuele Schiavi. 

La práctica está dirigida al estudiantado del Grado en Ciencia y Tecnología del Agua y fue sometida a un proceso de revisión por pares a doble ciego. Tuvo como objetivo proveer a los estudiantes de herramientas de **análisis hidrológico guiado por los datos y por la Inteligencia Artificial**. 

En este sentido, la actividad introdujo a los estudiantes a técnicas de Aprendizaje Profundo utilizando datos reales de series temporales hidrológicas obtenidas del Anuario de Aforos y guiándolos por las tareas de preprocesado, modelado e interpretación. 

En primer lugar, los estudiantes comparan los modelos analíticos "tradicionales" de curvas de gasto hidrológicas con alternativas guiadas por los datos, reconociendo las limitaciones de estas primeras dada las condiciones cambiantes del cauce del río. 

{{< figure src="curva_gasto_ajustada_bad.svg" caption="Ajuste por ley de potencias a los datos de caudal y de altura del río Alberche reportados desde 1997. Ley de potencias calculada con la rutina polyfit de MATLAB." >}}

Para superar esta limitación, se implementa una red neuronal Feed-forward que construye una superficie de regresión de los datos fecha-altura-caudal del río. 

{{< figure src="Superficie_generada_por_la_red.svg" caption="Superficie de regresión generada por la red, evaluándola a lo largo de los años y de las alturas del río." >}}

En segundo lugar, la actividad modela dependencias temporales en el río a través de redes Long Short Term Memory, que permite a los estudiantes capturar la dinámica temporal del río y predecir eventos extremos. Se escogió MATLAB como entorno de programación para esta actividad dada su accesibilidad y rápida capacidad de prototipado, lo que permite a aquellos estudiantes con menor destreza de programación el centrarse en el razonamiento hidrológico y la evaluación del modelo.

{{< figure src="prediccion_4_yrs.svg" caption="Predicción de la altura del río Alberche a cuatro años hidrológicos vista (2008-2013) generada en base a la altura observada en los años hidrológicos 2001 a 2008." >}}

La actividad demostró claros beneficios pedagógicos: los estudiantes se sumergieron en la complejidad de los datos presentes en "el mundo real", y conocieron cómo las técnicas actuales de Aprendizaje Profundo permiten apoyar y perfeccionar sus tareas de análisis hidrológico. En un sentido amplio, la iniciativa propuesta ofrece un marco de trabajo transferible a otras disciplinas científicas que trabajen con series temporales.

La contribución fue también defendida asíncronamente en formato vídeo y se puede visualizar [aquí](https://youtu.be/KtDY_CpBl2s). El texto que superó la revisión por pares se puede leer a través de [este enlace](https://burjcdigital.urjc.es/items/f45832ce-471c-4a5f-9c12-831e901e43f2) al repositorio de materiales en abierto de la Universidad (BURJC).