# My Plans for the Future — Concentration Game

Juego de memoria (concentration / memory game) para emparejar **33 expresiones en inglés con su significado en español**. Unidad: *My Plans for the Future — Vocabulary Building Activity* (nivel A2–B1).

Un solo archivo `index.html`. Sin dependencias, sin build, sin frameworks. Funciona offline salvo por las fuentes de Google.

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo (por ejemplo `my-plans-future-game`).
2. Sube `index.html` y este `README.md` a la rama `main`.
3. Ve a **Settings → Pages**.
4. En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`. Guarda.
5. En 1–2 minutos tu juego estará en:
   `https://TU-USUARIO.github.io/my-plans-future-game/`

Comparte ese enlace con el alumnado o pégalo en un QR para proyectarlo en clase.

## Qué incluye

| Función | Detalle |
|---|---|
| 2 juegos | **Concentration** (memoria EN↔ES) y **Secret Sentences** (ordenar palabras para formar 20 frases) |
| 5 modos de memoria | Bloques A (Feelings & Fears), B (School Life), C (Dreams & Future), D (Skills & Success) y ★ Challenge con 10 pares aleatorios |
| 20 frases secretas | Cubren todo el vocabulario de la unidad, con traducción al español al acertar, pista guiada y contador de aciertos a la primera |
| Pronunciación | Al girar o emparejar una carta en inglés, el navegador pronuncia la expresión (Web Speech API) |
| Métricas | Pares, movimientos, precisión, racha, tiempo y mejor marca de la sesión |
| Repaso final | Al ganar se muestra la lista completa de pares encontrados para consolidar |
| Accesibilidad | Cartas navegables con teclado, `aria-live` para lectores de pantalla, respeta `prefers-reduced-motion` |
| Responsive | Rejilla fluida: funciona en móvil, tablet y pizarra digital |

Atajos: `R` = nueva partida · `M` = cambiar de juego · `Enter` = comprobar / siguiente frase · `H` = pista · `Esc` = cerrar resultados.

## Ideas de explotación didáctica

- **Antes de la ficha:** juega el bloque A y B para pre-enseñar el vocabulario, y luego reparte la hoja de *word scramble*.
- **Por parejas:** un alumno juega y el otro lleva la cuenta; al encontrar un par, quien observa tiene que decir una frase con esa expresión.
- **Competición por bloques:** cada equipo hace el modo ★ Challenge; gana el que consiga menos movimientos, no el más rápido (premia la memoria, no la prisa).
- **Producción escrita:** al terminar, la pantalla de repaso funciona como banco de palabras para escribir un texto de 60 palabras sobre sus planes de futuro.

## Personalizar el vocabulario

Todo el léxico está en el objeto `SETS`, al principio del `<script>`. Cada par es `["english", "español"]`. Las frases están justo debajo, en `SENTENCES`, como `["frase en inglés en minúscula", "traducción al español"]` — el juego desordena las palabras solo. Añade, quita o traduce lo que necesites: el juego se reconstruye solo.

```js
const SETS = {
  A:{name:"Feelings & Fears", data:[
    ["worried about","preocupado/a por"],
    ...
```

## Nota

Las puntuaciones se guardan solo durante la sesión (en memoria, no en `localStorage`), así que al recargar la página se reinician. Es intencional: en un aula con ordenadores compartidos evita que un grupo vea las marcas del anterior.
