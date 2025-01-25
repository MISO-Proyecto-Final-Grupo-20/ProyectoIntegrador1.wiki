## Historia de usuario detallada

| Identificador | HU011 |  
|---|---|  
| Nombre | Registro de cliente |  
| Descripción | Como cliente quiero registrarme en la aplicación móvil para poder realizar pedidos, consultar el estado de mis entregas y calcular distancias entre mi ubicación y las bodegas. |  
| Criterios de aceptación |  
| | El formulario de registro debe incluir los siguientes campos obligatorios: |  
| | - **Nombre completo**: Hasta 100 caracteres. |  
| | - **Correo electrónico**: Hasta 100 caracteres. Validar formato de correo. |  
| | - **Teléfono**: Hasta 15 caracteres numéricos. |  
| | - **Dirección de entrega**: Hasta 200 caracteres. |  
| | - **Ubicación geográfica**: Coordenadas GPS con los campos: |  
| |   - **Latitud**: Número decimal que represente la posición en el eje norte-sur (entre -90 y 90). |  
| |   - **Longitud**: Número decimal que represente la posición en el eje este-oeste (entre -180 y 180). |  
| | - **Contraseña**: Hasta 50 caracteres. Debe cumplir con los requisitos mínimos de seguridad (longitud mínima de 8 caracteres, al menos un número, una letra mayúscula y un carácter especial). |  
| | El cliente debe recibir un mensaje de confirmación indicando que el registro fue exitoso. |  
| | El sistema debe validar que no exista otro cliente registrado con el mismo correo electrónico. |  
| | La operación debe completarse en menos de 1 segundo. |  
| Mockups | *(Pendiente de diseño)* |  

---

### Evaluación de criterios de buena historia de usuario

| Criterio | Cumple (Sí/No) | Comentarios | Realizado por |  
|---|---|---|---|  
| Independiente | Sí | La funcionalidad es específica y no depende de otras historias. |   |  
| Negociable | Sí | Permite ajustes en los campos requeridos y flujos del registro. |   |  
| Valiosa | Sí | Permite a los clientes acceder a las funcionalidades de la aplicación y soporta cálculos logísticos. |   |  
| Estimable | Sí | La historia es clara y permite una estimación razonable del esfuerzo necesario. |   |  
| Pequeña | Sí | La tarea está claramente definida y es alcanzable en un ciclo de desarrollo. |   |  
| Verificable | Sí | Los criterios de aceptación son claros y pueden validarse fácilmente. |   |  
