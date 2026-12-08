# Ejes principales de inercia de una sección plana

Aplicación web interactiva para estudiar los momentos de inercia, el producto de inercia y los ejes principales de secciones planas. Se ha preparado como herramienta de aprendizaje para el estudiantado de la materia **Fundamentos Físicos para la Arquitectura 1** de la Escuela Técnica Superior de Arquitectura de A Coruña (Universidade da Coruña).

**Abrir la aplicación:** https://pepe-vazquez.github.io/ejes-principales-inercia/

Es un único archivo HTML. No necesita instalación ni conexión a ningún servidor propio y funciona en cualquier navegador actual, en ordenador, tableta o móvil.

## Qué permite hacer

- **Construir cualquier sección con piezas:** cuadrados, rectángulos, círculos, semicírculos, cuartos de círculo y triángulos (rectángulo, isósceles y libre).
  - Las piezas pueden ser positivas o negativas (huecos).
  - Al moverlas se imantan a vértices y aristas, también inclinadas (la pieza gira para quedar paralela si está casi alineada), y se pueden girar y acotar.
  - Admiten selección múltiple. Con **Alt** al arrastrar se copia la pieza o el grupo, como en Rhino.
  - Los solapes se cuentan una sola vez, y la opción «Reconstruir sin solapes» los elimina.
- **Ejemplos agrupados** en el menú «Cargar sección»: simétricas, asimétricas, con huecos y de Navidad.
- **Ejes u-v:** se giran con una deslizadera, con los botones −5° y +5° o escribiendo el ángulo; el selector «Ejes: x-y | principales» lleva directamente a cada par de ejes. El origen puede estar en el centro de gravedad G o en cualquiera de las cuatro esquinas de la sección (punto O).
- **Círculo de Mohr de inercias,** con el ángulo θp de los ejes principales y los momentos de inercia máximo y mínimo.
- **Tablas de cálculo** de la sección compuesta, paso a paso: centro de gravedad, momentos respecto a G con el teorema de Steiner, momentos respecto a la esquina O elegida y cálculo de los momentos de inercia principales (baricentrales o respecto a O).
- **La teoría en una página:** giro de ejes, ejes principales, teorema de Steiner, reglas rápidas, esfuerzos que soporta la sección y tipos de flexión.
- **Guardar, exportar e importar:**
  - «Guardar» deja la sección en «Mis secciones» de este navegador.
  - «Exportar» descarga la sección actual en SVG (en milímetros, con las capas PIEZAS, HUECOS, CONTORNO y CDG) o en JSON, o una copia de seguridad de todas las secciones guardadas.
  - «Importar» abre cualquiera de esos archivos.
  - También se pueden importar secciones dibujadas en otros programas en SVG.

- **Modo claro y oscuro:** un botón en el pie permite cambiar de modo; la elección se recuerda en el navegador.

Los resultados deben revisarse con la documentación de la materia disponible en el campus virtual y en el equipo de Teams.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `index.html` | La aplicación completa: HTML, estilos y código en un solo archivo |
| `README.md` | Este documento |
| `LICENSE` | Licencia MIT |

## Publicar una versión nueva

1. Sustituye `index.html` por la versión nueva con **Add file → Upload files**.
2. En el mensaje del cambio, indica la versión y las novedades. Por ejemplo: `v.04 – …`.
3. Opcionalmente, crea un **Release** con la etiqueta de la versión.

GitHub Pages actualiza la página publicada en uno o dos minutos.

## Historial de versiones

| Versión | Fecha | Novedades |
|---|---|---|
| v.01 | Diciembre 2026 | Secciones predefinidas y personalizadas, giro de ejes, círculo de Mohr y teoría |
| v.02 | Diciembre 2026 | Constructor de secciones por piezas, huecos y solapes, tablas de cálculo, guardar e importar secciones en JSON y SVG, y selección múltiple |
| v.03 | Diciembre 2026 | Todo se construye con piezas; ejemplos agrupados en simétricas, asimétricas y con huecos; nuevos ejemplos asimétricos; botones Exportar e Importar; copia con Alt; encuadre con la rueda del ratón; licencia en el pie; textos de teoría revisados y nuevo apartado de esfuerzos y tipos de flexión; botones de giro de ±5°; mejoras de uso en el móvil, incluido el zoom con dos dedos; imán más preciso al encajar piezas; logotipos con fondo transparente y nuevo logotipo de la UDC; botón para cambiar entre modo claro y oscuro; tabla de momentos respecto a O; origen O en cualquiera de las cuatro esquinas; selector de ejes x-y / principales y ángulo editable; imán en aristas inclinadas; apartado de cálculo de los momentos de inercia principales; triángulo equilátero; círculo de Mohr reducido a un punto cuando I máx = I mín; ejemplos de Navidad (árbol, calcetín y muñeco de nieve) |

## Desarrollo

La aplicación se desarrolló en diciembre de 2026, con unas 10 horas de trabajo repartidas en dos días y medio, iterando con Claude a partir de las pruebas con el propio material de clase.

## Autoría y créditos

- **Autor:** Pepe Vázquez-Rodríguez, doctor arquitecto, integrado en el Grupo de innovación educativa Diseño de Estructuras Arquitectónicas. Profesor titular del área de Estructuras Arquitectónicas de la Escuela Técnica Superior de Arquitectura, Universidade da Coruña.
- La aplicación se ha desarrollado con la ayuda de Claude (Anthropic) como herramienta de aprendizaje.

## Licencia

Distribuido bajo la **licencia MIT** (ver `LICENSE`). Se permite copiar, modificar y redistribuir la aplicación libremente, siempre que se mantenga el aviso de autoría original.

Los logotipos institucionales que aparecen en la aplicación pertenecen a sus respectivos titulares y no están incluidos en esta licencia:

- Departamento de Construcciones y Estructuras Arquitectónicas, Civiles y Aeronáuticas
- Escuela Técnica Superior de Arquitectura
- Universidade da Coruña
