Paolavpd# 🪐 El Mundo de Isabella

Juego web educativo para niños y niñas de 8 a 10 años. Seis mundos con ciencia, retos matemáticos, adivinanzas, juegos de palabras y memoria. Todo en español, sin publicidad, sin registro y sin recoger ningún dato.

**Jugar:** https://USUARIO.github.io/mundo-de-isabella/
*(reemplaza `USUARIO` por tu nombre de usuario de GitHub cuando actives GitHub Pages)*

---

## Los seis mundos

| Mundo | Qué se practica |
|---|---|
| 🔬 Laboratorio de Chispas | Cuerpo humano, plantas, planetas, estados del agua, circuitos eléctricos |
| 🔢 Valle de los Números | Multiplicación, series lógicas, problemas con dinero, perímetros, tiempo |
| 🌵 Desierto de las Adivinanzas | Acertijos clásicos, con pista y explicación del truco |
| 🔤 Isla de las Palabras | Anagramas, sinónimos, antónimos, palíndromos, ortografía |
| 🧠 Torre de la Memoria | Mini-juego de encontrar 6 parejas |
| ⭐ Constelación Isabella | Reto final mezclado, se desbloquea al terminar los otros cinco |

Cada mundo da hasta **3 estrellas** (18 en total). Al completarlos todos aparece un diploma con el nombre del jugador.

## Cómo funciona

- **Un solo archivo.** Todo el juego vive en `index.html`: HTML, CSS y JavaScript juntos. No hay que instalar ni compilar nada.
- **Sin librerías externas.** Solo se cargan las tipografías de Google Fonts; si no hay internet, el juego usa las del sistema y sigue funcionando.
- **Sonidos generados en vivo** con la Web Audio API — no hay archivos de audio que descargar.
- **El progreso se guarda** en el navegador de cada niño (`localStorage`). Nada se envía a ningún servidor: cada jugador tiene sus propias estrellas en su propio dispositivo.
- **Diseñado para celular** primero: botones grandes, una sola columna, sin desplazamiento lateral. También se ve bien en tablet y computador.

## Probarlo en tu computador

Descarga `index.html` y ábrelo con doble clic en cualquier navegador. Eso es todo.

## Publicarlo gratis con GitHub Pages

1. Sube este repositorio a tu cuenta de GitHub.
2. Entra a **Settings → Pages**.
3. En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
4. Espera uno o dos minutos: tu enlace público será `https://USUARIO.github.io/mundo-de-isabella/`.

## Cambiar o agregar preguntas

Las preguntas están en `index.html`, dentro de la lista `MUNDOS` (busca `============ CONTENIDO ============`). Cada una tiene esta forma:

```js
{
  p: "¿Cuál es el planeta más cercano al Sol?",   // la pregunta
  o: ["Venus", "Marte", "Mercurio", "La Tierra"], // las cuatro opciones
  r: 2,                                           // posición de la correcta (0, 1, 2 o 3)
  e: "Mercurio es el más cercano y el más pequeño del sistema solar.",  // explicación
  pista: "Es el más pequeño de todos."             // opcional, solo en adivinanzas
}
```

Ojo con `r`: se cuenta desde **0**, así que la primera opción es `0` y la cuarta es `3`.

Si agregas o quitas preguntas de un mundo, las estrellas se ajustan solas (3 estrellas con 90% de aciertos, 2 con 70%, 1 con 50%).

## Licencia

Uso libre para fines educativos. Hecho con cariño para Isabella y sus compañeros de clase.
