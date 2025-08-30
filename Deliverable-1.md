# 1. Introduction
## 1.1. Product perspective
Our software is a tool for restaurants that need to efficiently manage the dishes sold for dine-in, takeaway, and delivery. 
It allows the user operate using only a mouse, select the type of sale, add products, and view the table status through a visual interface.
It connects to a database to register orders and can adapt to the restaurant’s physical layout.

## 1.2. Product functions
The system will allow registering orders for dine-in, takeaway, and delivery, automatically differentiating the price according to the modality. 
The user will be able to select products using dropdown menus and operate the entire interface using only the mouse. A graphical visualization of the restaurant will also be included, allowing the management of tables through draggable illustrations. Also, multiple products can be added to the same order quickly and sequentially, and daily sales reports will be generated, organized by service type and table.

## 1.3. User characteristics
The product is mainly intended for restaurant staff, such as waiters, cashiers, or managers. Users are expected to have basic computer skills, although no advanced technical knowledge is required, as the interface is designed to be entirely visual and mouse-operated. This facilitates use even for people with little familiarity with digital systems. Additionally, the design aims to be accessible for users who have difficulty typing or prefer fast navigation without a keyboard, improving usability in dynamic work environments with high staff turnover.

## 1.4. Limitations
The system is intended to run on devices with an internet connection and basic peripherals (screen and mouse). It does not require integration with other applications and does not support parallel operation with other systems. It lacks auditing functions or specialized communication protocols. Although it is not a mission-critical application, it must provide stability and basic data protection. It is designed to be easy to use in fast-paced work environments, without requiring advanced technical expertise.

# 2. References
This system is developed without relying on external APIs; therefore, it does not incur additional costs from third-party service consumption. However, if online invoicing or integration with delivery platforms is desired in the future, some extra costs related to third-party services or web hosting might apply. We know many restaurants struggle to register their sales quickly and in an organized way. Our system aims to solve that with a visual, easy-to-use tool that does not require technical knowledge to operate. During development, we will use accessible, popular, and easy-to-integrate technologies to ensure compatibility, fast development, and a good user experience. These include:

