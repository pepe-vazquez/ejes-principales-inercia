[Castellano](README.md) · **Galego** · [English](README.en.md)

# Eixos principais de inercia dunha sección plana

Aplicación web interactiva para estudar os momentos de inercia, o produto de inercia, os raios de xiro e os eixos principais de seccións planas. Preparouse como ferramenta de aprendizaxe para o estudantado da materia **Fundamentos Físicos para a Arquitectura 1** da Escola Técnica Superior de Arquitectura da Coruña (Universidade da Coruña).

**Abrir a aplicación:** https://pepe-vazquez.github.io/ejes-principales-inercia/?lang=gl

É un único arquivo HTML. Non precisa instalación nin conexión a ningún servidor propio e funciona en calquera navegador actual, en ordenador, tableta ou móbil.

## Que permite facer

- **Construír calquera sección con pezas:** cadrados, rectángulos, círculos, semicírculos, cuartos de círculo e triángulos (rectángulo, isóscele e libre).
  - As pezas poden ser positivas ou negativas (ocos).
  - Ao movelas imántanse a vértices e arestas, tamén inclinadas (a peza xira para quedar paralela se está case aliñada), e pódense xirar e acotar.
  - Admiten selección múltiple. Con **Alt** ao arrastrar cópiase a peza ou o grupo, como en Rhino.
  - Os solapamentos cóntanse unha soa vez, e a opción «Reconstruír sen solapamentos» elimínaos.
- **Exemplos agrupados** no menú «Cargar sección»: simétricas, asimétricas, con ocos e de Nadal.
- **Eixos u-v:** xíranse cunha esvaradía, cos botóns −5° e +5° ou escribindo o ángulo; o selector «Eixos: x-y | principais» leva directamente a cada par de eixos. A orixe pode estar no centro de gravidade G ou en calquera das catro esquinas da sección (punto O).
- **Círculo de Mohr de inercias,** co ángulo θp dos eixos principais e os momentos de inercia máximo e mínimo.
- **Raios de xiro** (i = √(I/A)) respecto aos eixos x-y, aos eixos u-v xirados e aos eixos principais.
- **Táboas de cálculo** da sección composta, paso a paso: centro de gravidade, momentos e raios de xiro respecto a G co teorema de Steiner, respecto á esquina O elixida e respecto aos eixos principais (baricentrais ou en O).
- **A teoría nunha páxina:** xiro de eixos, eixos principais, teorema de Steiner, regras rápidas, raios de xiro, esforzos que soporta a sección e tipos de flexión.
- **Gardar, exportar e importar:**
  - «Gardar» deixa a sección en «As miñas seccións» deste navegador.
  - «Exportar» descarga a sección actual en SVG (en milímetros, con capas de pezas, ocos, contorno e centro de gravidade) ou en JSON, ou unha copia de seguranza de todas as seccións gardadas.
  - «Importar» abre calquera deses arquivos.
  - Tamén se poden importar seccións debuxadas noutros programas en SVG.
- **PDF do exercicio** (Exportar → Exercicio · PDF): xera un documento co enunciado (figura acotada, táboa de pezas, punto O cos seus eixos e o que se pide) e os resultados dos apartados que se marquen: centro de gravidade, inercias e raios de xiro respecto a G e respecto a O, e eixos principais en G e en O. Os resultados van en táboas (magnitude, fórmula, valores substituídos e resultado), con figuras de Steiner acotadas desde a esquina inferior esquerda, debuxo dos eixos principais e círculo de Mohr. Serve para que o estudantado comprobe un exercicio resolto a man. Xérase no propio navegador, no idioma activo.
- **Tres idiomas:** castelán, galego e inglés, co selector da cabeceira (ES · GL · EN). Ver o apartado «Idiomas».
- **Modo claro e escuro:** un botón no pé permite cambiar de modo; a elección lémbrase no navegador.

Os resultados deben revisarse coa documentación da materia dispoñible no campus virtual e no equipo de Teams.

## Idiomas

- A primeira vez, a aplicación ábrese no idioma do navegador (castelán, galego ou inglés; con outros idiomas, en inglés). Despois lembra o idioma elixido.
- Pódese ligar directamente a un idioma engadindo `?lang=es`, `?lang=gl` ou `?lang=en` ao enderezo.
- Os números escríbense co formato de cada idioma (coma decimal en castelán e galego, punto decimal en inglés). Os SVG exportados en calquera idioma pódense importar coa aplicación en calquera outro.

**Engadir un idioma novo.** Todos os textos están no obxecto `I18N`, ao principio do segundo bloque `<script>` de `index.html`, coas instrucións nun comentario:

