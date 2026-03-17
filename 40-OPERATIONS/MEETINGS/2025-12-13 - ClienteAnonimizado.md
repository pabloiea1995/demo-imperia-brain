---
doc-type: meeting
visibility: "#internal"
customer: "[[Customer - ClienteAnonimizado]]"
meeting-date: 2025-12-13
meeting-purpose:
  - "[[Follow-up]]"
participants:
  - "[[EmpleadoAnonimizado1]]"
  - "[[ClienteAnonimizado - PersonaAnonimizada1]]"
  - "[[ClienteAnonimizado - PersonaAnonimizada2]]"
core-capabilities:
  - "[[Data Integration]]"
  - "[[Demand Forecast Calculation]]"
modules:
  - "[[Inventory Management]]"
pain-points:
  - "[[Pain - Cost price misalignment between ERP and planning tool]]"
  - "[[Pain - Product R warehouse and demand configuration complexity]]"
  - "[[Pain - Manual data reconciliation between systems]]"
related-concepts:
  - "[[Concept - Backorders]]"
  - "[[Concept - Demand Forecasting]]"
  - "[[Concept - MRP]]"
related-faqs:
  - "[[FAQ - Absorption of confirmed orders and forecast]]"
data-sources:
  - "[[Dynamics NAV (Navision)]]"
tasks:
  - "[[Task - Configure Parameters]]"
  - "[[Task - Integration Setup]]"
  - "[[Task - Troubleshoot Issues]]"
  - "[[Task - Define Planning Policies]]"
---

Meeting notes:

- **Gestión de Pedidos y Aprovisionamiento en SCP:** EmpleadoAnonimizado1 explicó a PersonaAnonimizada2 y PersonaAnonimizada1 cómo SCP gestiona los pedidos, asegurando que solo se realicen compras contra pedidos confirmados y revisando la integración con el plan de aprovisionamiento, incluyendo la parametrización de periodos de compra y la diferenciación entre productos bajo pedido y productos de stock.
    - **Pedidos Confirmados y Propuestas de Compra:** EmpleadoAnonimizado1 detalló que SCP solo propone órdenes de compra cuando existe un pedido confirmado, mostrando un hipervínculo que permite revisar el pedido relacionado y asegurando trazabilidad en el proceso de compra.
    - **Parametrización de Periodos de Compra:** Se discutió la posibilidad de ajustar el periodo de compra según el tipo de producto, permitiendo pedidos diarios o semanales, y cómo esto afecta la agrupación de demandas y la generación de propuestas de compra en SCP.
    - **Diferenciación de Productos Bajo Pedido y de Stock:** El equipo revisó la distinción entre productos que deben gestionarse bajo pedido y aquellos que deben mantenerse en stock, acordando que algunos productos R deben estar en stock y otros solo bajo pedido, y que esta información se actualizará desde la pestaña de clasificación de productos.
    - **Gestión de Inventarios por Almacén:** Se acordó que solo debe tenerse en cuenta el inventario de los almacenes de delegación (ClienteAnonimizado, OtroAnonimizado1, OtroAnonimizado2) y no el de máquinas, y EmpleadoAnonimizado1 se comprometió a revisar y ajustar la lógica de SCP para reflejar correctamente esta distinción.
- **Validación y Ajuste de Precios de Coste:** PersonaAnonimizada2 trasladó a EmpleadoAnonimizado1 la necesidad, mencionada por PersonaAnonimizada3, de que los precios de coste sean exactos y provengan de la tabla 7012, lo que llevó a una revisión conjunta de los precios en SCP y Navision, identificando discrepancias y acordando realizar pruebas directas con PersonaAnonimizada3 para resolverlas.
    - **Comparación de Precios entre SCP y Navision:** EmpleadoAnonimizado1, PersonaAnonimizada2 y PersonaAnonimizada1 compararon los precios unitarios de varios productos entre SCP y Navision, detectando diferencias en los valores activos y los históricos, y confirmando que el precio vigente debe ser el que aparece en los pedidos de compra.
    - **Origen y Actualización de Precios:** EmpleadoAnonimizado1 explicó que el precio de coste se toma del Direct Unit Cost vigente en la tabla 7001, y que si no hay movimiento, el precio no se actualiza, lo que fue confirmado por PersonaAnonimizada3 vía correo.
    - **Resolución de Discrepancias:** Ante las diferencias encontradas, PersonaAnonimizada2 y PersonaAnonimizada1 recomendaron a EmpleadoAnonimizado1 realizar una reunión directa con PersonaAnonimizada3 para hacer pruebas en tiempo real y ajustar el mapeo de columnas en SCP, evitando la comunicación por correo para agilizar la resolución.
