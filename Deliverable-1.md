# 1. Introduction
## 1.1. Product perspective
Nuestro software es una herramienta para restaurantes que necesitan llevar un control eficiente de los platillos vendidos en mesa, para recoger y a domicilio.
Permite al usuario operar solo con el mouse, seleccionar el tipo de venta, agregar productos y visualizar el estado de las mesas mediante una interfaz visual.
Se conecta con una base de datos para registrar pedidos y puede adaptarse a la distribución física del restaurante.

## 1.2. Product functions
El sistema permitirá registrar ventas en mesa, para recoger y a domicilio, diferenciando automáticamente el precio según la modalidad. El usuario podrá seleccionar los productos mediante menús desplegables y operar toda la interfaz utilizando únicamente el mouse. También se incluirá una visualización gráfica del restaurante, donde será posible gestionar las mesas mediante ilustraciones arrastrables. Además, se podrán agregar varios productos a un mismo pedido de manera rápida y secuencial, y se generarán reportes diarios de ventas organizados por tipo de servicio y por mesa.

## 1.3. User characteristics
El producto está dirigido principalmente al personal operativo de restaurantes, como meseros, cajeros o administradores. Se espera que los usuarios tengan conocimientos básicos en el uso de computadores, aunque no se requiere experiencia técnica avanzada, ya que la interfaz está diseñada para ser completamente visual y operada solo con el mouse. Esto facilita su uso incluso para personas con poca familiaridad con sistemas digitales. Además, el diseño busca ser accesible para usuarios con dificultades para escribir o que prefieren una navegación rápida sin teclado, mejorando la usabilidad en entornos de trabajo dinámicos y de alta rotación de personal.

## 1.4. Limitations
El sistema está pensado para funcionar en equipos con conexión a internet y periféricos básicos (pantalla y mouse). No requiere integración con otras aplicaciones, ni soporta operación en paralelo con otros sistemas. No cuenta con funciones de auditoría o protocolos de comunicación especializados.
Aunque no es una aplicación crítica, debe ofrecer estabilidad y protección básica de datos. Está diseñado para ser fácil de usar en entornos de trabajo dinámicos, sin necesidad de experiencia técnica avanzada.

# 2. References
Este sistema se desarrolla sin necesidad de APIs externas, por lo tanto, no se generan costos adicionales por consumo de servicios. Sin embargo, si en un futuro se desea implementar facturación en línea o conexión con plataformas de domicilios, podrían añadirse algunos costos por servicios externos o alojamiento web.
Sabemos que muchos restaurantes enfrentan dificultades al registrar sus ventas de manera rápida y organizada. Nuestro sistema busca solucionar eso con una herramienta visual, fácil de usar y que no requiera conocimientos técnicos para operarla.
Durante el desarrollo, utilizaremos tecnologías accesibles, populares y fáciles de integrar, pensadas para garantizar compatibilidad, rapidez de desarrollo y buena experiencia de usuario. Estas son:

