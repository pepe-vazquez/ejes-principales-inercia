**Castellano** · [Galego](README.gl.md) · [English](README.en.md)

# Ejes principales de inercia de una sección plana

Aplicación web interactiva para estudiar los momentos de inercia, el producto de inercia, los radios de giro y los ejes principales de secciones planas. Se ha preparado como herramienta de aprendizaje para el estudiantado de la materia **Fundamentos Físicos para la Arquitectura 1** de la Escuela Técnica Superior de Arquitectura de A Coruña (Universidade da Coruña).

**Abrir la aplicación:** https://pepe-vazquez.github.io/ejes-principales-inercia/

La aplicación son dos archivos: `index.html` y `perfiles.js`, con los datos de los perfiles laminados. No necesita instalación ni conexión a ningún servidor propio y funciona en cualquier navegador actual, en ordenador, tableta o móvil.

## Qué permite hacer

- **Construir cualquier sección con piezas:** cuadrados, rectángulos, círculos, semicírculos, cuartos de círculo y triángulos (rectángulo, isósceles y libre).
  - Las piezas pueden ser positivas o negativas (huecos).
  - Al moverlas se imantan a vértices y aristas, también inclinadas (la pieza gira para quedar paralela si está casi alineada), a los ejes y centros de gravedad de las demás piezas y al centro de gravedad del resto de la sección. Se pueden girar y acotar.
  - Cada pieza tiene un **punto fijo**, que se elige en el lienzo o en el dibujo de cotas: desde él crece al cambiar una cota, respecto a él gira y con él se coloca por coordenadas.
  - Admiten selección múltiple. Con **Alt** al arrastrar se copia la pieza o el grupo, como en Rhino.
  - **Grupos** (Ctrl+G / Ctrl+Mayús+G): las piezas agrupadas se seleccionan, mueven, giran y copian juntas, y el grupo se conserva al guardar y exportar. Con **Ctrl+Mayús+clic** se selecciona una pieza dentro del grupo, como un subobjeto en Rhino. El grupo también tiene un punto fijo, que puede ser una esquina, un punto medio, el centro, su centro de gravedad o cualquier punto del lienzo.
  - En piezas y grupos, x, y y el giro se cambian escribiendo o con la rueda del ratón, y el resultado se ve en directo.
  - **Simetría** de una pieza, de varias o de un grupo: eje vertical u horizontal por el centro de gravedad de la sección, por el de la selección o por un borde, o eje por dos puntos pinchados en el lienzo (tecla **M**). Se puede conservar el original o reflejarlo en su sitio. Las piezas sin simetría propia (triángulo rectángulo y libre, cuarto de círculo, angulares) quedan reflejadas y su producto de inercia cambia de signo.
  - Los solapes se cuentan una sola vez, y la opción «Reconstruir sin solapes» los elimina.
- **Perfiles laminados** con los valores del prontuario (NBE EA‑95): IPE, HEB, UPN, L de alas iguales, L de alas desiguales, T y tubo cuadrado, en los tamaños más habituales. Se añaden desde el último botón de la columna de piezas, como una figura más, y en el panel se elige la serie y el tamaño. Se dibujan con sus acuerdos y se pueden girar y combinar con chapas. El área y las inercias son las del prontuario (en las L de alas desiguales, I<sub>xy</sub> se calcula con la geometría del perfil). Los perfiles no admiten solapes ni huecos: si la sección no es válida, el aviso aparece en rojo y los resultados no se muestran hasta corregirla.
- **Ejemplos agrupados** en el menú «Cargar sección»: simétricas, asimétricas, con huecos y de Navidad. Incluye secciones compuestas con perfiles laminados: 2 UPN en cajón, HEB en cajón con chapas, 2 L en T y en cruz, IPE con platabanda, viga carril y cajón armado.
- **Ejes u-v:** se giran con una deslizadera, con los botones −5° y +5° o escribiendo el ángulo; el selector «Ejes: x-y | principales» lleva directamente a cada par de ejes. El origen puede estar en el centro de gravedad G o en cualquiera de las cuatro esquinas de la sección (punto O).
- **Círculo de Mohr de inercias,** con el ángulo θ de los ejes principales y los momentos de inercia máximo y mínimo.
- **Radios de giro** (i = √(I/A)) respecto a los ejes x-y, a los ejes u-v girados y a los ejes principales.
- **Tablas de cálculo** de la sección compuesta, paso a paso: centro de gravedad, momentos y radios de giro respecto a G con el teorema de Steiner, respecto a la esquina O elegida y respecto a los ejes principales (baricentrales o en O).
- **La teoría en una página:** giro de ejes, ejes principales, teorema de Steiner, reglas rápidas, radios de giro, esfuerzos que soporta la sección y tipos de flexión.
- **Guardar, exportar e importar:**
  - «Guardar» deja la sección en «Mis secciones» de este navegador.
  - «Exportar» descarga la sección actual en SVG (en milímetros, con capas de piezas, huecos, contorno y centro de gravedad) o en JSON, o una copia de seguridad de todas las secciones guardadas.
  - «Importar» abre cualquiera de esos archivos.
  - También se pueden importar secciones dibujadas en otros programas en SVG.
