# 🗺️ Hoja de Ruta (Roadmap)

Este documento detalla el estado actual del proyecto "SAT Agente" y las futuras fases de expansión planificadas.

## Fase 1: Prototipo Funcional (Completado) 🟢
- [x] Interfaz de usuario adaptativa para pantallas táctiles (Modo Kiosco).
- [x] Implementación de teclados virtuales personalizados (Numérico y QWERTY).
- [x] Soporte para múltiples idiomas (Español, Quechua, Aymara).
- [x] Backend local (Node + SQLite) con base de datos sembrada para pruebas.
- [x] Sistema de fraccionamiento de deudas.
- [x] Despliegue de demostración estática en GitHub Pages.

## Fase 2: Integración de Hardware y Pagos (En Progreso) 🟡
- [ ] **Integración de Pasarela de Pagos**: Conexión vía API con proveedores de POS físicos y virtuales (Izipay, Niubiz) para procesar tarjetas de crédito/débito.
- [ ] **Impresión Térmica**: Integración con impresoras térmicas (Ej. EPSON TM-T20) para emitir los comprobantes físicos directamente desde Electron.
- [ ] **Escáner de Código de Barras**: Permitir que el kiosco lea recibos físicos mediante un lector óptico.

## Fase 3: Seguridad y Administración (Planificado) 🔴
- [ ] **Modo Inactividad (Screensaver)**: Retorno automático a la pantalla de inicio después de 60 segundos de inactividad para proteger los datos del contribuyente anterior.
- [ ] **Dashboard Administrativo Web**: Un panel separado para que la municipalidad pueda visualizar estadísticas en tiempo real (ej. "Total recaudado en kioscos de Lima Norte hoy").
- [ ] **Monitoreo de Hardware**: Telemetría para avisar al administrador cuando el kiosco se quede sin papel de impresión o pierda conexión a internet.
