# SauceDemo Automation 

Este proyecto automatiza pruebas end-to-end para la aplicación web [SauceDemo](https://www.saucedemo.com/) utilizando **Playwright**, **Cucumber**, **TypeScript** y el patrón de diseño **Page Object Model (POM)**.

---

## 📦 Tecnologías utilizadas

- [Node.js](https://nodejs.org/) (LTS)
- [Playwright](https://playwright.dev/)
- [Cucumber.js](https://cucumber.io/docs/guides/10-minute-tutorial/)
- TypeScript
- Page Object Model (POM)
- VS Code

---

## 📁 Estructura del proyecto

<img width="502" height="389" alt="image" src="https://github.com/user-attachments/assets/5ee23f6c-98ea-4339-9ed4-dcd40ac39767" />


-------------------------------------------------------------

## 🚀 Instrucciones de ejecución

### 1. Clona el repositorio

```bash
git clone https://github.com/JuniorAguilera/saucedemo-automation.git
cd saucedemo-automation
2. Instala dependencias
npm install
npx playwright install
3. Ejecuta los tests
npx cucumber-js --config tests/cucumber.js
💡 Usa npx para no instalar globalmente Cucumber.

✅ Escenarios cubiertos
Login exitoso (usuario válido)

Login fallido (usuario bloqueado)

Agregar producto al carrito

Ver productos en el carrito

Completar el proceso de compra

👤 Credenciales usadas
Usuario válido: standard_user / secret_sauce

Usuario bloqueado: locked_out_user / secret_sauce

✍️ Autor
Jean Pierre Montalban

📅 Fecha
02 de abril de 2026


