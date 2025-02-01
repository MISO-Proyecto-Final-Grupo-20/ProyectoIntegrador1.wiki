# Visión de Arquitectura

## 1. Problema del negocio a resolver

La falta de automatización y centralización de los procesos de fabricantes, clientes, ventas, inventario y logística genera fragmentación en la información, baja visibilidad operativa e ineficiencias en la gestión de pedidos, control de inventario y planificación de rutas de entrega. Esta situación impacta la capacidad de respuesta del negocio, incrementa los costos operativos y afecta la experiencia del cliente.

## 2. Objetivos de los stakeholders

El negocio ha definido los siguientes objetivos estratégicos:

1. Incrementar la participación en el mercado en un 3% en los países en los que CCP tiene presencia en los próximos 4 años.
2. Aumentar la cobertura geográfica dentro de los países, alcanzando al menos el 20% de las ciudades intermedias en los próximos 4 años.
3. Reducir en 10% los errores de logística en los siguientes 2 años.
4. Reducir en 60% las pérdidas de productos vencidos en el próximo año.
5. Reducir en 20% los inventarios en las bodegas en el próximo año.
6. Reducir en 15% las órdenes con inventario insuficiente en el próximo año.
7. Reducir en 50% las pérdidas de productos por robos en el próximo año.


## 3. Identificación de riesgos

El diseño de la arquitectura presenta los siguientes riesgos:

- **Escalabilidad**: Posibles limitaciones en el crecimiento del sistema, afectando el rendimiento y la disponibilidad.
- **Desempeño**: Latencia en consultas de inventario y rutas de entrega que impacte la experiencia del usuario.
- **Disponibilidad**: Falta de mecanismos de tolerancia a fallos que afecten la continuidad del negocio.
- **Seguridad**: Riesgos de filtración o corrupción de datos sensibles de clientes y operaciones.
- **Consistencia de datos**: Inconsistencias entre módulos que afecten la información de pedidos y entregas.
- **Optimización de rutas**: Complejidad en la planificación eficiente de entregas en tiempo real.

## 4. Restricciones de negocio y tecnología

1. La definición de arquitectura y las pruebas de concepto deben realizarse en 8 semanas.
2. La aplicación debe ser desarrollada en 8 semanas a partir de la aprobación de las pruebas de concepto.
3. El equipo de arquitectura deberá estar conformado por 4 ingenieros que trabajarán 8 semanas en la definición de la arquitectura y pruebas de concepto.
4. El equipo de desarrollo deberá estar conformado por 4 ingenieros que trabajarán 8 semanas en el desarrollo del producto para pruebas de usuarios.
5. El alcance del prototipo del producto será acordado con el cliente.
6. La aplicación debe constar de:
   - Una aplicación web para proveedores y logística.
   - Una aplicación móvil para los vendedores.
   - Una aplicación móvil para los clientes.
7. La aplicación se debe desplegar en un proveedor de nube pública.
8. El diseño de la arquitectura debe facilitar la integración con sistemas externos en el futuro, sin requerir modificaciones estructurales significativas.
9. Las aplicaciones móviles deben ser compatibles con dispositivos de gama media y baja, asegurando su accesibilidad para vendedores y tenderos en diversas condiciones tecnológicas.
10. El acceso a la aplicación web debe estar optimizado para distintos navegadores modernos, evitando incompatibilidades con versiones recientes de Chrome, Edge y Firefox.


