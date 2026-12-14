# Mecanismos de transformación

Simulador web de mecanismos que transforman el movimiento. Funciona en el navegador, sin instalar nada, con el mismo estilo que los programas de [engranajes](https://maalarconz.github.io/engranajes/) y [polipastos](https://maalarconz.github.io/polipastos/).

**Demo:** https://maalarconz.github.io/mecanismos_transformacion/

## Mecanismos

| Mecanismo | Qué transforma | Se puede configurar |
|---|---|---|
| **Leva** | Giro → vaivén del seguidor | Perfil (pera, corazón, caracol, ovalada), seguidor (punta, rodillo, plano), radio base, elevación |
| **Excéntrica** | Giro → vaivén | Seguidor plano o collar y biela, diámetro del disco, excentricidad, longitud de biela |
| **Biela-manivela** | Giro ⇄ vaivén | Elemento motor (manivela o émbolo), radio de manivela, longitud de biela, diámetro del émbolo, descentrado |
| **Cigüeñal** | Giro ⇄ vaivén de varios émbolos | 1, 2, 3, 4 o 6 cilindros, radio del codo, biela, diámetro (calcula la cilindrada) |
| **Yugo escocés** | Giro → vaivén armónico | Radio del tetón |
| **Piñón-cremallera** | Giro ⇄ movimiento rectilíneo | Dientes, módulo, recorrido |
| **Tornillo-tuerca** | Giro → movimiento rectilíneo lento | Paso, número de entradas, recorrido |
| **Cruz de Malta** | Giro continuo → giro intermitente | Número de ranuras (3–8), distancia entre ejes |
| **Caja de cambios** | Giro → giro con otra velocidad y sentido | 3, 4 o 5 marchas, marcha puesta (R, N, 1ª…) |

En todos:

- Velocidad del motor (rpm), sentido de giro, cámara lenta, pausa y un control para mover el ángulo de entrada a mano.
- Lectura grande del dato principal (carrera, avance por vuelta, cilindrada, rpm de salida…) con posición y velocidad actuales.
- Diagrama de movimiento (posición de la salida frente al ángulo del motor) con un cursor que sigue a la animación. En la caja de cambios, tabla de marchas (pulsa una fila para meterla).
- Explicación y fórmula de cada mecanismo.
- Botón **🧊 3D** (tecla V): el mismo mecanismo en volumen, animado y sincronizado con el dibujo. Necesita conexión a internet para cargar Three.js.
- Rojo = elemento motor (entrada); azul = elemento de salida.

## Direcciones directas

Cada mecanismo tiene su dirección, útil para enlazarlo en una tarea:
`https://maalarconz.github.io/mecanismos_transformacion/?m=leva` (también `#leva` o la dirección corta `…/mecanismos_transformacion/leva`, que funciona gracias a `404.html`).
Nombres: `leva`, `excentrica`, `biela`, `ciguenal`, `yugo`, `cremallera`, `tornillo`, `malta`, `caja`.

## Uso

Abre `index.html` en cualquier navegador moderno o visita la demo de GitHub Pages. En el dibujo: arrastra para desplazar, rueda del ratón para acercar, barra espaciadora para pausar.