HTML5 – for site structure. [HTML5 documentation](https://developer.mozilla.org/es/docs/Web/HTML)

CSS3 – for basic styling. [CSS3 documentation](https://developer.mozilla.org/en-US/docs/Web/CSS)

Bootstrap 5 – to create a modern, responsive, and clean interface easily. [Bootstrap documentation](https://www.w3schools.com/bootstrap5/index.php)

JavaScript –  for dynamic interface interaction. [JavaScript documentation](https://www.w3schools.com/js/default.asp)

jQuery – to simplify DOM manipulation. [jQuery documentation](https://www.w3schools.com/jquery/default.asp)

PHP o Node.js – to handle backend logic. [PHP documentation](https://www.w3schools.com/php/default.asp) o [Documentación Node.js](https://www.w3schools.com/nodejs/default.asp)

MySQL o PostgreSQL – as the database for sales registration. [MySQL documentation](https://www.w3schools.com/mysql/default.asp) o [PostgreSQL documentation](https://www.w3schools.com/postgresql/index.php)

XAMPP o WAMP  – for quick local testing of the system.

# 3. Specific requirements

## 3.1 Functions

1.	Como administrador, quiero crear mesas para poder gestionarlas y visualizarlas en el sistema.

2.	Como administrador, quiero registrar productos/platillos para facilitar la asignación de pedidos.

3.	Como usuario, quiero crear órdenes para una mesa específica con el fin de gestionar correctamente los pedidos.

4.	Como usuario, quiero generar órdenes para cualquier tipo de venta para no limitarme a un solo canal.

5.	Como administrador, quiero que “domicilio” esté configurado como un tipo de venta predeterminado para optimizar el flujo inicial del sistema.

6.	Como administrador, quiero poder crear otros tipos de venta para adaptarme a las necesidades del negocio.

7.	Como usuario, quiero crear órdenes seleccionando tipo de venta, productos/platillos y adicionales mediante desplegables para agilizar el proceso y ahorrar tiempo.

8.	Como administrador, quiero contar con un menú principal que muestre las funciones más importantes para mejorar la gestión de ventas.

9.	Como administrador, quiero tener un espacio para visualizar todos los productos registrados con el fin de llevar un control de inventario.

10.	Como administrador, quiero ver el costo de cada producto dentro del inventario para controlar los márgenes de ganancia.

11.	Como administrador, quiero visualizar todos los tipos de venta registrados para conocer los ingresos generados por cada uno.

12.	Como administrador, quiero ver un reporte de todas las ventas del día, clasificadas por tipo de venta y en general, para conocer las ganancias totales.

13.	Como administrador, quiero modificar y eliminar productos, tipos de ventas y órdenes para mantener la información actualizada.

14.	Como administrador, quiero poder eliminar mesas cuando sea necesario realizar cambios en el negocio.

15.	Como administrador, quiero establecer precios, descripciones y zonas disponibles para el tipo de venta “domicilio” con el fin de organizar mejor la logística.

16.	Como administrador, quiero decidir al crear un tipo de venta si tendrá un incremento sobre el precio total o si será el precio fijo de la compra, para manejar diferentes estrategias de cobro.

17.	Como administrador, quiero gestionar dos tipos de usuario (administrador y común), donde el administrador tenga acceso completo al sistema y el usuario común solo pueda crear órdenes.

18.	 Como administrador, quiero que el sistema maneje una base de datos para almacenar toda la información (mesas, productos, tipos de venta, órdenes y usuarios) con el fin de poder consultarla, modificarla y mantener la información disponible en todo momento.

## 3.2 Usability Requirements
* **Effectiveness:** At least 90% of users must be able to complete an order without errors on their first attempt.  
* **Efficiency:** The average time to place an order must not exceed 60 seconds through the interface. 
* **Satisfaction:** At least 90% of users must rate the user experience with a score of 4 out of 5 stars in a post-use survey.
* **Learnability:** New users must be able to perform basic functions (register an order and consult products) after a 5-minute introduction.  
* **Error Recovery:** The system must allow users to correct any order error in fewer than 5 steps.

## 3.3 Logical database requirements

**1. Dishes:** Store data of dishes (name, pricing by type, category, availability) with high consult frequency and low modification frequency, accessible only to waiters and managers (restaurant owners).

**2. Orders:** Register orders with sale type, total price, date/time, status (paid or not), and relations with dishes and tables; with high creation and read frequency and data integrity constraints.

**3. Tables:** Store tables with name, status, and associated orders, with high update frequency and write access limited to administrators.

**4. Sales:** Generate sales records from completed and paid orders, storing total, sale type, date/time and linked order, with data retention of at least 1 year.

**5. Users:**  Manage users (name, staff roles) with low access frequency, to associate orders with the registering staff. Not intended for customer use.


## 3.4. Constraints
**1. Mouse-driven interface:** Mouse-driven interface: The system must operate exclusively with the mouse, without requiring keyboard input, to ensure speed and simplicity in dynamic restaurant environments.

**2. Internet connection:** The system requires a stable internet connection to function in its web version, as it relies on a server for processing and storing data.

**3. Specific technologies:** The project will be developed using HTML5, CSS3, Bootstrap 5, JavaScript, jQuery, Node.js with Express, MySQL, and XAMPP, limiting the use of other technologies or frameworks.

**4. Limited budget:** As an academic project for a family restaurant, no additional costs from external services (APIs, premium hosting, software licenses) are allowed. Therefore, only free tools will be used.

**5. Basic hardware:** The system must run on computers with minimal specifications (screen, mouse, modern browser), without relying on mobile devices or specialized hardware.

# 4. Video
https://youtu.be/J3LYYEswEEw  

# 5. Project Management

El sistema debe permitir a los usuarios registrar productos.

El sistema debe mostrar una lista de productos disponibles.

El sistema debe mostrar un menú desplegable para la selección de productos y opciones.

El sistema debe mostrar las mesas disponibles en tiempo real para pedidos en tienda.

El sistema debe permitir a los usuarios asignar un costo extra para pedidos de recogida o entrega a domicilio (depende el tipo de venta que cree).

El sistema debe guardar los pedidos automáticamente a medida que se realizan.

El sistema debe permitir filtrar las ventas por tipo de servicio (en el local, recogida, entrega a domicilio (depende el tipo de venta que cree)).

El sistema debe permitir asignar zonas de domicilio para los pedidos a entregar.

El sistema debe permitir relacionar cada zona de domicilio con un tipo de venta, para el cálculo del pedido.

Audios de reuniones previas:  
https://youtu.be/0vQUOFmzLCA