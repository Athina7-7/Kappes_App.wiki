# 1. Project requirements
| Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|---|---|---|---|
| 1 |WHEN the Administrator selects the option to create a new table and provides the necessary details, THEN the system SHALL register the new table and make it visible for management. | Yes | 2 |
| 2 |WHEN the Administrator selects the option to register a new product/dish and enters its details (name, price, etc.), THEN the system SHALL save the product, making it available for order assignment.| Yes |2
| 3 |WHEN the User selects an available table and initiates a new order, THEN the system SHALL create an order linked to that specific table and transition it to an In Progress state.| **No** | - |
| 4 |WHEN the User initiates a new order and selects any available sales channel, THEN the system SHALL proceed to create the order under the selected channel. | **No** | - |
| 5 |WHEN the system starts up or loads the sales channel options, THEN the system SHALL default the "Delivery" sales type as an initial available option. |Yes|3|
| 6 |WHEN the Administrator accesses the sales type management section and creates a new sales type, THEN the system SHALL register and activate the new type for use in order creation. |Yes|4|
| 7 | WHEN the User is creating an order and interacts with the selection fields (sales type, products/dishes, and additions), THEN the system SHALL display the options to facilitate rapid selection and creation. |**No**|-|
| 8 | WHEN the Administrator logs into the system, THEN the system SHALL display a Main Menu highlighting the core sales management functionalities. |Yes|2|
| 9 | WHEN the Administrator accesses the inventory/product management section, THEN the system SHALL display a list showing all currently registered products. |Yes|2|
| 10 | WHEN the Administrator views the product list in the inventory section, THEN the system SHALL display the cost price for each product alongside other inventory details. |Yes|2|
| 11 | WHEN the Administrator accesses the sales type visualization area, THEN the system SHALL display a comprehensive list of all registered sales types. |Yes|4|
| 12 | WHEN the Administrator requests a sales report for the day, THEN the system SHALL generate a report detailing all sales, categorized by sales type and showing the overall total profit. |**No**|-|
| 13 | WHEN the Administrator chooses to modify or delete an existing Product, Sales Type, or Order, THEN the system SHALL update or remove the corresponding record and ensure data consistency. |Yes|2|
| 14 | WHEN the Administrator selects an existing table and confirms the action to delete it, THEN the system SHALL remove the table record from the system. |Yes|3|
| 15 | WHEN the Administrator is managing the "Delivery" sales type, THEN the system SHALL allow configuration of associated parameters, including prices, descriptions, and available delivery zones. |Yes|4|
| 16 | WHEN the Administrator creates a new sales type, THEN the system SHALL provide an option to define which will be the associated charge |Yes|4|
| 17 | WHEN a User attempts to access a system function, THEN the system SHALL check the user's role: an Administrator will have full access, and a Common User will only be authorized to create orders. |**No**|-|
| 18 | WHEN any operation (creation, modification, deletion) occurs in the system, THEN the system SHALL store the information (tables, products, sales types, orders, and users) in a Database to ensure persistence and constant availability for consultation. |Yes|2|
| 19 |WHEN the Administrator initiates a new order, THEN the system SHALL present all available sales types for selection before proceeding with the order details.|Yes|3|
| 20 |WHEN the Administrator is creating an order and selects a specific table, THEN the system SHALL link the new order exclusively to that selected table, ensuring accurate order management.|Yes|3|
| 21 |WHEN the Administrator creates an order, THEN the system SHALL provide selection fields for the sales type, products/dishes, and additions to optimize the speed and efficiency of the process.| Yes |4|

# 2. System design

