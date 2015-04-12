# Introducción

El [curso de LaTeX](https://github.com/guanucoluis/latex-course) fue escrita originalmente por [John Lees-Miller](https://github.com/jdleesmiller) y permite introducir la edición de documentos en alta calidad utilizando la herramienta LaTeX. 

Las posibilidades que permite el lenguaje son tantas que sería imposible realizar un curso que incluyan todas los paquetes y comandos existentes. Solo considerando los números que publica el sitio [CTAN](https://www.ctan.org/) se cuentan con casi 5000 paquetes contribuidos por más de 2000 desarrolladores. CTAN (Comprehensive TeX Archive Network) es el sitio web de referencia para en encontrar material y software LaTeX. Además estos números no consideran los paquetes aportados por la comunidad que no se encuentran en la base de CTAN. Varios paquetes muy útiles se pueden encontrar en [GitHub](https://github.com/).

En este curso solo se intenta introducir al lenguaje LaTeX. Mostrando la estructura básica de un documento hasta la inclusión de paquetes muy útiles a la hora de generar documentos científicos orientado al área de la ingeniería.

# Herramientas informáticas utilizadas en el curso

Los software que se utilizarán son varios pero aquí se hace una distinción. En una primera etapa se hará uso de una plataforma virtual que nos permitirá realizar proyectos LaTeX en las nubes. La etapa final, que es la más importante, es la compilación en forma local. Es decir, la utilización de comandos para generar nuestro documento final escrito en LaTeX. La finalidad de la separación en estas dos etapas es que el usuario se libere del proceso de compilación y concentrarse en escribir sus primeros comandos en LaTeX. Una vez que haya manejado los comandos básicos podrá introducirse en la compilación local en sus computadoras. Esto lo integrará a medida que vaya avanzando en el curso.

## Plataforma virtual [Overleaf](https://www.overleaf.com/)

La plataforma Overleaf permite realizar la edición de códigos LaTeX y observar automáticamente la salida de los mismos. El concepto "en las nubes" hace referencia a que la herramienta se encuentra en un servidor y nosotros haremos uso de ellas a través de un interfaz, en este caso un navegador web. En esta etapa se requerirá que cada participante del curso gestione una cuenta en Overleaf. Para crear una cuenta haga click [aquí](https://www.overleaf.com/signup).

## Software libre para generar documentos en LaTeX

El curso, al igual que toda su documentación, está pensado para ser distribuida en forma libre. Por lo que sería contradictorio que las herramientas informáticas utilizadas no lo sean. 

LaTeX se encuentra licenciado con la [Licencia Pública del Proyecto LaTeX (LPPL)](http://www.latex-project.org/lppl/). Si bien esta licencia presenta algunas incompatibilidades con la [Licencia Pública General (GPL)](https://www.gnu.org/copyleft/gpl.html), se la considera una licencia que otorga permisos al usuario y se la considera software libre por la comunidad. Para un análisis de las incompatibilidades de la licencia LPPL con la GPL vea el este [link](https://www.gnu.org/philosophy/license-list.html).

Un requerimiento que se plantea al comienzo del curso es la utilización de un sistema operativo [GNU/Linux](http://es.wikipedia.org/?title=GNU/Linux). Se optó por utilizar el sistema operativo [Ubuntu 14.04](http://releases.ubuntu.com/14.04/). Sobre este sistema se deberán instalar algunos paquetes para que podamos compilar nuestros documentos LaTeX.
Si no tienes conocimiento del manejo los sistemas operativos GNU/Linux. ¡No te preocupes! La idea es poder introducirte en estos sistemas. La elección del sistema operativo no fue una cuestión trivial, pues así como LaTeX, muchos otros software son fáciles de integrar con la forma en que trabaja los sistemas operativos libres. A medida que avancemos en el curso, te darás cuenta de lo fácil que es manejar archivos y controlar el flujo de programación. 
Los principales paquetes que vamos a instalar en esta primera etapa introductoria, son los siguientes:
- emacs                  
- auctex                                  
- aspell                         
- aspell-en              
- aspell-es             
- texlive-full
- kicad      
- terminator 
- guake      
- lyx        
- gimp       
- inkscape   
- texmaker
- texstudio     
- texworks                
- openssh-server
- openssh-client

En el caso de que nunca haya instalado un paquete en GNU/Linux, a continuación se darán un pequeño instructivo para realizar la instalación a través de consola.

1. Primero debe abrir un terminal, para esto utilice el lanzador de programas. Se accede a el lanzador utilizando la combinación de teclas ALT+F2.

1. Escriba sobre la ventana que se abrió: gnome-terminal, luego ENTER.

1. Se abrirá un terminal del sistema operativo, sobre este se lanzará el comando para la instalación de los paquetes anteriormente listados. Para evitar equivocaciones, copie el comando de abajo:
```bash
sudo apt-get install emacs auctex aspell aspell-en aspell-es texlive-full kicad terminator guake lyx gimp inkscape texmaker
```
Tenga en cuenta que este proceso de instalación requerirá permisos de administrador.

# Documentos y Materiales Bibliográficos

En la primera etapa del curso se utilizarán diapositivas a las que pueda acceder libremente desde el repositorio del proyecto [latex-course](https://github.com/guanucoluis/latex-course#latex-course). ¡Obviamente que puede ir pegándole un vistazo! 


1. [Conceptos Básicos](http://guanucoluis.github.io/latex-course/es/part1.pdf): ideas, sintaxis, ecuaciones, entornos, paquetes.

1. [Documentos Estructurados y Más](http://guanucoluis.github.io/latex-course/es/part2.pdf): títulos, secciones, referencias cruzadas, figuras, tablas, bibliografías.

1. [No Solo Documentos de Texto: Presentaciones y Más](http://guanucoluis.github.io/latex-course/es/part3.pdf): recapitulación (ejercicios), presentaciones con beamer, dibujos con tikz.

Pero esto no es todo, existen muchas excelentes bibliografías a la que se puede consultar y todas ellas son de libre acceso.

## Libros

Dos libros que pueden descargarse en forma libre son:
- "Edición de Textos Científicos con LATEX. Composición, Gráficos, Inkscape y Presentaciones Beamer" de Alexander Borbon A. and Walter Mora F.. Este puede descargarse de este [link](http://www.tec-digital.itcr.ac.cr/revistamatematica/Libros/LATEX/LaTeX_2013.pdf).

- "La introducción no-tan-corta a LATEX2ε" por por Tobias Oetiker Hubert Partl, Irene Hyna y Elisabeth Schlegl. La descarga de este libro es desde el siguiente [link](http://mirrors.ctan.org/info/lshort/spanish/lshort-a4.pdf).

- "Wikibooks LaTeX" http://en.wikibooks.org/wiki/LaTeX

Existen muchísimos libros más tanto en español como en inglés. Pero se decidió dejar estos dos como referencias básicas. Se espera que al tomar el curso puedan descubrir más bibliografía y hacer un aporte tanto para sus compañeros como para mejorar el curso.

## Soporte de la Comunidad

Existen muchas páginas donde se da soporte para consultas referentes a LaTeX. Las más interesantes son:
- http://tex.stackexchange.com/
- http://stackoverflow.com/tags/latex/info

# Editores para LaTeX y otras yerbas

Es importante encontrar un buen editor de texto