- **PDF del ejercicio** (Exportar → Ejercicio · PDF): genera un documento con el enunciado (figura acotada, tabla de piezas, punto O con sus ejes y lo que se pide) y los resultados de los apartados que se marquen: centro de gravedad, inercias y radios de giro respecto a G y respecto a O, y ejes principales en G y en O. Los resultados van en tablas (magnitud, fórmula, valores sustituidos y resultado), con figuras de Steiner acotadas desde la esquina inferior izquierda, dibujo de los ejes principales y círculo de Mohr. Sirve para que el alumnado compruebe un ejercicio resuelto a mano. Se genera en el propio navegador, en el idioma activo.
- **Tres idiomas:** castellano, gallego e inglés, con el selector de la cabecera (ES · GL · EN). Ver el apartado «Idiomas».
- **Modo claro y oscuro:** un botón en el pie permite cambiar de modo; la elección se recuerda en el navegador.

Los resultados deben revisarse con la documentación de la materia disponible en el campus virtual y en el equipo de Teams.

## Idiomas

- La primera vez, la aplicación se abre en el idioma del navegador (castellano, gallego o inglés; con otros idiomas, en inglés). Después recuerda el idioma elegido.
- Se puede enlazar directamente a un idioma añadiendo `?lang=es`, `?lang=gl` o `?lang=en` a la dirección. Por ejemplo: https://pepe-vazquez.github.io/ejes-principales-inercia/?lang=en
- Los números se escriben con el formato de cada idioma (coma decimal en castellano y gallego, punto decimal en inglés). Los SVG exportados en cualquier idioma se pueden importar con la aplicación en cualquier otro.

**Añadir un idioma nuevo.** Todos los textos están en el objeto `I18N`, al principio del segundo bloque `<script>` de `index.html`, con las instrucciones en un comentario:

1. Copia un bloque completo (`gl` o `en`) y pégalo debajo.
2. Cambia su clave por el código del idioma: `pt`, `fr`, `it`…
3. Traduce los valores, nunca las claves. Ajusta las claves que empiezan por `_`: nombre del idioma, configuración regional para números y fechas, separador decimal y separador de coordenadas.

El botón del idioma nuevo aparece solo en la cabecera. `{0}`, `{1}`… son huecos que se rellenan con valores, los textos escritos como función (`n=>…`) tienen plural, y si falta alguna clave se muestra en castellano.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `index.html` | La aplicación: HTML, estilos, código y textos en los tres idiomas |
| `perfiles.js` | Datos de los perfiles laminados (dimensiones, área e inercias del prontuario). Para añadir un tamaño, se copia una fila de su serie |
| `README.md` | Este documento, en castellano |
| `README.gl.md` | Este documento, en gallego |
| `README.en.md` | Este documento, en inglés |
| `LICENSE` | Licencia MIT |

## Publicar una versión nueva

1. Sustituye `index.html` y `perfiles.js` (y los README si han cambiado) por la versión nueva con **Add file → Upload files**.
2. En el mensaje del cambio, indica la versión y las novedades. Por ejemplo: `v.08 – …`.
3. Opcionalmente, crea un **Release** con la etiqueta de la versión.

GitHub Pages actualiza la página publicada en uno o dos minutos.

## Historial de versiones

