
# Automatización - Registro de Cliente (Ticketazo)

## 📍 Descripción
Automatización E2E del formulario de registro de cliente en (https://ticketazo.com.ar), utilizando Cypress.

## 🧰 Estructura
- `fixtures/`: datos positivos y negativos (`register.ok.json`, `register.bad.json`)
- `support/commands.js`: comandos personalizados para inputs, selects y fechas
- `e2e/register/register.cy.js`: contiene los tests principales
- `utils/generators.js`: utilitario opcional para generar datos dinámicos

