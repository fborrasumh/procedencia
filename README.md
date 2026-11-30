# ProcedencIA

Trazabilidad del uso de IA en un manuscrito académico. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/procedencia/

**Idiomas:** español (por defecto), inglés y portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- **Puntos de control sellados.** Cada versión del manuscrito (borrador humano, pre-IA, post-IA, revisión humana, versión final) se fecha automáticamente y se sella con una huella SHA-256 que incluye la huella anterior. Si una versión o su fecha cambian después, la verificación falla desde ese punto.
- **Registro de uso de IA**: herramienta, modelo, finalidad, secciones e instrucción de cada intervención.
- **Comparación de versiones** palabra a palabra (algoritmo de Myers, en el navegador y sin librerías externas).
- **Detectores por código**, sin IA: cifras, DOI, URL y citas bibliográficas (autor-año, `[n]`, `\cite{}`) presentes en la versión posterior y no en la anterior.
- **Análisis con IA (opcional)**: la IA busca contenido sustantivo nuevo entre dos versiones y cita cada hallazgo. **El código comprueba** que cada cita está en la versión posterior y no en la anterior (las que ya estaban o no aparecen se marcan) y **recalcula el veredicto** con los detectores; si no coincide con el de la IA, se muestran los dos y el motivo.
- **Dossier de procedencia** en Markdown, Word (generado en el navegador, sin red) o impresión a PDF, con política aplicable, cadena, registro, análisis, borrador de declaración de uso de IA y nota metodológica.
- Lee PDF, Word (.docx), TXT, MD y TEX. Importa las reescrituras de [AutorIA](https://github.com/fborrasumh/autoria) como punto de control.
- **Ejemplo ficticio sin clave** en los tres idiomas, en el que la IA comete dos errores a propósito y el código los detecta.

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude, elegida en el desplegable de modelos de esa clave. La clave se guarda solo en el navegador (la de OpenAI, compartida con el resto del catálogo, en `ia_openai_key`). La IA solo analiza diferencias entre versiones: nunca escribe ni modifica el texto.

## Privacidad

Versiones, registro, análisis y proyecto se guardan en IndexedDB, en este navegador. Solo al pulsar «Analizar contenido nuevo con IA» salen las dos versiones comparadas hacia el proveedor elegido, con correos, DNI/NIE y teléfonos enmascarados, y antes del primer envío de la sesión se muestra una muestra de lo que sale y se pide confirmación. El proyecto exportado (JSON) nunca incluye la clave.

## Límites

- **La cadena no es una prueba ante terceros por sí sola**: detecta cambios en un proyecto ya sellado, pero quien tenga el fichero puede recalcularla entera. Para que sea comprobable, envía la huella final (botón «Copiar la huella final») a coautores o a la editorial, o guárdala en un commit, en el momento de sellar.
- Las fechas las pone el reloj del ordenador: no es un sellado de tiempo certificado.
- Los detectores dan falsos positivos (números de sección o de página) y no reconocen todos los estilos de cita.
- El análisis con IA es orientativo; el código solo verifica sus citas, no su juicio. Textos de más de 90 000 caracteres se envían recortados (se avisa).
- No sustituye al historial de versiones del editor original (Overleaf, Google Docs, Git), que conviene conservar y enlazar.
- Es una herramienta de documentación, no de ocultación: no modifica el texto ni permite fechar versiones a mano.

## Compatibilidad con la versión 1

Los proyectos exportados con la versión 1 se importan tal cual y su cadena se sigue verificando (mismo formato de huella). Lo que la versión 1 guardó en el navegador se recupera automáticamente.

## Desarrollo

`src/` (pantallas, datos, núcleo y diccionarios) + `forja/` (módulos comunes) → `python3 build.py` monta `index.html`.
Pruebas: `node tests/nucleo_test.js` (lógica pura), `node tests/claves_i18n.js` (traducciones) y `NODE_MODULES=… python3 tests/smoke_test.py` (interfaz con IA simulada, Playwright).

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche) · ORCID [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Cómo citar

Borrás Rocher, F. (2026). *ProcedencIA* (v2.0.0) [Software]. https://doi.org/10.5281/zenodo.22825339

## Licencia

MIT. Véase [LICENSE](LICENSE).
