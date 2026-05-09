# 🏛️ SAT Agente - Kiosco Virtual (Prototipo)

![Estado](https://img.shields.io/badge/Estado-Prototipo-blue)
![Tecnologías](https://img.shields.io/badge/React-Vite-cyan)
![UI](https://img.shields.io/badge/Framer_Motion-Animaciones-pink)

Este proyecto es un **prototipo funcional de software para Kioscos de Autoservicio** diseñado para el SAT (Servicio de Administración Tributaria). Su objetivo es agilizar las consultas y pagos de deudas municipales (arbitrios, multas vehiculares, papeletas) a través de una interfaz táctil, intuitiva y accesible.

## 🚀 Características Principales

- **Interfaz Táctil Optimizada**: Botones grandes, flujos claros y teclados virtuales en pantalla integrados.
- **Multilingüe**: Soporte integrado para **Español, Quechua y Aymara**, garantizando inclusión ciudadana.
- **Consultas Dinámicas**: Búsqueda por DNI, Placa vehicular o número de Papeleta.
- **Simulación de Pagos y Fraccionamientos**: Permite seleccionar múltiples deudas, simular el pago total o solicitar fraccionamiento en cuotas (3, 6, 9 o 12 meses).
- **Envío de Comprobantes**: Simulación de envío de recibos digitales por correo electrónico.

## 💻 Tecnologías Utilizadas

- **Frontend**: React.js + Vite
- **Estilos y Animaciones**: Vanilla CSS + Framer Motion (Transiciones fluidas entre pantallas)
- **Íconos**: Lucide React
- **Backend (Opcional/Original)**: Node.js, Express y SQLite (better-sqlite3)
- **Desktop**: Electron (para entorno de kiosco cerrado)

> *Nota: La versión pública en GitHub Pages utiliza datos simulados inyectados directamente en React para permitir una demostración rápida y accesible sin necesidad de servidor.*

## 🌐 Demostración en Vivo

Puedes probar el prototipo estático directamente desde tu navegador:
👉 **[Ver Demo en Línea](https://LichtSebas.github.io/sat-kiosco-demo/)**

*(Te recomendamos visualizarlo en pantalla completa o simular una resolución de tablet/pantalla para la mejor experiencia de usuario).*

## 📚 Documentación del Proyecto

Para conocer más detalles técnicos y de diseño sobre este software, consulta los siguientes documentos:

- 🏛️ [**Arquitectura** (`docs/architecture.md`)](docs/architecture.md): Detalles sobre la topología del sistema (Frontend, Backend, Kiosco).
- 📡 [**Documentación API** (`docs/api.md`)](docs/api.md): Endpoints, peticiones y respuestas del servidor Express.
- 🎨 [**Decisiones de Diseño (UX)** (`docs/ux-decisions.md`)](docs/ux-decisions.md): Explicación de la UI, botones grandes, inclusión multilingüe y accesibilidad.
- 🗺️ [**Hoja de Ruta / Roadmap** (`docs/roadmap.md`)](docs/roadmap.md): Estado actual y futuras integraciones de hardware (POS, Impresoras).

## 🛠️ Instalación Local (Con Backend Real)

Si tienes acceso al repositorio privado y deseas correr el proyecto en tu máquina con la base de datos SQLite y Electron:

1. Instala las dependencias:
   ```bash
   npm install
   ```
2. Restaura el frontend original:
   - Elimina el archivo `src/App.jsx` actual (versión demo).
   - Renombra tu respaldo `src/App_backend.jsx` a `src/App.jsx`.
3. Inicia el servidor Node, Vite y la ventana de Electron en conjunto:
   ```bash
   npm run start:desktop
   ```

## 👤 Autor

Creado por **Sebastián** ([LichtSebas](https://github.com/LichtSebas)).
Proyecto desarrollado como demostración técnica para portafolio profesional.
