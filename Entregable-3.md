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
balbalabla

## 5.2. Reuniones semanales

balablab

## 5.3. Retrospectiva

balbabla

# 6. Revisión del sprint
Hecha en clase.
