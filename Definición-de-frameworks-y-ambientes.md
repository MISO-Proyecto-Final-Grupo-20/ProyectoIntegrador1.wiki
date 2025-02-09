# Definición de Frameworks y Ambientes para el Proyecto

## **1. Framework para Pruebas**

### Backend
- **Framework para pruebas unitarias:** [[xUnit](https://xunit.net/)](https://xunit.net/)
- **Framework para pruebas de integración:** [[Cypress](https://www.cypress.io/)](https://www.cypress.io/)
- **Framework para pruebas de carga:** [[k6](https://k6.io/)](https://k6.io/)

**Estrategia de pruebas:**
- Las pruebas estarán separadas por tipo:
  - Pruebas unitarias: Validación de funcionalidades aisladas del backend.
  - Pruebas de integración: Validación del flujo entre componentes del backend utilizando Cypress.
  - Pruebas de carga: Evaluación del rendimiento del backend utilizando k6.

### Frontend Web (Angular 18)
- **Framework para pruebas unitarias:** Jasmine y Karma.
- **Framework para pruebas E2E:** Cypress.
- **Internacionalización:** Uso de [[@angular/localize](https://angular.io/guide/i18n)](https://angular.io/guide/i18n) para manejar múltiples idiomas de forma nativa.

**Estrategia de pruebas:**
- Pruebas unitarias con Jasmine y Karma para validar componentes y servicios individuales.
- Pruebas E2E con Cypress para simular flujos completos de usuario.

### Componente Móvil (Angular 18 + Capacitor)
- **Framework para pruebas:**
  - Jasmine y Karma para pruebas unitarias.
  - Cypress para pruebas E2E, reutilizando configuraciones del frontend web.
- **Internacionalización:** Uso de [[@angular/localize](https://angular.io/guide/i18n)](https://angular.io/guide/i18n) para mantener consistencia con la versión web.
- **Pruebas automatizadas en dispositivos:** Uso manual de [[Firebase Test Lab](https://firebase.google.com/products/test-lab)](https://firebase.google.com/products/test-lab) para ejecutar pruebas en dispositivos reales y emuladores.

---

## **2. Ambiente Cloud para Backend**

### Plataforma Cloud
- **Proveedor:** Azure.
- **Servicio utilizado:** [[Azure Kubernetes Service (AKS)](https://azure.microsoft.com/en-us/services/kubernetes-service/)](https://azure.microsoft.com/en-us/services/kubernetes-service/).
- **Lenguaje y Framework:** Backend construido en **.NET 9**.

### Herramientas para Pruebas
- **Pruebas de API:** Uso de [[Postman](https://www.postman.com/)](https://www.postman.com/) para pruebas manuales y validaciones.
- **Pruebas de carga:** Uso de k6 para evaluar el rendimiento de los servicios alojados en AKS.
- **Herramientas de monitoreo:** Utilización de las herramientas integradas del portal de Azure para analizar métricas y logs del rendimiento durante y después de las pruebas.

### Estrategia de Despliegue
- Entornos definidos:
  - **Entorno de pruebas:** Para validación manual y automatizada de las funcionalidades.
  - **Entorno de producción:** Para usuarios finales.
- **Gestión del entorno:**
  - Configuración manual de entornos y recursos en AKS.
  - Despliegue automatizado mediante Azure DevOps.

---

## **3. Estrategia General de Pruebas**

### Gestión de Pruebas
- Los frameworks y herramientas de pruebas estarán separados por tipo (unitarias, integración y E2E).
- Pruebas E2E estarán centralizadas en Cypress y se realizarán tanto para el frontend web como para el móvil.

### Reporte de Errores y Logs
- Manejo de errores a través de **issues** en GitHub.
- Monitoreo de métricas clave con herramientas integradas en el portal de Azure para analizar el rendimiento durante las pruebas.

---

## **4. Consideraciones Adicionales**

- **Consistencia en frameworks:**
  - Reutilización de Cypress y @angular/localize en los componentes web y móvil para mantener consistencia.
- **Pruebas manuales específicas:**
  - Uso manual de Firebase Test Lab para validar funcionalidades específicas en dispositivos reales y emuladores.

---

## **5. Tecnologías Principales**
- **Backend:** Construido en .NET 9.
- **Frontend Web:** Construido en Angular 18.
- **Aplicación Móvil:** Construida en Angular 18 y Capacitor.

