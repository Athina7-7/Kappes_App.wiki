# 1. Architecture and Data
## 1.1. Deployment Diagram
For the Deliverable 3, we slightly updated the deployment diagram. The "SalesType" was removed, as only **tables** and **homezone** will be used.
A bit of JavaScript is also used to make the page more dynamic and interactive.
![Diagrama de Despliegue - KappesApp - Act](https://github.com/user-attachments/assets/539bc62a-88ab-449d-97b8-1238dc0c074e)

## 1.2. Component Diagram
<img width="1468" height="350" alt="Diagramacomponentes2" src="https://github.com/user-attachments/assets/2d258f7d-2a8a-478f-a63e-a009c54ee1c1" />


## 1.3. Data Model
[Diagrama](https://eafit-my.sharepoint.com/:i:/g/personal/aacappellg_eafit_edu_co/EWF3jcVglHpHg9l66V9nWIEB9GNQRlqm6bSF_p1y34HhBA?e=xnoGdN)

<img width="1760" height="728" alt="Rediseño de BD - Proyecto Integrador 1" src="https://github.com/user-attachments/assets/4916a3d6-192e-4122-821a-d9addb3b8d3d" />


## Changes Made<br>
During the schema redesign, important adjustments were made to the SaleType entity. Initially, it was planned that the user could freely define different sale types. However, this option was restricted to two default options: table sales (local) and delivery. This decision aims to simplify the system logic and ensure consistency in the data flow.

Additionally, the Detalle_Venta table was eliminated, as it was identified as redundant and non-essential for the current implementation. Instead, the relationship between orders and products was consolidated through a more direct intermediate table.

The result is a cleaner and more functional model, where Tipo_Venta acts as a bridge between orders and their contexts (table or delivery area), facilitating traceability and efficient management of each transaction.

# 2. Corporate Image
**Slogan**: _Make your business work with you, not against you._

# 3. Repository
[URL repositorio](https://github.com/Athina7-7/Kappes_App.git)


# 4. Video
https://youtu.be/jqzYcWXScCU

# 5. Project Management
## 5.1. Delayed
Throughout the project's development, the team fell behind slightly, as it was necessary to restructure the project's logic and management. This meant adding new visual and functional elements to make the Kappe's App work as smoothly as possible. Based on the new ideas and the professor's suggestions, a more formal version of the project was created. From there, the necessary developments were made.

## 5.2. Weekly meetings

**09/17/2025:**
In this meeting, we detailed the existing functions, checking which ones were working, and which ones could be slightly improved. We concluded that, on the tables side, things needed to be modified. We also discussed how the ordering process would be structured, as this aspect is very essential, so it was necessary to discuss it thoroughly to know how to develop and organize it.
No difficulties arose, as it was only a definition of what needed to be developed.

**24/09/2025:**
This week, we made a little more progress, and we were able to fix some things that were needed on the tables side. We didn't have much at the moment, that was all. As for the difficulties, there were none.
On the other hand, it was also concluded that the previously planned "Sale" type will be eliminated, as the function it performed wasn't very efficient when it came to implementation. Instead, it was considered better to replace it with two "options," which would be: "Tables" and "Delivery."
"Table": To refer to the location.
"Delivery": As the word implies, this is for if the customer requests a delivery. Although it also applies if a person orders a dish and picks it up directly from the location to take away or eat there.

**10/01/2025:**
This meeting was a bit more thorough, as the team was fine-tuning the mockups, which are used as a reference during development. The work was mostly on the orders section, as there were still some outstanding points to resolve. After a short time, a clearer idea for development emerged, and from there, we had a starting point to get started on the right foot with what was needed.
At that point, it was decided to begin developing the logic for the orders section and also a delivery section. The goal will be to have these update lists, or at least the vast majority of them, ready for the next sprint.

**15/10/2025:**
By this week, most of the previously agreed-upon work was completed. The work orders section contained the agreed-upon features. There were some areas that needed improvement, but mostly for style reasons, to make it more complete. Otherwise, the established requirements were met well. The Delivery Zone part was also making good progress on this; however, for this sprint, due to time constraints, it couldn't be combined with the work orders, but that will be a task for the next delivery.

## 5.3. Retrospective

**What should continue to be done?**
It is considered that to continue making good progress with the project, good communication and organization must continue, in order to reach good agreements about how to do each part of the work and to properly distribute the workload for the sprints.

**What should we start doing?**
At the moment, there is a clear idea of ​​how to continue the work. The essential thing would be to continue developing it as much as possible, to make it as complete as possible.

**What should we stop doing?**
So far, no negative actions or habits have been noticed that have affected the project's progress. It is considered that the work has been very well done, and the tasks have been completed and the objectives set have been met.

# 6. Sprint Review
Based on the meeting held with the professor on **10/15/2025**, the professor was asked to show the project progress and any updates that had been made. The professor said the work was on track and looked pretty good.
Also, based on his experience, he was able to make several recommendations for improving the project, including readjusting the order count each time a new one is created and the status of each order, whether for home delivery or local delivery. This last part refers to indicating whether the order is pending or has already been paid.

These adjustments will be implemented for the next delivery. We would also like to thank the professor for providing this feedback on the project, allowing us to continue improving every day and deliver a much more effective solution.
