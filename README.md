# Mecanismos de transformación

Simulador web de mecanismos que transforman el movimiento. Funciona en el navegador, sin instalar nada, con el mismo estilo que los programas de [engranajes](https://maalarconz.github.io/engranajes/) y [polipastos](https://maalarconz.github.io/polipastos/).

**Demo:** https://maalarconz.github.io/mecanismos_transformacion/

## Mecanismos

| Mecanismo | Qué transforma | Se puede configurar |
|---|---|---|
| **Levas-Excéntricas** | Giro → vaivén del seguidor | Leva de disco o de tambor; perfil pera, corazón, caracol, ovalada, excéntrica (excentricidad desde 0 mm) o **dibujado a mano**; seguidor lineal (punta, rodillo, plano) o angular (balancín) |
| **Biela-manivela** | Giro ⇄ vaivén | Elemento motor (manivela o émbolo), radio de manivela, longitud de biela, diámetro del émbolo, descentrado |
| **Cigüeñal** | Giro ⇄ vaivén de varios émbolos | 1, 2, 3, 4 o 6 cilindros, radio del codo, biela, diámetro (calcula la cilindrada) |
| **Manivela-biela-manivela** | Giro → giro o balanceo | Paralelas (distancia entre ejes, radio y diámetro de los discos) o cuadrilátero (manivela-balancín o doble manivela); los controles solo admiten medidas que cumplen la ley de Grashof |
| **Yugo escocés** | Giro → vaivén armónico | Variante (tetón y ranura o excéntrica de marco), radio r |
| **Piñón-cremallera** | Giro ⇄ movimiento rectilíneo | Dientes, módulo, recorrido; al final del recorrido se para o los últimos dientes (con muelle) saltan |
| **Tornillo-tuerca** | Giro → movimiento rectilíneo lento | Paso, número de entradas, recorrido |
| **Cruz de Malta** | Giro continuo → giro intermitente | Número de ranuras (3–8), distancia entre ejes |
| **Trinquete** | Vaivén de una palanca → giro en un solo sentido | Dientes, amplitud de la palanca, radio. Uña fija y uña de empuje con muelle |
| **Rueda libre** | Arrastra en un sentido, libre en el otro | Bicicleta con plato, cadena y rueda. «Tú pedaleas» (arrastra el pedal), pedalear y parar, hacia atrás o irregular; rozamiento |
| **Embrague** | Une y separa motor y salida | Pedal que se arrastra con el ratón (embragado, patinando, desembragado), diafragma, disco con estrías, carga |
| **Caja de cambios** | Giro → giro con otra velocidad y sentido | 3, 4 o 5 marchas; palanca de cambios que se arrastra por la rejilla en H (R, N, 1ª…) y tacómetro del eje de salida |
| **Juntas de transmisión** | Giro entre ejes no alineados | Rígida de platos (clásica), cardán, doble cardán con tres ejes (en fase o giradas 90°), homocinética, Oldham y flexible (hasta 5°); ángulo o desplazamiento entre ejes |

En todos:

- Velocidad del motor (rpm), sentido de giro, cámara lenta, pausa y un control para mover el ángulo de entrada a mano.
- Lectura grande del dato principal (carrera, avance por vuelta, cilindrada, rpm de salida…) con posición y velocidad actuales.
- Diagrama de movimiento (posición de la salida frente al ángulo del motor) con un cursor que sigue a la animación. En la caja de cambios, tabla de marchas (pulsa una fila para meterla); en la rueda libre y el embrague, la velocidad de entrada y de salida de los últimos 8 segundos.
- Explicación y fórmula de cada mecanismo.
- Botón **🧊 3D** (tecla V): el mismo mecanismo en volumen, animado y sincronizado con el dibujo. Necesita conexión a internet para cargar Three.js.
- Rojo = elemento motor (entrada); azul = elemento de salida. En 3D, los ejes y volantes que giran llevan unas franjas para que se aprecie el giro.

## Direcciones directas

Cada mecanismo tiene su dirección, útil para enlazarlo en una tarea:
`https://maalarconz.github.io/mecanismos_transformacion/?m=leva` (también `#leva` o la dirección corta `…/mecanismos_transformacion/leva`, que funciona gracias a `404.html`).
Nombres: `leva`, `biela`, `ciguenal`, `mbm`, `yugo`, `cremallera`, `tornillo`, `malta`, `trinquete`, `ruedalibre`, `embrague`, `caja`, `juntas`.

## Uso

Abre `index.html` en cualquier navegador moderno o visita la demo de GitHub Pages. En el dibujo: arrastra para desplazar, rueda del ratón para acercar, barra espaciadora para pausar.
