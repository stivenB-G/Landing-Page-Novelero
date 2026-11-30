---
sessionId: session-261129-154631-beuj
---

# Requisitos

### Objetivo
Presentar el aviso previo a la descarga como pasos numerados fáciles de seguir.

### Alcance
- Reorganizar el texto actual del modal de descarga en una secuencia breve: verificar el origen, descargar, revisar el aviso de Android y decidir si continuar con la instalación.
- Mantener visible que una advertencia general no confirma que el archivo sea seguro y que no se debe ignorar una detección específica de Play Protect; ante dudas, cancelar.
- Conservar los botones actuales de cancelar y descargar.

# Diseño técnico

### Implementación
- En `index.html`, cambiar los párrafos de `#download-modal-description` por una lista ordenada con los pasos, preservando el título, las etiquetas accesibles y las acciones del modal.
- En `styles.css`, dar formato a esa lista para mejorar la jerarquía visual y el espaciado, respetando los estilos existentes de `.modal-body` y la adaptación móvil.
- No se requiere modificar `script.js`: la apertura, el cierre y la descarga ya están implementados.

### Validación
Comprobar el orden y legibilidad de los pasos, la visualización en móvil y escritorio, y que cancelar y continuar descargando mantengan su comportamiento.

# Delivery Steps

### ✓ Step 1: Convertir el aviso del modal en pasos numerados
El modal de descarga explica el proceso como una secuencia numerada sin alterar sus acciones.
- Reemplazar los párrafos dentro de `#download-modal-description` en `index.html` por una lista ordenada.
- Organizar los pasos alrededor de verificar el sitio y el desarrollador, continuar la descarga, revisar las advertencias de Android y decidir si instalar.
- Mantener explícito que una alerta de Play Protect sobre posible daño no debe ignorarse y que, si hay dudas, se debe cancelar.

### ✓ Step 2: Dar formato y validar la guía en el modal
Los pasos se leen claramente en escritorio y móvil, y los controles actuales siguen funcionando.
- Estilizar la lista numerada en `styles.css`, integrándola con `.modal-body` y el diseño actual del modal.
- Revisar visualmente el espaciado y la legibilidad en anchos de escritorio y móvil.
- Confirmar que los controles Cancelar y Continuar y descargar conservan su comportamiento, sin modificar `script.js`.