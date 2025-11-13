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
ID | Requirement with acceptance criteria | Task | Status | Responsible Individuals |
|---|---|---|---|---|
B1 | Add Table label to Order | R20: WHEN the Administrator is creating an order and selects a specific table, THEN the system SHALL link the new order exclusively to that selected table... | DONE | Mariamny-Ramirez
B2 | Reports Management | R12: WHEN the Administrator requests a sales report for the day, THEN the system SHALL generate a report detailing all sales... | DONE | Athina7-7
B3 | Adjust black tables (color issue) | R20: WHEN the Administrator is creating an order and selects a specific table... THEN the system SHALL link the new order exclusively to that selected table... (Visual indicator for blocking). | DONE | Mariamny-Ramirez
B4 | Eliminate some notices | R8: WHEN the Administrator logs into the system, THEN the system SHALL display a Main Menu... (UX improvement/interface cleanup). | DONE | Mariamny-Ramirez
B5 | Create Payment filtering | R11: WHEN the Administrator accesses the sales type visualization area, THEN the system SHALL display a comprehensive list of all registered sales types. (Extension of visualization/filtering). | DONE | Mariamny-Ramirez
B6 | Prevent Table deletion if it has an order | R14: WHEN the Administrator selects an existing table and confirms the action to delete it, THEN the system SHALL remove the table record from the system. (Safety condition for deletion). | DONE | Mariamny-Ramirez
B7 | High-Level Design Modification | R18: WHEN any operation occurs in the system, THEN the system SHALL store the information... in a Database... (Application structure to support the requirement). | DONE | Athina7-7
B8 | Design and base structure - Menu | R8: WHEN the Administrator logs into the system, THEN the system SHALL display a Main Menu... | DONE | Athina7-7
B9 | Data and Persistence Management | R18: WHEN any operation occurs in the system, THEN the system SHALL store the information... in a Database... | DONE | Athina7-7
B10 | Connection of order management interface with database | R18: WHEN any operation occurs in the system... THEN the system SHALL store the information... in a Database... | DONE | Mariamny-Ramirez
B11 | Merge of Registration and Login Branch | R17: WHEN a User attempts to access a system function, THEN the system SHALL check the user's role... (Enables the roles requirement by unifying access code). | DONE | Athina7-7
B12 | Product and Inventory Management | R9: WHEN the Administrator accesses the inventory/product management section, THEN the system SHALL display a list showing all currently registered products. | DONE | Nathalia Cardoza
B13 | Delivery Management | R5: WHEN the system starts up... THEN the system SHALL default the "Delivery" sales type... | DONE | Nathalia Cardoza
B14 | Creation of data model diagram | R18: WHEN any operation occurs in the system... THEN the system SHALL store the information... in a Database... (Documentation task for the requirement). | DONE | Athina7-7
B15 | Connection of login interface with database | R18: WHEN any operation occurs in the system... THEN the system SHALL store the information... in a Database... | DONE | Mariamny-Ramirez
B16 | Connection of registration interface with database | R18: WHEN any operation occurs in the system... THEN the system SHALL store the information... in a Database... | DONE | Nathalia Cardoza
B17 | Creation of components diagram | R8: WHEN the Administrator logs into the system, THEN the system SHALL display a Main Menu... (Documentation task of the system structure). | DONE | Nathalia Cardoza
B18 | Creation of functional requirements diagram | R13: WHEN the Administrator chooses to modify or delete an existing Product, Sales Type, or Order, THEN the system SHALL update or remove the corresponding record... (Documentation task). | DONE | Athina7-7
B19 | Flow and styles design | R7: WHEN the User is creating an order and interacts with the selection fields... THEN the system SHALL display the options to facilitate rapid selection... (UX/UI task). | DONE | Athina7-7
B20 | Connection of Product and Inventory Management interface with database | R18: WHEN any operation occurs in the system... THEN the system SHALL store the information... in a Database... | DONE | Nathalia Cardoza
B21 | Creation of deployment diagram | R18: WHEN any operation occurs in the system... THEN the system SHALL store the information... in a Database... (Infrastructure documentation task). | DONE | Mariamny-Ramirez
B22 | Connection of table management interface with database | R18: WHEN any operation occurs in the system... THEN the system SHALL store the information... in a Database... | DONE | Mariamny-Ramirez
B23 | Creation of Registration | R17: WHEN a User attempts to access a system function, THEN the system SHALL check the user's role... (Implements the basis for role verification). | DONE | Nathalia Cardoza
B24 | Creation of Login | R17: WHEN a User attempts to access a system function, THEN the system SHALL check the user's role... (Implements the basis for role verification). | DONE | Mariamny-Ramirez
B25 | Define logo and brand identity | R8: WHEN the Administrator logs into the system, THEN the system SHALL display a Main Menu... (Design and branding task). | DONE | Full Team
B26 | Table Management | R1: WHEN the Administrator selects the option to create a new table and provides the necessary details, THEN the system SHALL register the new table... | DONE | Mariamny-Ramirez
B27 | Add interactivity logic in the .js file | R7: WHEN the User is creating an order and interacts with the selection fields... THEN the system SHALL display the options to facilitate rapid selection... (Frontend logic for interaction). | DONE | Mariamny-Ramirez
B28 | Adjust order numbering | R21: WHEN the Administrator creates an order, THEN the system SHALL provide selection fields... to optimize the speed and efficiency of the process. (Efficiency improvement in order management). | DONE | Mariamny-Ramirez
B29 | Make the Order No. visible in the front but not saved in the db | R21: WHEN the Administrator creates an order... THEN the system SHALL provide selection fields... to optimize the speed and efficiency of the process. (Efficiency improvement/data design). | DONE | Mariamny-Ramirez
B30 | Add pending or paid label to each order | R21: WHEN the Administrator creates an order... THEN the system SHALL provide selection fields... to optimize the speed and efficiency of the process. (Improvement of visual order information). | DONE | Mariamny-Ramirez
B31 | Implement day counter reset | R12: WHEN the Administrator requests a sales report for the day... THEN the system SHALL generate a report... (Necessary for the daily report). | DONE | Mariamny-Ramirez
B32 | Implement creation of Delivery Orders | R19: WHEN the Administrator initiates a new order, THEN the system SHALL present all available sales types for selection... (Implements creation under that type). | DONE | Mariamny-Ramirez
B33 | Orders Management | R13: WHEN the Administrator chooses to modify or delete an existing Product, Sales Type, or Order, THEN the system SHALL update or remove the corresponding record... | DONE | Mariamny-Ramirez
B34 | Adjust search bar: Table No. | R20: WHEN the Administrator is creating an order and selects a specific table... THEN the system SHALL link the new order exclusively to that selected table... (Improvement of table order management). | DONE | Mariamny-Ramirez
B35 | With tables - Orders | R20: WHEN the Administrator is creating an order and selects a specific table, THEN the system SHALL link the new order exclusively to that selected table... | DONE | Mariamny-Ramirez
B36 | Payment Method | R12: WHEN the Administrator requests a sales report for the day... THEN the system SHALL generate a report detailing all sales... (Necessary for the sales report). | DONE | Mariamny-Ramirez
B37 | Tables and Delivery Filter | R19: WHEN the Administrator initiates a new order, THEN the system SHALL present all available sales types for selection... (Improvement of sales type management). | DONE | Mariamny-Ramirez



