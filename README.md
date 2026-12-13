# PCAM Kettlebell Training

Una app web liviana que te acompaña mientras entrenás: te dice qué ejercicio sigue, cuántas series y repeticiones te quedan, y te cuenta el descanso. Nació para usarse al costado de un video de YouTube, en una ventana chica, sin distraer.

Sirve para entrenar con kettlebell (pesa rusa), con calistenia (solo con el cuerpo) y para el calentamiento y el estiramiento del final.

**Usala ahora:** https://pcamr.github.io/pcam-kettlebell-training/

| Inicio | Ejercicio | Descanso | Ficha |
|---|---|---|---|
| ![Inicio, modo claro](capturas/1-inicio-light.png) | ![Ejercicio, modo claro](capturas/2-ejercicio-light.png) | ![Descanso, modo claro](capturas/3-descanso-light.png) | ![Ficha, modo claro](capturas/4-ficha-light.png) |
| ![Inicio, modo oscuro](capturas/1-inicio-dark.png) | ![Ejercicio, modo oscuro](capturas/2-ejercicio-dark.png) | ![Descanso, modo oscuro](capturas/3-descanso-dark.png) | ![Ficha, modo oscuro](capturas/4-ficha-dark.png) |

## Qué hace

- **Arma la sesión del día:** calentamiento, ejercicios y relajación, según el enfoque (completo, tren superior, tren inferior, core o calistenia), la duración (30, 45 o 60 min) y la intensidad (suave, normal o fuerte).
- **Te guía paso a paso:** muestra el ejercicio con imágenes de la posición inicial y final, la serie en curso y una indicación corta de técnica.
- **Acota los descansos:** un cronómetro grande marca el descanso y avisa qué viene después.
- **Rutinas propias:** podés armar y guardar las tuyas.
- **Modo claro y oscuro,** atajos de teclado y copia de seguridad de tus datos.

## Cómo usarla

Abrí el link en el navegador del celular o de la computadora. No hace falta instalar nada ni crear una cuenta. En el iPhone podés agregarla a la pantalla de inicio desde Safari → Compartir → «Agregar a inicio».

Tus ajustes y rutinas se guardan solo en tu navegador. Para no perderlos, usá Ajustes → Datos → «Exportar copia de seguridad».

## Cómo está hecha

- Un solo archivo, [`index.html`](index.html): HTML, CSS y JavaScript, sin librerías ni compilación.
- Las imágenes de los ejercicios están en [`img/`](img/), en pares: `<id>-1.png` (inicio) y `<id>-2.png` (final).
- Para probarla en tu compu alcanza con abrir `index.html` en el navegador.

## Principios de diseño

- **Simple, básico, liviano, pero completo.** Menos es más (Mies van der Rohe). Si algo existente ya lo cubre, no se agrega.
- **El buen diseño según Dieter Rams:** útil, comprensible, discreto, honesto y con la menor cantidad de diseño posible.
- **Un sistema fijo:** escala tipográfica de razón 1,25 (12, 15, 19, 24 y 30 px), pesos 500, 600 y 700, y un solo color de acento, el naranja `#f56300`.
- **Acompaña, no compite:** el video es lo principal; la app tiene que entenderse de un vistazo.

## Cómo colaborar

Toda ayuda suma: ideas, ejercicios nuevos, correcciones de técnica, traducciones o código.

1. Abrí un [issue](../../issues) para contar la idea o el problema antes de cambiar algo grande.
2. Para proponer un cambio, hacé un fork, trabajá en una rama y abrí un pull request con una captura si cambia algo visual.
3. Cuidá los principios de arriba: cada cosa que se agrega tiene que ganarse su lugar.

## Créditos y licencias

- **Código:** licencia [MIT](LICENSE). Podés usarlo, cambiarlo y compartirlo libremente.
- **Ilustraciones de ejercicios:** Exercise data by [RepDB (repdb.co)](https://repdb.co). Están adaptadas (blanco y negro, sin sombra, recortadas) y se usan bajo la [RepDB Free Tier License](https://huggingface.co/datasets/RepDB/exercise-dataset/blob/main/LICENSE.md). **No están cubiertas por la licencia MIT:** no se pueden volver a publicar como banco de imágenes ni usarse con IA generativa. Ver [`img/LICENSE.md`](img/LICENSE.md).
- Las indicaciones de la app son informativas y no reemplazan el consejo de un profesional. Entrená bajo tu propia responsabilidad.

---

## In English

**PCAM Kettlebell Training** is a lightweight web app that guides your workout while you follow a YouTube video: it shows what comes next, your sets and reps, and times your rest. It covers kettlebell training, bodyweight (calisthenics), warm-up and stretching. The interface is in Spanish.

It is a single HTML file with no dependencies; data stays in your browser. Code is MIT-licensed; exercise illustrations are by [RepDB](https://repdb.co) under their own license (not MIT). Contributions are welcome: open an issue or a pull request.
