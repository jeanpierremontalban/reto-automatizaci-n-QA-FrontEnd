# Conclusiones del Reto Técnico

## Autor: Jean Pierre Montalban
## Fecha: 02 de abril de 2026

---

## 1. Aprendizajes

- La combinación de **Playwright + Cucumber + TypeScript** permite construir una suite de pruebas robusta, legible y mantenible.
- El patrón **Page Object Model (POM)** fue clave para mantener el código organizado, evitando duplicación y facilitando futuros cambios en la UI.
- Cucumber permite que los escenarios sean comprensibles tanto para perfiles técnicos como no técnicos, lo que mejora la comunicación en el equipo.

## 2. Desafíos encontrados

- Configurar correctamente la integración entre Playwright y Cucumber en TypeScript requirió ajustes en el archivo de configuración y en los paths de los steps.
- Manejar el ciclo de vida del navegador (abrir/cerrar) entre escenarios fue un punto a cuidar para evitar interferencias entre tests.
- Identificar los selectores correctos para cada elemento de la UI de SauceDemo requirió inspección detallada del DOM.

## 3. Resultados obtenidos

- Se automatizaron exitosamente **5 escenarios** críticos del flujo de la aplicación:
  - Login exitoso
  - Login con usuario bloqueado
  - Agregar producto al carrito
  - Ver productos en el carrito
  - Completar el proceso de compra (checkout)
- El tiempo total de ejecución de los tests es inferior a **15 segundos**.

## 4. Mejoras futuras

- Integrar los tests en un pipeline de **CI/CD** (por ejemplo, GitHub Actions) para ejecución automática en cada push.
- Agregar generación de reportes HTML con herramientas como **Allure** o **cucumber-html-reporter**.
- Ampliar la cobertura con escenarios negativos adicionales y pruebas de rendimiento básicas.
- Configurar ejecución en modo **headless** para entornos de integración continua.

## 5. Conclusión general

Este reto técnico permitió demostrar la capacidad de diseñar e implementar un framework de automatización de pruebas desde cero, aplicando buenas prácticas de desarrollo de software. La solución es escalable, mantenible y lista para integrarse en un flujo de trabajo profesional de QA.