## 6.2. Weekly meetings

**22/10/2025:**
Last week, the team was organizing the missing functionalities for the project. The option to create an order for a table was already done, but we still needed the function to create a delivery order. Additionally, the templates were improved to match the mockups.

This week, work will focus on making delivery orders possible, as this is currently the most urgent functionality.

No difficulties have been encountered so far.

**29/10/2025:**
Last week, we worked on and organized the Delivery orders. Other things still need to be implemented for the 'Home' screen to be fully functional, but for now, it is functional in its most basic form.

This week we will be working on sort of a counter, as the idea is that when it reaches 12:00 a.m. the orders should hide and the orders 'Home' screen should be empty. This is to ensure that new orders can be filled the next day and not get mixed with the previous ones.

Regarding difficulties, no major changes were made last week, so there were no major challenges.

**5/11/2025:**
Last week, we found it difficult to implement the order counter because this task is quite large. Progress was made, but it still needs refinement. We also worked on creating the delivery zones, but without the CSS in the editing section.

This week, we will continue with that functionality; however, considering the time remaining until the deadline, we will have to modify it slightly. We agreed to implement an "Hide Orders" button so that the user can hide the day's orders whenever they wish and create new ones for a new day. Also, if they need the previous orders again, there will be a button to bring back all the hidden orders. We understand this may not be the most optimal and efficient solution, but for practicality and time constraints, we decided to implement it this way.

We had few difficulties this week; we only had to fix the counter issue and some details related to table blocking as it wasn't working correctly (the idea is that when an order is assigned to a table, it turns black to indicate it's blocked, but it wasn't turning black).

**12/11/2025:**
Last week, we modified the delivery zones, making the search feature functional and adding CSS to the edit button. We were also fixing the button to hide orders (which now works fine), and we worked on the problem we had with table blocking. The way it works is that when an order is first assigned to a table, it turns black, and clicking on that black table again shows the order summary. However, upon refreshing the page, the black color is lost, and it reverts to a burgundy color, and we still don't know why.

This week, work focused on creating the Sales template, which is now completely functional. We also fixed the order editing feature, as this functionality was slightly broken, but it was resolved. Furthermore, we also took the opportunity to create order filtering buttons for Tables and Delivery (when the Tables button is pressed, only Table orders appear, and when Delivery is pressed, only Delivery orders appear). We also configured the search feature to look up the order number, table number, and customer name, making it easier for the user when searching for specific orders during a workday.

As for difficulties, not many arose, only the fact that the tables did not remain black, but we left it as is due to time constraints and focused on what was truly important for the application.

## 6.3. Retrospective

**What should we continue to do?**<br>
We believe that to maintain the workflow we have had throughout the project, we must continue to be consistent with weekly group meetings, keep providing weekly updates and reporting emerging errors through our communication channel to stay on track with the project, and also continue working on separate branches and maintaining an equitable distribution of work.

**What should we start doing?**
At the moment, there is a clear idea of ​​how to continue the work. The essential thing would be to continue developing it as much as possible, to make it as complete as possible.

**What should we stop doing?**
So far, no negative actions or habits have been noticed that have affected the project's progress. It is considered that the work has been very well done, and the tasks have been completed and the objectives set have been met.

# 7. Sprint Review
The professor said that our project was very complete in the context that we gave, now the next step he says is to make different functionalities for another type of users (e.g. waiters); he also gave us some feedback about the Home template, he says that we should move the order filtering buttons below the search bar but no more besides that