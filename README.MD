# OPTIMIZACIÓN 1:
Eliminación de dependencias externas (Bootstrap, jQuery, Moment, Font Awesome, Google Fonts)

## ¿Por qué se hace?
 - Cada librería añade múltiples peticiones HTTP → más tiempo de carga.
- Aumenta el peso total descargado (cientos de KB innecesarios).
- Más transferencia de datos = más consumo energético en redes y servidores.
- También incrementa el uso de CPU del dispositivo al parsear y ejecutar código.

## Impacto:
- Mejora el rendimiento en móviles de gama baja.
- Reduce consumo de batería.
- Disminuye huella de carbono digital (menos datos transmitidos).



# OPTIMIZACIÓN 2:
Uso de fuentes del sistema en lugar de Google Fonts

## ¿Por qué se hace?
- Las fuentes externas requieren descarga adicional (archivos .woff/.woff2).
- Bloquean el renderizado inicial (FOIT/FOUT).
 - Añaden latencia por conexión a servidores externos.

## Impacto:
- Renderizado más rápido.
- Menos consumo de datos.
- Menos dependencia de servicios externos.



# OPTIMIZACIÓN 3:
Eliminación de Bootstrap → CSS nativo

## ¿Por qué se hace?
- Bootstrap carga miles de líneas de CSS que no se utilizan.
- Solo se necesitaban estilos básicos (layout, botón, tipografía).
- Menos CSS = menos bytes descargados y menos trabajo del navegador.

## Impacto:
- Reducción drástica del peso (~150KB+ solo CSS).
- Renderizado más rápido.



# OPTIMIZACIÓN 4:
Reducción del tamaño de imagen (de 3000px a 1600px)

## ¿Por qué se hace?
- Las imágenes son el recurso más pesado en la web.
- 3000px es innecesario para la mayoría de pantallas.
- Se reduce el peso sin afectar perceptiblemente la calidad.

## Impacto:
- Menos consumo de datos del usuario.
- Carga más rápida.
- Menor consumo energético en red.



# OPTIMIZACIÓN 5:
Mejora de accesibilidad (prefers-reduced-motion)

## ¿Por qué se hace?
- Algunos usuarios tienen sensibilidad al movimiento.
 - Permite respetar configuraciones del sistema operativo.

## Impacto:
- Mejora la accesibilidad sin coste de rendimiento.
      


# OPTIMIZACIÓN 6:
Sustitución de Font Awesome por emoji

## ¿Por qué se hace?
 - Font Awesome puede pesar más de 100KB y solo usabamos un icono

## Impacto:
- Eliminación de una librería completa.
- Menos peticiones y menor peso.
     


# OPTIMIZACIÓN 7:
Sustitución de jQuery + Moment.js por JS nativo

## ¿Por qué se hace?
- jQuery (~80KB) y Moment (~60KB) son excesivos para una tarea simple.
- JavaScript moderno ya incluye APIs equivalentes.

## Impacto:
- Menos peso descargado.
- Menor uso de CPU.
- Menor consumo energético.