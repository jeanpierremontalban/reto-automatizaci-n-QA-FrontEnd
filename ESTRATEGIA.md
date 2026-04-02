# Informe de Estrategia de Automatización

## Autor: Jean Pierre Montalban
## Fecha: 02 de abril de 2026

---

## 1. Enfoque

Se utilizó una estrategia basada en pruebas **End-to-End** para validar los flujos más importantes de la aplicación **SauceDemo** desde la perspectiva del usuario.

## 2. Herramientas

- **Playwright**: para la automatización del navegador
- **Cucumber**: para definir escenarios en lenguaje natural
- **TypeScript**: por su robustez y mejor soporte para Playwright
- **Page Object Model (POM)**: para mantener el código modular y reutilizable

## 3. Patrones y buenas prácticas

- Se implementó el patrón **Page Object Model** para desacoplar la lógica de los pasos de la lógica de UI.
- Cada página (`LoginPage`, `ProductsPage`, `CartPage`, `CheckoutPage`) encapsula acciones reutilizables.
- Se validan mensajes visibles en la UI y URL de navegación para verificar que el flujo se complete correctamente.
- Cada test cierra el navegador al finalizar.

## 4. Escenarios considerados

- Login con credenciales válidas
- Login con usuario bloqueado
- Agregado de productos
- Validación de carrito
- Checkout completo hasta confirmación

## 5. Consideraciones

- Se utilizó `headless: false` para facilitar la visualización durante el desarrollo
- El tiempo de ejecución completo de los tests es inferior a 15 segundos
