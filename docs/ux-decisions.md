# 🎨 Decisiones de Diseño y UX (Experiencia de Usuario)

Diseñar para un Kiosco o Cajero de Autoservicio en un espacio público (como una municipalidad) presenta retos muy diferentes a diseñar una página web tradicional. 

En este documento se justifican las principales decisiones tomadas para la interfaz de "SAT Agente".

## 1. Diseño Orientado al Tacto (Touch-First)
En pantallas grandes táctiles la precisión del usuario disminuye. 
- **Decisión**: Los botones son deliberadamente grandes (mínimo `48px` x `48px`) con abundante relleno (`padding`).
- **Feedback Táctil**: No hay estados "hover" (ya que no hay ratón). En su lugar, se utilizan animaciones con `Framer Motion` que "hunden" o iluminan los botones al presionarlos (`onClick`), asegurando al usuario que su toque fue registrado.

## 2. Inclusión y Multilingüismo
Dado que el SAT atiende a toda la población del Perú, la accesibilidad cultural es prioritaria.
- **Decisión**: Se integró un botón flotante y siempre visible para cambiar el idioma entre **Español, Quechua y Aymara** en cualquier punto del proceso.
- **Impacto**: Reduce la fricción de uso en zonas rurales y respeta la diversidad cultural del país.

## 3. Ausencia de Periféricos (Teclado/Mouse)
Un kiosco físico no siempre tiene teclado. Si lo tiene, suele desgastarse o vandalizarse.
- **Decisión**: Se implementó un Teclado Virtual dinámico en pantalla.
- **UX Adaptativa**: Cuando el usuario selecciona buscar por "DNI", el teclado cambia a solo números. Si selecciona "Matrícula/Placa", el teclado cambia a formato QWERTY, ahorrando espacio cognitivo y acelerando el ingreso de datos.

## 4. Tipografía y Contraste
El software se visualiza en entornos altamente iluminados (calles o pasillos).
- **Decisión**: Uso de esquemas de alto contraste (texto muy oscuro sobre fondo claro) y tipografías sin serifa de alta legibilidad (`Inter` o `Roboto`). Las alertas y deudas utilizan colores semánticos estrictos: Rojo para deudas altas/intereses, Verde para acciones exitosas y Azul para acciones primarias.

## 5. Prevención de Abandono (Flow Control)
En un espacio público, los usuarios pueden dejar el trámite a la mitad.
- **Decisión**: Aunque pendiente de integración total (Ver Roadmap), la arquitectura prohíbe retrocesos accidentales y en cada paso crtíco ofrece un botón inmenso de "Cancelar y Volver al Inicio" para resetear el estado y borrar los datos en pantalla de inmediato.
