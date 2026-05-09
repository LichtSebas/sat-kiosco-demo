# 🏛️ Arquitectura del Sistema

El proyecto "SAT Agente" está diseñado bajo una arquitectura modular y adaptativa, permitiendo su funcionamiento tanto como aplicación web convencional (para despliegue en línea/portafolio) como en entornos cerrados de Kiosco (aplicación de escritorio).

## 1. Topología del Sistema

El ecosistema completo se divide en tres capas principales:

### Capa de Presentación (Frontend)
- **Tecnología**: React.js + Vite
- **Propósito**: Maneja toda la Interfaz de Usuario (UI) y la Experiencia de Usuario (UX).
- **Gestión de Estado**: Utiliza Hooks de React (`useState`, `useEffect`, `useCallback`) para controlar el flujo de navegación (Bienvenida -> Búsqueda -> Resumen -> Pago -> Recibo).
- **Animaciones**: `framer-motion` se utiliza para orquestar las transiciones de estado y dar un feedback visual de que el sistema está respondiendo al toque.

### Capa Lógica (Backend)
- **Tecnología**: Node.js + Express
- **Propósito**: Servir como API RESTful para la consulta y liquidación de deudas.
- **Ventaja**: Desacoplar la lógica del negocio del frontend permite que en un futuro el kiosco físico pueda conectarse a los servidores reales de la municipalidad mediante VPN sin modificar la interfaz.

### Capa de Datos
- **Tecnología**: SQLite (`better-sqlite3`)
- **Propósito**: Almacenamiento local ultrarrápido para prototipado rápido.
- **Estructura**: Tablas relacionales para `taxpayers` (contribuyentes) y `debts` (deudas).

## 2. Entorno de Despliegue (Kiosco Físico)

Para el despliegue en tótems interactivos o cajeros de autoservicio reales, el proyecto utiliza **Electron**.
- Electron envuelve la aplicación web de Vite y el servidor Node.js en una única ventana de escritorio sin bordes (`frameless`).
- Esto evita que el usuario pueda acceder al sistema operativo subyacente (Modo Kiosco), bloqueando atajos de teclado y clics derechos.

## 3. Modo Desconectado (Demostración)

Para facilitar la revisión del código en portafolios públicos (GitHub Pages), se ha implementado un mecanismo de inyección de datos "Mock" (datos simulados) directamente en React, omitiendo por completo las capas de Backend y Datos, logrando un alojamiento 100% estático.