1. Copia un bloque completo (`gl` ou `en`) e pégao debaixo.
2. Cambia a súa clave polo código do idioma: `pt`, `fr`, `it`…
3. Traduce os valores, nunca as claves. Axusta as claves que comezan por `_`: nome do idioma, configuración rexional para números e datas, separador decimal e separador de coordenadas.

O botón do idioma novo aparece só na cabeceira. `{0}`, `{1}`… son ocos que se enchen con valores, os textos escritos como función (`n=>…`) teñen plural, e se falta algunha clave amósase en castelán.

## Estrutura do repositorio

| Arquivo | Contido |
|---|---|
| `index.html` | A aplicación completa: HTML, estilos, código e textos nos tres idiomas, nun só arquivo |
| `README.md` | Este documento, en castelán |
| `README.gl.md` | Este documento, en galego |
| `README.en.md` | Este documento, en inglés |
| `LICENSE` | Licenza MIT |

## Publicar unha versión nova

1. Substitúe `index.html` (e os README se cambiaron) pola versión nova con **Add file → Upload files**.
2. Na mensaxe do cambio, indica a versión e as novidades. Por exemplo: `v.06 – …`.
3. Opcionalmente, crea un **Release** coa etiqueta da versión.

GitHub Pages actualiza a páxina publicada nun ou dous minutos.

## Historial de versións

| Versión | Data | Novidades |
|---|---|---|
| v.01 | Decembro 2026 | Seccións predefinidas e personalizadas, xiro de eixos, círculo de Mohr e teoría |
| v.02 | Decembro 2026 | Construtor de seccións por pezas, ocos e solapamentos, táboas de cálculo, gardar e importar seccións en JSON e SVG, e selección múltiple |
| v.03 | Decembro 2026 | Todo se constrúe con pezas; exemplos agrupados en simétricas, asimétricas e con ocos; novos exemplos asimétricos; botóns Exportar e Importar; copia con Alt; encadre coa roda do rato; licenza no pé; textos de teoría revisados e novo apartado de esforzos e tipos de flexión; botóns de xiro de ±5°; melloras de uso no móbil, incluído o zoom con dous dedos; imán máis preciso ao encaixar pezas; logotipos con fondo transparente e novo logotipo da UDC; botón para cambiar entre modo claro e escuro; táboa de momentos respecto a O; orixe O en calquera das catro esquinas; selector de eixos x-y / principais e ángulo editable; imán en arestas inclinadas; apartado de cálculo dos momentos de inercia principais; triángulo equilátero; círculo de Mohr reducido a un punto cando I máx = I mín; exemplos de Nadal (árbore, calcetín e boneco de neve) |
| v.04 | Decembro 2026 | Aplicación en castelán, galego e inglés, con selector de idioma e preparada para engadir outros; raios de xiro na teoría, nas táboas de cálculo e nas tarxetas de resultados; o exemplo «Z con beizos» pasa a chamarse «Perfil Z con ás rixidizadoras»; README nos tres idiomas |
| v.05 | Decembro 2026 | PDF do exercicio con enunciado e resultados seleccionables, figuras de Steiner con cotas desde a esquina inferior esquerda, táboas de resultados e círculo de Mohr; na táboa de eixos principais indícase que C (I prom) é o centro do círculo de Mohr e R o seu raio |

## Desenvolvemento

A aplicación desenvolveuse en decembro de 2026, con unhas 10 horas de traballo repartidas en dous días e medio, iterando con Claude a partir das probas co propio material de clase.

## Autoría e créditos

- **Autor:** Pepe Vázquez-Rodríguez, doutor arquitecto, integrado no Grupo de innovación educativa Deseño de Estruturas Arquitectónicas. Profesor titular da área de Estruturas Arquitectónicas da Escola Técnica Superior de Arquitectura, Universidade da Coruña.
- A aplicación desenvolveuse coa axuda de Claude (Anthropic) como ferramenta de aprendizaxe.

## Licenza

Distribuído baixo a **licenza MIT** (ver `LICENSE`). Permítese copiar, modificar e redistribuír a aplicación libremente, sempre que se manteña o aviso de autoría orixinal.

Os logotipos institucionais que aparecen na aplicación pertencen aos seus respectivos titulares e non están incluídos nesta licenza:

- Departamento de Construcións e Estruturas Arquitectónicas, Civís e Aeronáuticas
- Escola Técnica Superior de Arquitectura
- Universidade da Coruña

O PDF inclúe un subconxunto da fonte **DejaVu Sans**, de licenza libre (Bitstream Vera / DejaVu), que permite incrustala e redistribuíla.
