# 1. Arquitectura y datos
## 1.1. Diagrama de implementación
Para el entregable 3, actualizamos un poco el diagrama de despliegue. Se eliminó el "tipoVenta", ya que se va a usar solamente **mesas** y **zonaDomicilio**.
Por otra parte, también se usa un poco de JavaScript, para que la página sea más dinámica e intercativa
![Diagrama de Despliegue - KappesApp - Act](https://github.com/user-attachments/assets/539bc62a-88ab-449d-97b8-1238dc0c074e)

## 1.2. Diagrama de componentes  
blbalb


## 1.3. Modelo de datos 
[Diagrama](https://eafit-my.sharepoint.com/:i:/g/personal/aacappellg_eafit_edu_co/EWF3jcVglHpHg9l66V9nWIEB9GNQRlqm6bSF_p1y34HhBA?e=xnoGdN)

<img width="1760" height="728" alt="Rediseño de BD - Proyecto Integrador 1" src="https://github.com/user-attachments/assets/4916a3d6-192e-4122-821a-d9addb3b8d3d" />


## Cambios realizados<br>
Durante el rediseño del esquema, se realizaron ajustes importantes en torno a la entidad Tipo_Venta. Inicialmente, se contemplaba que el usuario pudiera definir libremente distintos tipos de venta. Sin embargo, se optó por restringir esta opción a dos modalidades predeterminadas: venta en mesa (local) y venta a domicilio. Esta decisión busca simplificar la lógica del sistema y garantizar coherencia en el flujo de datos.

Además, se eliminó la tabla Detalle_Venta, ya que se identificó como redundante y no esencial para la implementación actual. En su lugar, se consolidó la relación entre órdenes y productos mediante una tabla intermedia más directa.

El resultado es un modelo más limpio y funcional, donde Tipo_Venta actúa como puente entre las órdenes y sus contextos (mesa o zona de domicilio), facilitando la trazabilidad y la gestión eficiente de cada transacción.

# 2. Imagen corporativa
<img width="200" height="200" alt="logo_kappesApp_sinfondo" src="https://github.com/user-attachments/assets/04fc09e2-d647-4349-88dc-18a42cf26b39" />

<br>
<img width="350" height="350" alt="paleta de colores" src="https://github.com/user-attachments/assets/01f68fbd-8617-4445-abcb-d385199e14c3" />

**Eslogan**: _Haga que su negocio trabaje con usted, no contra usted._


# 3. Repositorio
[URL repositorio](https://github.com/Athina7-7/Kappes_App.git)


# 4. Vídeo

balbalbal

# 5. Gestión de proyectos
## 5 .1. Atraso
A lo largo del desarrollo del proyecto, el equipo se vio un poco atrasado, ya que fue muy necesario hacer una reestructuración de la lógica y la gestión del proyecto, es decir, se tuvo que añadir nuevos elementos visuales y funcionales, para hacer que Kappes App pueda funcionar de la mejor manera posible. Con base a las nuevas ideas y a la sugerencias del profesor, se puso tener una versión más formal para el trabajo. Ya de ahí, se pudo desarrollar lo que hacía falta.

## 5.2. Reuniones semanales

**17/09/2025:**
En esta reunión, se detalló las funciones que ya se tenían, verificar cuáles estaban bien, y cuáles se les puede mejorar un poco. Concluimos que, por la parte de las mesas, se tenía que modificar. También se estuvieron discutiendo cómo se iba a estructurar el tema de las órdenes, ya que esta parte es muy esencial, entonces era necesario discutirlo bien para saber cómo desarrollarlo y organizarlo.
No se presentaron dificultades, ya que solamente fue definición de lo que se tenía que desarrollar.


**24/09/2025:**
En esta semana, se tuvo un poco más de adelanto, se pudo arreglar algunas cosas que hacían falta por parte de las mesas. No se tuvo mucho por los momentos, solo fue eso. Por parte de las dificultades, no se tuvo ninguna. 
Por otra parte, también se pudo concluir que se va a eliminar el tipoVenta que antes se tenía planeado, ya que la función que ejecutaba no era muy eficiente a la hora de llevarlo a la práctica. En cambio, se consideró que era mejor reemplazar en dos "opciones", el cual serían: Mesas y Domicilio.
Mesa: Para referirse al local
Domicilio: Como su palabra lo indica, es por si el cliente pide un domicilio. Aunque también aplicará por si una persona pide un platillo y lo va a recoger directamente al local para llevárselo o comer ahí mismo


**1/10/2025:**
Por acá la reunión de un poco más exhaustiva, ya que el equipo estuvo acomodando un poco los mockups, el cual se utiliza como referencia a la hora del desarrollo. Se estuvo trabajando más que todo en la parte de las órdenes, ya que todavía quedaban puntos pendientes por resolver. Después de un breve tiempo, se tuvo una idea más clara a desarrollar, y ya de ahí se tenía el punto de partida para empezar con pie derecho lo que hacía falta.
Para ese entonces se concluyó que se iba a empezar a desarrollar la lógica para la sección de los pedidos y también una sección de domicilios. Se tratará de tener estas actualizaciones listas, o al menos en su gran mayoría, para el siguiente sprint.


**15/10/2025:**
Para esta semana, ya se tenía la mayor parte del trabajo acordado previamente, la sección de pedidos contenía las funcionalidades que se habían acordado, de pronto habían algunos puntos a mejorar, pero era más que todo por estilo, para hacerlo más completo, pero de resto, se cumplía bien con los requisitos establecidos. Por parte de Zonas Domicilio, también se tenía un buen adelanto para ello, solo que para este sprint, por cuestiones de tiempo, no se pudo combinar para los pedidos, pero esa será una tarea para la siguiente entrega.



## 5.3. Retrospectiva

**Qué se debe continuar haciendo?**
Se considera que para seguir avanzando bien con el proyecto, se debe continuar con una buena comunicación y organzación, para así llegar a buenos acuerdos acerca de cómo hacer cada parte del trabajo, y repartir bien la carga de tareas a desarrollar para los sprints.


**Qué debemos empezar a hacer?**
Por los momentos se tiene una idea clara de cómo continuar con el trabajo. Lo esencial sería seguir desarrollándolo la más que se pueda, para dejarlo lo más completo posible


**Qué debemos dejar de hacer?**
Por los momentos no se ha notado una acción o hábito negativo que ha perjudicado el avance del proyecto. Se considera que se ha trabajado muy bien, y se ha podido desarrollar las tareas y cumplir con los objetivos planteados.


# 6. Revisión del sprint
Con base a la reunión que se tuvo con el profesor el día **15/10/2025**, se le puso enseñar al docente lo que se llevaba del proyecto y las actualizaciones que se habían realizado. El profe dijo que el trabajo iba por muy buen camino y que se veía bastante bien. 
Y también, con base a su experiencia, pudo hacer varias recomendaciones para el mejoramiento del trabajo, entre los cuales se encuentra el reajuste del conteo de órdenes cada vez que se va creando una nueva y el estado de cada orden, ya sea de domicilio o del local. Esta última parte se refiere a colocar si la orden está pendiente o si ya se pagó.

Estos ajustes se implementarán para la siguiente entrega, y también se le agradece mucho al profesor por hacer esta retroalimentación del proyecto, para así seguir mejorando cada día y poder entrega una solución mucho más efectiva.
