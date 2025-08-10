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
1. The user must be able to cancel an order.
2. The user must be able to save orders as they are being taken.
3. The user must be able to register and log in.
4. The user must be able to see the current total sales.
5. The user must be able to add extra products upon customer request.
6. The user must be able to view the current number of dishes sold.
7. The user must be able to enter orders using only the mouse.
8. The user must be able to register products.
9. The user must be able to register orders made in-store, for pickup, or for delivery.
10. The user must be able to see a list of available products.
11. The user must be able to view a dropdown menu.
12. The user must be able to see the available tables in the restaurant.
13. The user must be able to register an additional charge for takeaway or delivery orders.
14. The user must be able to take orders without using a keyboard.
15. The user must be able to see the count of dishes and extras sold.
16. The user must be able to filter sales by consumption type (dine-in, pickup, or delivery).
17. The user must be able to assign user roles (admin or staff) during user registration.
18. The user must be able to edit an ongoing order.
19. The user must be able to filter orders by payment status.
20. The user must be able to view four different revenue totals: a general total (all sales), dine-in total, delivery total, and pickup total.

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

1. The system must allow users to register products.
2. The system must allow registering in-store, pickup, or delivery orders.
3. The system must show a list of available products.
4. The system must display a dropdown menu.
5. The system must show available tables.
6. The system must allow users to assign an extra cost for pickup or delivery orders.
7. The system must save orders as they are being placed.
8. The system must allow taking orders without requiring keyboard input.
9. The system must track the number of dishes and extras sold.
10. The system must allow filtering sales by service type (dine-in, pickup, delivery).  

Audios de reuniones previas:  
https://youtu.be/0vQUOFmzLCA