- **Migración y Pruebas con Nuevo Navision:** EmpleadoAnonimizado1 consultó a PersonaAnonimizada2 y PersonaAnonimizada1 sobre el estado de la migración al nuevo Navision y la integración con SCP, confirmando que aún no hay fecha definida y que las pruebas de integración se están realizando por almacenes, con el objetivo de automatizar el envío de datos.
    - **Estado de la Migración:** PersonaAnonimizada2 confirmó que todavía no están trabajando con el nuevo Navision y que no tienen una fecha definida por parte de PersonaAnonimizada3 para el cambio, aunque se prevé que la transición será conjunta con SCP.
    - **Pruebas de Integración:** EmpleadoAnonimizado1 informó que ya se han realizado pruebas satisfactorias de integración y que están desarrollando la automatización del envío de datos por almacenes, separando la información en cinco plantillas para cada almacén.
- **Ajustes y Parametrización de Productos R:** El equipo revisó en detalle la gestión de los productos R, incluyendo la asignación a clientes y almacenes específicos, la parametrización de pedidos bajo demanda, la consideración de ventas internas y la actualización de la lógica de SCP para reflejar correctamente estos escenarios.
    - **Asignación de Productos R a Delegaciones:** Se aclaró que cada producto R está asignado a una delegación específica y no puede ser solicitado desde todas, lo que implica que la demanda y las propuestas de compra deben estar vinculadas al cliente y almacén correspondiente.
    - **Gestión de Pedidos y Stock de Productos R:** Se revisó que algunos productos R deben mantenerse en stock y otros solo bajo pedido, y que esta información se encuentra en la pestaña de clasificación de productos, la cual será utilizada para actualizar SCP durante la migración.
    - **Consideración de Ventas Internas y Traspasos:** EmpleadoAnonimizado1 y PersonaAnonimizada2 acordaron que, para los productos R, solo deben considerarse las ventas a cliente final en las previsiones, excluyendo los traspasos internos entre almacenes como ventas relevantes.
    - **Ajuste de Propuestas de Compra según Inventario:** Se explicó que SCP solo propondrá compras cuando el inventario en los almacenes de delegación sea insuficiente para cubrir la demanda prevista, y que se filtrarán correctamente los movimientos internos para evitar propuestas innecesarias.
- **Tratamiento de Demandas No Satisfechas:** EmpleadoAnonimizado1 consultó a PersonaAnonimizada2 y PersonaAnonimizada1 sobre cómo gestionar las demandas no satisfechas en SCP, acordando que los pedidos incompletos deben mantenerse pendientes hasta que se pueda servir la totalidad al cliente, y que solo se cierran si el cliente lo solicita expresamente.
    - **Gestión de Pedidos Incompletos:** El equipo acordó que, si un pedido no se puede servir completamente, la parte pendiente debe mantenerse activa y ser servida en cuanto haya stock disponible, salvo que el cliente solicite el cierre del pedido.
    - **Parametrización en SCP:** EmpleadoAnonimizado1 explicó que SCP permite parametrizar por producto si las demandas no satisfechas deben considerarse en futuros pedidos, y que esta configuración se ajustará según las necesidades de cada caso.

Tareas de seguimiento:

- **Revisión de Precios de Coste y Pruebas con PersonaAnonimizada3:** Contacta con PersonaAnonimizada3 para revisar conjuntamente en pantalla el cálculo de precios de coste y realizar pruebas en directo para aclarar discrepancias detectadas. (EmpleadoAnonimizado1)
- **Actualización de Parametrización de Stocks y Almacenes:** Verifica y ajusta la consideración del inventario para que solo se tenga en cuenta el stock de los almacenes de delegación (ClienteAnonimizado, OtroAnonimizado1, OtroAnonimizado2) y se excluya el almacén de máquinas, consultando con PersonaAnonimizada3 si es necesario. (EmpleadoAnonimizado1)
- **Filtrado de Ventas Internas para Cálculo de Previsiones:** Filtra las ventas internas de OtroAnonimizado3 en el cálculo de previsiones para productos R, de modo que solo se consideren ventas a cliente final. (EmpleadoAnonimizado1)
- **Ajuste de Parametrización de Periodo de Compra para Productos R:** Parametriza el periodo de compra de los productos R para que se pueda pedir diariamente si así lo requieren, permitiendo flexibilidad según la necesidad. (EmpleadoAnonimizado1)
- **Eliminación de Propuestas de Compra a OtroAnonimizado3 para Productos R:** Elimina la propuesta de compra a OtroAnonimizado3 para productos R que se producen internamente y no requieren pedido al propio almacén. (EmpleadoAnonimizado1)
- **Revisión de Clasificación de Productos R en Stock o Bajo Pedido:** Utiliza la pestaña de clasificación de productos para distinguir entre productos R que deben mantenerse en stock y los que son bajo pedido, y actualiza la configuración en el sistema al realizar el vuelco de datos. (EmpleadoAnonimizado1)
- **Consideración de Demanda No Satisfacible en Pedidos:** Configura el sistema para que la demanda no satisfecha (unidades no entregadas) se tenga en cuenta en el siguiente pedido, salvo que el pedido sea cerrado por el cliente. (EmpleadoAnonimizado1)
- **Comunicación de Avances y Resumen de Cambios:** Envía un resumen de los avances y cambios realizados tras hablar con PersonaAnonimizada3, incluyendo la fecha estimada y el estado de la parte de productos R. (EmpleadoAnonimizado1)
