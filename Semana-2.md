## Documento del alcance 

[Documento del alcance](https://github.com/users/jhosalarcon/projects/5/views/6)

## Hoja de trabajo con objetivos, restricciones,  requisitos de calidad  e historias de arquitectura en la plataforma escogida (GitHub)

[Hoja de trabajo](https://github.com/users/jhosalarcon/projects/5/views/6)

## Documento de estrategia de pruebas

[Documento de estrategia de pruebas](https://github.com/users/jhosalarcon/projects/5/views/6)

## Visión de arquitectura

[Visión de arquitectura](https://github.com/users/jhosalarcon/projects/5/views/6)

## Modelo de contexto

[Modelo de contexto](https://github.com/jhosalarcon/MISW4501-Grupo4-Proyecto/wiki/Modelo-de-contexto)

## Board del proyecto actualizado

[Board del proyecto actualizado](https://github.com/users/jhosalarcon/projects/5)

## Video de evidencias semana 2

[Video](https://github.com/users/jhosalarcon/projects/5)

## Vision de arquitectura 

### Problema de negocio a resolver  

CCP busca diseñar un nuevo sistema de apoyo para las áreas de compras, ventas y logística. El objetivo principal es ofrecer al área de compras un módulo unificado que permita registrar a los fabricantes a nivel internacional, optimizando la negociación en volumen y la gestión de inventarios el nuevo sistema deberá: 

* Centralizar el registro de fabricantes y productos, permitiendo el registro tanto individual como masivo con todas las características necesarias. 
* Definir y gestionar las condiciones comerciales, legales y tributarias de los productos en cada país. 
* Integrarse con los sistemas de inventarios y ventas para determinar las cantidades óptimas de productos a adquirir. 
* Implementar un algoritmo de optimización de compras que considere inventarios, ventas proyectadas y eventos futuros para calcular la cantidad óptima a comprar

## Objetivos del stakeholders 

### Director de CCP 
| Objetivo | Descripción |
|----------|----------|
| **Crecimiento de mercado**    | Crecer un 3% anual en los próximos 4 año   | 
| **Cobertura geográfica**    | Llegar a las zonas más remotas de cada país donde está presente CCP    | 
| **Reducción de errores de distribución**    | Reducir los costos de inconformidades de clientes en un 10% en los próximos 2 años    |  
| **Reducción de pérdidas por perecederos**    | Reducir las pérdidas por perecederos vencidos en un 60%   | 
| **Optimización del inventario**   | Reducir el exceso de productos no demandados y asegurarse de tener suficiente stock de productos populares  | 

### Director de Compras
| Objetivo | Descripción |
|----------|----------|
| **Optimizar las compras e importaciones** | Evitar la sobrecompra de productos de baja rotación y asegurar que se realicen compras eficientes basadas en la demanda real    | 
| **Mejorar la visibilidad del inventario** | Tener un sistema que permita conocer en tiempo real el estado del inventario    | 
| **Reducir las pérdidas por perecederos**     | Asegurar el respeto de la cadena de frío y el control de fechas de vencimiento para evitar pérdidas innecesarias |  
| **Optimizar las relaciones con proveedores**     | Tener una visibilidad más clara de los productos ofrecidos por los fabricantes   | 

### Director de Ventas CCP 
| Objetivo | Descripción |
|----------|----------|
| **Proveer herramientas eficientes a la fuerza de ventas**     | Implementar sistemas que permitan a la fuerza de ventas tener acceso a información en tiempo real sobre el inventario, la disponibilidad de productos, y las necesidades de los clientes.    | 
| **Optimizar la gestión de inventarios para cumplir con la demanda** | Asegurar que la oferta de productos sea realista y que siempre haya suficientes existencias de productos para cumplir con las demandas de los clientes, reduciendo la venta de productos no disponibles     | 
| **Mejorar la entrega de productos**     | Asegurar que los productos enviados estén en correctas cantidades y en buen estado. |  
| **Prepararse para eventos especiales**     | Crear un sistema que permita prever y gestionar la demanda especial en eventos o situaciones de alta demanda para asegurar que la empresa pueda satisfacer las necesidades de los clientes durante estos picos de consumo   | 

### Director de Logística 
| Objetivo | Descripción |
|----------|----------|
| **Tener un control total sobre los inventarios**    | Obtener información en tiempo real sobre las cantidades, el estado y las fechas de vencimiento de los productos en la bodega para mejorar la gestión del inventario y evitar errores en los envíos    | 
| **Optimizar el proceso de preparación de envío**     | Implementar un sistema que controle de forma precisa el proceso de picking, asegurando que se envíen productos correctos en las cantidades adecuadas     | 
| **Mejorar la planificación de las rutas de entrega**     | Implementar un sistema de planificación de rutas para asegurar que las entregas sean más eficientes, puntuales y rentables|  
| **Garantizar la seguridad de los conductores y el manejo adecuado del dinero**| Desarrollar procedimientos para reducir riesgos de seguridad para los conductores y establecer un control claro sobre el dinero recibido de los clientes  | 


### Restricciones de negocio

| Objetivo | Descripción |
|----------|----------|
| **Descripción de la restricción**| El proyecto tiene un plazo total de 16 semanas dividido en 8 semanas para la arquitectura y 8 semanas para el desarrollo. |
| **Usuario que expresa esta restricción** | Entrevistas con los stakeholders de CCP  |
| **Justificación** | La fecha de entrega del prototipo no es modificable, ya que es clave para obtener inversión  |

| Objetivo | Descripción |
|----------|----------|
| **Descripción de la restricción**| El sistema por desarrollar debe permitir interoperabilidad entre los módulos propuestos (Web y móvil) |
| **Usuario que expresa esta restricción** | Entrevistas con los stakeholders de CCP   |
| **Justificación** | Determinación de aspectos para evitar pérdidas (inventarios, productos, rutas de entrega)   |

### Restricciones de tecnología
| Objetivo | Descripción |
|----------|----------|
| **Descripción de la restricción**| El tamaño del equipo es de 4 arquitectos por 8 semanas y 4 desarrolladores por 8 semanas.  |
| **Usuario que expresa esta restricción** | Entrevistas con los stakeholders de CCP   |
| **Justificación** | Presupuesto ya que, sin un prototipo funcional al final del periodo, no se garantiza la inversión    |

| Objetivo | Descripción |
|----------|----------|
| **Descripción de la restricción**| La versión web deberá estar en Python + flask (backend) y angular (Frontend) versión web  |
| **Usuario que expresa esta restricción** | Decisión del equipo de trabajo    |
| **Justificación** | Es una solicitud de diseño que se toma por facilidad del equipo de trabajo para cumplir con los tiempos establecidos |

| Objetivo | Descripción |
|----------|----------|
| **Descripción de la restricción**| La versión móvil deberá estar en Python + flask (backend) y kotlin (Frontend)  |
| **Usuario que expresa esta restricción** | Decisión del equipo de trabajo    |
| **Justificación** | Es una solicitud de diseño que se toma por facilidad del equipo de trabajo para cumplir con los tiempos establecidos |

### Esfuerzo estimado para construir la aplicación

Se estima que se va a dedicar unas 8 horas diarias y hay un máximo de 4 personas, el total de horas por día es: 


(8 horas / dia x 5 días x 16 semanas) x 4 desarrolladores = 2560 horas / hombre

**Fase 1: Diseño (8 semanas / 1280 horas / hombre)** 

* UI/UX y prototipado (30%) → 384 horas (192h Web, 192h Móvil) 
* Arquitectura y planificación (30%) → 384 horas (192h Web, 192h Móvil) 
* Definición de requisitos y pruebas (40%) → 512 horas (256h Web, 256h Móvil) 

**Fase 2: Desarrollo (8 semanas / 1280 horas / hombre)**

* Frontend Web (25%) → 320 horas 
* Backend (25%) → 320 horas 
* Frontend Móvil (25%) → 320 horas 
* Pruebas, integración y mejoras (25%) → 320 horas


| PERSONA | ROL PRINCIPAL|
|----------|----------|
|Dev 1 | Frontend Web (React, Angular, etc.)|
|Dev 2 | Desarrollador Movil (Flutter, React Native, Kotlin, Swift)|
|Dev 3 | Backend (Flask, Django, Node.js, etc.)|
|Dev 4 | QA + Arquitectura + DevOps|

### Modelo de contexto
### Modelo de dominio
### Modelo de componentes
### Modelo de despliegue