| Versión | Fecha | Novedades |
|---|---|---|
| v.01 | Diciembre 2026 | Secciones predefinidas y personalizadas, giro de ejes, círculo de Mohr y teoría |
| v.02 | Diciembre 2026 | Constructor de secciones por piezas, huecos y solapes, tablas de cálculo, guardar e importar secciones en JSON y SVG, y selección múltiple |
| v.03 | Diciembre 2026 | Todo se construye con piezas; ejemplos agrupados en simétricas, asimétricas y con huecos; nuevos ejemplos asimétricos; botones Exportar e Importar; copia con Alt; encuadre con la rueda del ratón; licencia en el pie; textos de teoría revisados y nuevo apartado de esfuerzos y tipos de flexión; botones de giro de ±5°; mejoras de uso en el móvil, incluido el zoom con dos dedos; imán más preciso al encajar piezas; logotipos con fondo transparente y nuevo logotipo de la UDC; botón para cambiar entre modo claro y oscuro; tabla de momentos respecto a O; origen O en cualquiera de las cuatro esquinas; selector de ejes x-y / principales y ángulo editable; imán en aristas inclinadas; apartado de cálculo de los momentos de inercia principales; triángulo equilátero; círculo de Mohr reducido a un punto cuando I máx = I mín; ejemplos de Navidad (árbol, calcetín y muñeco de nieve) |
| v.04 | Diciembre 2026 | Aplicación en castellano, gallego e inglés, con selector de idioma y preparada para añadir otros; radios de giro en la teoría, en las tablas de cálculo y en las tarjetas de resultados; el ejemplo «Z con labios» pasa a llamarse «Perfil Z con alas rigidizadoras»; README en los tres idiomas |
| v.05 | Diciembre 2026 | PDF del ejercicio con enunciado y resultados seleccionables, figuras de Steiner con cotas desde la esquina inferior izquierda, tablas de resultados y círculo de Mohr; en la tabla de ejes principales se indica que C (I prom) es el centro del círculo de Mohr y R su radio |
| v.06 | Diciembre 2026 | Perfiles laminados IPE, HEB, UPN, L, L de alas desiguales, T y tubo cuadrado con los datos del prontuario, en un archivo aparte (`perfiles.js`); botón de perfil en la columna de piezas y cambio de serie y tamaño desde el panel; avisos de error en rojo y resultados ocultos mientras la sección no es válida; figura de la pieza más grande y con los puntos de referencia también en los perfiles; nuevos ejemplos con perfiles y chapas, y selección de ejemplos revisada; el ángulo de los ejes principales pasa a llamarse θ; zoom con la rueda del ratón en el lienzo, centrado en el cursor |
| v.07 | Diciembre 2026 | Grupos permanentes (Ctrl+G) y selección de una pieza dentro del grupo con Ctrl+Mayús+clic; imán a los ejes y centros de gravedad de las piezas y al centro de gravedad del resto de la sección, con líneas de rastreo; simetría con eje vertical u horizontal por G o por un borde, o por dos puntos; piezas reflejadas; punto fijo elegible en el lienzo para piezas y grupos, que es también el centro de giro; x, y y giro en una sola fila, alineados a la derecha, con edición en directo y rueda del ratón también en los grupos |

## Desarrollo

La aplicación se desarrolló en diciembre de 2026, con unas 14 horas de trabajo repartidas en tres días, iterando con Claude a partir de las pruebas con el propio material de clase.

## Autoría y créditos

- **Autor:** Pepe Vázquez-Rodríguez, doctor arquitecto, integrado en el Grupo de innovación educativa Diseño de Estructuras Arquitectónicas. Profesor titular del área de Estructuras Arquitectónicas de la Escuela Técnica Superior de Arquitectura, Universidade da Coruña.
- La aplicación se ha desarrollado con Claude (Anthropic) como principal desarrollador y ChatGPT como supervisor del trabajo.

## Licencia

Distribuido bajo la **licencia MIT** (ver `LICENSE`). Se permite copiar, modificar y redistribuir la aplicación libremente, siempre que se mantenga el aviso de autoría original.

Los logotipos institucionales que aparecen en la aplicación pertenecen a sus respectivos titulares y no están incluidos en esta licencia:

- Departamento de Construcciones y Estructuras Arquitectónicas, Civiles y Aeronáuticas
- Escuela Técnica Superior de Arquitectura
- Universidade da Coruña

Los valores de los perfiles laminados proceden del prontuario de la norma NBE EA‑95, *Estructuras de acero en edificación*.

El PDF incluye un subconjunto de la fuente **DejaVu Sans**, de licencia libre (Bitstream Vera / DejaVu), que permite incrustarla y redistribuirla.
