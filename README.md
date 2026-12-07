# Ejes principales de inercia de una sección plana

Aplicación web interactiva para estudiar los momentos de inercia, el producto de inercia y los ejes principales de secciones planas. Se preparó para el alumnado del grupo A de la asignatura **Fundamentos Físicos para Arquitectura 1** de la Escuela Técnica Superior de Arquitectura de A Coruña (Universidade da Coruña).

**Abrir la aplicación:** https://pepe-vazquez.github.io/ejes-principales-inercia/

Es un único archivo HTML. No necesita instalación ni conexión a ningún servidor propio y funciona en cualquier navegador actual, en ordenador, tableta o móvil.

## Qué permite hacer

- **Secciones predefinidas:** rectángulo, doble T, T, U, L de alas iguales y desiguales, y Z. También admite una sección personalizada definida por las coordenadas de los vértices de su contorno.
- **Construir con piezas:** cualquier sección se compone a partir de cuadrados, rectángulos, círculos, semicírculos, cuartos de círculo y triángulos (rectángulo, isósceles y libre).
  - Las piezas pueden ser positivas o negativas (huecos).
  - Al moverlas se imantan a vértices y aristas, y se pueden girar y acotar.
  - Admiten selección múltiple, para mover y girar varias a la vez.
  - Los solapes se cuentan una sola vez, y la opción de reconstruir sin solapes los elimina.
- **Ejes u-v:** se giran con una deslizadera, con el origen en el centro de gravedad G o en la esquina inferior izquierda O.
- **Círculo de Mohr de inercias,** con el ángulo θp de los ejes principales y los momentos de inercia máximo y mínimo.
- **Tablas de cálculo** de la sección compuesta, paso a paso: centro de gravedad y teorema de Steiner.
- **Guardar e intercambiar secciones:** se guardan en el navegador y se exportan e importan en JSON. La sección también se exporta e importa en SVG, con las capas PIEZAS, HUECOS, CONTORNO y CDG, en milímetros.

Los resultados deben revisarse con la documentación de la asignatura disponible en el campus virtual y en el equipo de Teams de la materia.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `index.html` | La aplicación completa: HTML, estilos y código en un solo archivo |
| `README.md` | Este documento |
| `LICENSE` | Licencia MIT |

## Publicar una versión nueva

1. Sustituye `index.html` por la versión nueva con **Add file → Upload files**.
2. En el mensaje del cambio, indica la versión y las novedades. Por ejemplo: `v.03 – selección múltiple`.
3. Opcionalmente, crea un **Release** con la etiqueta de la versión (`v.03`).

GitHub Pages actualiza la página publicada en uno o dos minutos.

## Historial de versiones

| Versión | Fecha | Novedades |
|---|---|---|
| v.01 | Diciembre 2026 | Secciones predefinidas y personalizadas, giro de ejes, círculo de Mohr y teoría |
| v.02 | Diciembre 2026 | Constructor de secciones por piezas, huecos y solapes, tablas de cálculo, guardar e importar secciones en JSON y SVG, y selección múltiple |

## Autoría y créditos

- **Autor:** Pepe Vázquez-Rodríguez, del Grupo de innovación educativa Diseño de Estructuras Arquitectónicas, Escuela Técnica Superior de Arquitectura, Universidade da Coruña.
- El código se ha desarrollado con la ayuda de Claude (Anthropic).

## Licencia

Distribuido bajo la **licencia MIT** (ver `LICENSE`). Se permite copiar, modificar y redistribuir la aplicación libremente, siempre que se mantenga el aviso de autoría original.

Los logotipos institucionales que aparecen en la aplicación pertenecen a sus respectivos titulares y no están incluidos en esta licencia:

- Departamento de Construcciones y Estructuras Arquitectónicas, Civiles y Aeronáuticas
- Escuela Técnica Superior de Arquitectura
- Universidade da Coruña
- Fab Academy
