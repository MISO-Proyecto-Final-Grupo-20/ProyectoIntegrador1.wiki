## Historia de usuario detallada

| Identificador | HU006 |  
|---|---|  
| Nombre | Creación de productos |  
| Descripción | Como administrador quiero registrar productos en el sistema para mantener actualizado el inventario y su disponibilidad en las bodegas. |  
| Criterios de aceptación |  
| | El formulario de registro debe incluir los siguientes campos obligatorios: |  
| | - **Nombre del producto**: Hasta 150 caracteres. |  
| | - **Código del producto (SKU)**: Identificador único de hasta 50 caracteres alfanuméricos. |  
| | - **Descripción**: Campo de texto hasta 500 caracteres. |  
| | - **Fabricante asociado**: Selector. |  
| | - **Condiciones de almacenamiento**: Campo de texto hasta 200 caracteres. |  
| | - **Valor por unidad**: Número decimal mayor a 0. |  
| | - **Tiempo de entrega**: Número entero en días, mayor a 0. |  
| | - **Fecha de vencimiento** (opcional): Formato de fecha. |  
| | - **Fotografía del producto**: Subida de imagen (formatos admitidos: JPG, PNG). |  
| | Al completar el registro, el sistema debe confirmar con un mensaje que el producto fue registrado exitosamente. |  
| | El sistema debe validar que no exista un producto con el mismo SKU previamente registrado. |  
| Mockups | *(Pendiente de diseño)* |  

---

### Evaluación de criterios de buena historia de usuario

| Criterio | Cumple (Sí/No) | Comentarios | Realizado por |  
|---|---|---|---|  
| Independiente | Sí | La funcionalidad es específica y no depende de otras historias. |   |  
| Negociable | Sí | Permite ajustes en el diseño del formulario y la validación. |   |  
| Valiosa | Sí | Mantiene actualizado el inventario de productos disponibles. |   |  
| Estimable | Sí | La historia es clara y permite una estimación razonable del esfuerzo necesario. |   |  
| Pequeña | Sí | La tarea es concreta y alcanzable en un ciclo de desarrollo. |   |  
| Verificable | Sí | Los criterios de aceptación son claros y pueden validarse fácilmente. |   |  