## 2.1. Deployment View
![Diagrama de Despliegue - KappesApp - Act](https://github.com/user-attachments/assets/539bc62a-88ab-449d-97b8-1238dc0c074e)

## 2.2. Implementation View
<img width="1267" height="340" alt="Screenshot 2025-11-11 at 2 23 06 AM" src="https://github.com/user-attachments/assets/8e5a78e2-3b22-4372-b9c2-1cde6a67186a" />


## 2.3. Data Model
<img width="667" height="244" alt="Screenshot 2025-11-12 at 4 03 16 AM" src="https://github.com/user-attachments/assets/58ed10cf-b2f7-4ff0-aa13-1fab06b827ef" />


# 3. Usability analysis

**Benedecto Cappelletti**
|Comment/Observation|Possible improvement action|Improvement implementation (Yes / No)|
|---|---|---|
|Was it easy to understand how the program works from the beginning?|| Yes
|Did you have to seek external help to use it correctly?|| Yes
|Are the icons, buttons, and menus intuitive?|More or less, because the creation of delivery orders and the button to hide orders was confusing.|Yes
|Is the language used in the interface clear and understandable?|| Yes
|Were you able to quickly find what you were looking for?|| Yes
|Is the navigation between sections fluid and logical?|| Yes
|Does the program respond quickly to your actions?|| Yes
|Were there moments when you felt lost or confused?|He didn't know how to return to the main page, as common icons like a house weren't used. Confusion was also related to the button to hide orders and return orders.| Yes

**Suggestions:** The delivery interface is confusing; it's unclear how to create orders and how to search for the delivery zone using the user's name, given that one zone can have multiple clients, so it's easier to search by the client's name.

***

**Gianluca Cappelletti**
|Comment/Observation|Possible improvement action|Improvement implementation (Yes / No)|
|---|---|---|
|Was it easy to understand how the program works from the beginning?|He was confused about how to identify the creation of delivery type orders.| Yes
|Did you have to seek external help to use it correctly?|| Yes
|Are the icons, buttons, and menus intuitive?||Yes
|Is the language used in the interface clear and understandable?|| Yes
|Were you able to quickly find what you were looking for?|The creation of delivery orders is confusing.| Yes
|Is the navigation between sections fluid and logical?|| Yes
|Does the program respond quickly to your actions?|| Yes
|Were there moments when you felt lost or confused?|The creation of delivery orders was confusing.| Yes

**Suggestions:** In the total sales section, it would be expected to sum all sales and provide a summary for each day.

# 4. Repository
[URL repositorio](https://github.com/Athina7-7/Kappes_App.git)


# 5. Video
https://youtu.be/n9eSF_eZnTI

# 6. Project Management
## 6.1. Backlog

## 6.2. Weekly meetings

**22/10/2025:**
La semana pasada estuvimos organizando en equipo las funcionalidades que nos hacían falta del proyecto; ya estaba la opción de hacer una orden para una mesa, ahora faltaba que se pudiese hacer una orden de domicilio. 

Esta semana se estará trabajando para que se pueda hacer una orden de domicilio, ya que esa es la funcionalidad más urgente que se necesita por ahora. 

Por el momento no se han presentado dificultades.

**29/10/2025:**
La semana pasada estuvimos trabajando y organizando las ordenes de Domicilio, para que el 'Home' sea completamente funcional hacen faltan otras cosas por implementar, pero por los momentos, ya es funcional en su forma más básica. 

Esta semana estaremos trabajando en un contador, ya que la idea es que cuando sean las 12:00 a.m las órdenes se oculten y el 'Home' de pedidos quede vacío, esto para que al día siguiente se pueda llenar nuevas órdenes y no se mezclen con las anteriores. 

Ahora, con respecto a las dificultades, se me hizo un poco difícil implementar este contador, ya que es una tarea un poco compleja, ahí la llevo avanzada pero aún le falta por perfeccionar.


**5/11/2025:**
La semana pasada estuvimos trabajando en el contador para los pedidos, en la cual, se me estaba dificultando un poco, ya que esta tarea es un poco grande. 

Esta semana, voy a continuar con esa funcionalidad, sin embargo, con el tiempo que nos queda, creo que la voy a modificar un poco. Voy a hacer un botón de "Ocultar órdenes" para que, cuando el usuario lo desee, pueda ocultar las órdenes del día y pueda crear otras de un nuevo día, o si necesita nuevamente las órdenes que tenía antes, tendrá un botón en la cual podrá regresar todas las órdenes ocultas. Entendemos que puede que esto no sea lo más óptimo y eficiente, pero por practicidad y tiempo, decidimos implementarlo así. 

Esta semana tuve pocas dificultades, solo tuve que arreglar lo del contador y arreglar un poco el bloqueo de mesas, ya que se había dañado un poco. La idea es que cuando se le asigna una orden a una mesa, esta se pinta de negro, para indicar que esta bloqueada, sin embargo, no se pintaba de negro, y no entendía por qué. Entonces, también estaba trabajando en eso.

**12/11/2025:**
Mariamny Ramírez: La semana pasada estuve acomodando el botón para ocultar las órdenes, el cual ya funciona bien, y también estuve trabajando para el bloqueo de mesas, para que se pusiera de color negro, pero no he podido acomodarlo bien... Lo que hace es que, cuando se le asigna una orden a una mesa, al inicio se pinta de negro, si se le da clic nuevamente a esa mesa negra, se puede ver el resumen de la orden que se tomó, y también está la opción de editar, para mayor facilidad del usuario; pero al refrescar la página, se pierde el color negro y vuelve a ser vinotinto, no se por qué...

Esta semana estuve trabajando en la edición de las órdenes, ya que esta funcionalidad se dañó un poco, por los momentos no sé muy bien por qué, sin embargo, lo pude resolver. Por otra parte, también aproveché de hacer el filtrado de órdenes que se hicieron para Mesas y Domicilio, cuando se le da al botón de Mesas, aparecen las órdenes de Mesas, y cuando se le da a Domicilio, aparece las órdenes de Domicilio. También, en el buscador, lo configuré para que buscara el número de orden, el número de mesa y el nombre del cliente, para facilidad del usuario en el momento de estar haciendo las órdenes en un día de trabajo.

En cuanto a dificultades, no tuve muchas, solo el hecho de que las mesas negras no permanecían de este color, pero ya lo tuvimos que dejar así, no teníamos tiempo de arreglar este detalle, y solo nos concentramos en lo que realmente era importante para el aplicativo.


## 6.3. Retrospective

**What should we continue to do?**

**What should we start doing?**

**What should we stop doing?**


# 7. Sprint Review
✅ It's made in class