HTML5 – estructura del sitio. [Documentación HTML5](https://developer.mozilla.org/es/docs/Web/HTML)

CSS3 – estilos básicos. [Documentación CSS3](https://developer.mozilla.org/en-US/docs/Web/CSS)

Bootstrap 5 – para crear una interfaz moderna, adaptable y visualmente clara sin mucho esfuerzo. [Documentación Bootstrap](https://www.w3schools.com/bootstrap5/index.php)

JavaScript – para interacción dinámica en la interfaz. [Documentación JavaScript](https://www.w3schools.com/js/default.asp)

jQuery – facilita acciones DOM simples. [Documentación jQuery](https://www.w3schools.com/jquery/default.asp)

PHP o Node.js – para manejar el backend. [Documentación PHP](https://www.w3schools.com/php/default.asp) o [Documentación Node.js](https://www.w3schools.com/nodejs/default.asp)

MySQL o PostgreSQL – como base de datos para registrar ventas. [Documentación MySQL](https://www.w3schools.com/mysql/default.asp) o [Documentación PostgreSQL](https://www.w3schools.com/postgresql/index.php)

XAMPP o WAMP  – para probar el sistema localmente de forma rápida.

# 3. Specific requirements

## 3.1 Functions
1. El usuario debe poder cancelar un pedido.
2. El usuario debe poder guardar los pedidos conforme se vayan realizando.
3. El usuario debe poder registrarse e iniciar sesión
4. El usuario debe poder ver el total de las ventas del momento
5. El usuario debe poder ingresar productos extras cuando el cliente lo pida
6. El usuario debe poder ver el total de platillos vendidos hasta el momento
7. El usuario debe poder ingresar los pedidos con el uso del ratón.
8. El usuario debe poder registrar los productos.
9. El usuario debe poder registrar pedidos realizados en tienda, para recoger o domicilios.
10. El usuario debe poder ver una lista con los productos disponibles.
11. El usuario debe poder ver un menú desplegable.
12. El usuario debe poder ver las mesas que hay disponibles en el local.
13. El usuario debe poder registrar un costo adicional para cuando la orden es para domicilio o recoger en tienda.
14. El usuario debe poder tomar los pedidos sin requerir el uso de teclado.
15. El usuario debe poder ver el conteo de platillos y extras vendidos.
16. El usuario debe poder filtrar las ventas según el sitio de consumo (local, recoger en tienda o domicilios).
17. El usuario debe poder asignar roles administrativos, o de personal, en el registro del usuario
18. El usuario debe poder editar un pedido en curso.
19. El usuario debe poder filtrar los pedidos según su estatus de pago.
20. El usuario debe poder ver 4 diferentes totales de ingreso según el sitio de consumo, un total general (todas las ventas), un total de ventas en el local, un total de ventas en domicilios y un total de ventas de recoger en tienda.

## 3.2 Usability Requirements
* **Effectiveness:** Al menos el 90% de los usuarios debe poder registrar un pedido completo sin cometer errores en su primer intento.  
* **Efficiency:** El tiempo promedio para tomar un pedido no debe exceder los 60 segundos en la interfaz.  
* **Satisfaction:** Al menos el 90% de los usuarios debe calificar la experiencia de uso con una puntuación de 4 sobre 5 en una encuesta posterior a la interacción.  
* **Learnability:** Nuevos usuarios deben ser capaces de utilizar las funciones básicas del sistema (registrar un pedido y consultar productos) con 5 minutos de inducción.  
* **Error Recovery:** El sistema debe permitir a los usuarios corregir cualquier error en un pedido en menos de 5 pasos.  

## 3.3 Logical database requirements

**1. Platillos:** Almacenar datos de Platillos (nombre, precios por modalidad, categoría, disponibilidad) con alta frecuencia de consulta y baja frecuencia de modificación, accesibles únicamente para los meseros y los administradores (dueños del restaurante).

**2. Pedidos:** Registrar Pedidos con tipo de venta, precio total, fecha/hora, estado (si ya fue pagado o no), y relaciones con Platillos y Mesas, con alta frecuencia de creación/consulta y restricciones de integridad.

**3. Mesas:** almacenar Mesas con nombre, estado y pedidos asociados, con alta frecuencia de actualización y acceso restringido para escritura a administradores.

**4. Ventas:** Generar Ventas a partir de pedidos completados y pagados, almacenando total, tipo de venta, fecha/hora y pedido asociado, con retención de al menos 1 año.

**5. Usuarios:** Gestionar Usuarios (nombre, rol del personal) con baja frecuencia de acceso, para asociar pedidos al personal que los registra, sin implicar uso por parte de clientes.


## 3.4. Constraints
**1. Interfaz mouse-driven:** El sistema debe operar exclusivamente con el mouse, sin requerir el uso del teclado, para garantizar rapidez y simplicidad en entornos dinámicos del restaurante.

**2. Conexión a internet:** El sistema requiere una conexión a internet estable para operar en su versión web, ya que depende de un servidor para procesar y almacenar datos.

**3. Tecnologías específicas:** El proyecto de desarrollará utilizando HTML5, CSS3, Bootstrap 5, JavaScript, jQuery, Node.js con Express, MySQL y XAMPP, limitando la elección de otras tecnologías o frameworks.

**4. Presupuesto limitado:** Como proyecto académico para un restaurante familiar, no se pueden incurrir en costos adicionales por servicios externos (APIs, hosting premium, licencias de software). Por lo tanto, se deberá usar herramientas gratuitas para su desarrollo.

**5. Hardware básico:** El sistema debe funcionar en computadoras con especificaciones mínimas (pantalla, mouse, navegador moderno), sin depender de dispositivos móviles o hardware especializado.

# 4. Video

# 5. Project Management

1. El sistema debe permitir a los usuarios hacer registro de los productos.
2. El sistema debe permitir registrar pedidos realizados en tienda, para recoger o domicilios.
3. El sistema debe mostrar una lista de productos disponibles.
4. El sistema debe mostrar un menú desplegable.
5. El sistema debe mostrar las mesas disponibles en el local.
6. El sistema debe permitir a los usuarios asignar un costo adicional para cuando la orden es para domicilio o recoger en tienda.
7. El sistema debe guardar los pedidos conforme se vayan realizando
8. El sistema debe permitir la toma de pedidos sin requerir el uso de teclado.
9. El sistema debe llevar un conteo de platillos y extras vendidos.
10. El sistema debe permitir filtrar las ventas según el sitio de consumo (local, recoger en tienda o domicilios).