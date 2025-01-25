## Historia de usuario detallada

| Identificador | HU007 |  
|---|---|  
| Nombre | Compra de productos |  
| Descripción | Como administrador del área de compras quiero registrar la adquisición de productos a los fabricantes para mantener el inventario actualizado y garantizar la disponibilidad de productos para los clientes. |  
| Criterios de aceptación |  
| | El sistema debe permitir registrar una nueva compra con los siguientes campos obligatorios: |  
| | - **Fabricante**: Selector para elegir el fabricante. |  
| | - **Bodega de destino**: Selector para elegir la bodega donde se almacenarán los productos comprados. |  
| | - **Productos a comprar**: Lista editable que incluya: |  
| |   - **Nombre del producto** (selector). |  
| |   - **Cantidad** (entero positivo mayor a 0). |  
| | Al completar el registro, el sistema debe calcular automáticamente la cantidad total de productos en la compra. |  
| | El sistema debe confirmar con un mensaje que la compra fue registrada exitosamente. |  
| | El registro debe actualizar el inventario automáticamente en la bodega seleccionada para cada producto incluido en la compra. |  
| Mockups | *(Pendiente de diseño)* |  

---

### Evaluación de criterios de buena historia de usuario

| Criterio | Cumple (Sí/No) | Comentarios | Realizado por |  
|---|---|---|---|  
| Independiente | Sí | La funcionalidad es específica y no depende de otras historias. |   |  
| Negociable | Sí | Permite ajustes en los campos requeridos y flujos del registro. |   |  
| Valiosa | Sí | Asegura que el inventario esté actualizado y evita desabastecimientos. |   |  
| Estimable | Sí | Los detalles permiten una estimación razonable del esfuerzo necesario. |   |  
| Pequeña | Sí | La tarea está claramente definida y es alcanzable en un ciclo de desarrollo. |   |  
| Verificable | Sí | Los criterios de aceptación son claros y pueden validarse fácilmente. |   |  
