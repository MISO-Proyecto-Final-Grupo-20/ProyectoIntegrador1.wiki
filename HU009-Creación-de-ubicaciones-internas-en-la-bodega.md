## Historia de usuario detallada

| Identificador | HU009 |  
|---|---|  
| Nombre | Creación de ubicaciones internas en la bodega |  
| Descripción | Como administrador quiero registrar las ubicaciones internas de una bodega para organizar el almacenamiento y facilitar el cálculo de rutas de recogida. |  
| Criterios de aceptación |  
| | El formulario de registro debe incluir los siguientes campos obligatorios: |  
| | - **IDBodega**: Selector para identificar a qué bodega pertenece la ubicación. |  
| | - **Coordenada X**: Número entero positivo que representa la posición horizontal. |  
| | - **Coordenada Y**: Número entero positivo que representa la posición vertical. |  
| | - **Nivel**: Número entero positivo que representa el nivel vertical (ejemplo: 1 para nivel inferior, 2 para nivel superior). |  
| | Al completar el registro, el sistema debe confirmar con un mensaje que la ubicación fue registrada exitosamente. |  
| | El sistema debe validar que no exista otra ubicación con las mismas coordenadas (X, Y) y nivel en la misma bodega. |  
| Mockups | *(Pendiente de diseño)* |  

---

### Evaluación de criterios de buena historia de usuario

| Criterio | Cumple (Sí/No) | Comentarios | Realizado por |  
|---|---|---|---|  
| Independiente | Sí | La funcionalidad es específica y no depende de otras historias. |   |  
| Negociable | Sí | Permite ajustes en los campos requeridos y flujos del registro. |   |  
| Valiosa | Sí | Organiza el almacenamiento y facilita el cálculo de rutas de recogida. |   |  
| Estimable | Sí | La historia es clara y permite una estimación razonable del esfuerzo necesario. |   |  
| Pequeña | Sí | La tarea está claramente definida y es alcanzable en un ciclo de desarrollo. |   |  
| Verificable | Sí | Los criterios de aceptación son claros y pueden validarse fácilmente. |   |  
