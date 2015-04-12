# Introducción

El [curso de LaTeX](https://github.com/guanucoluis/latex-course) fue escrita originalmente por [John Lees-Miller](https://github.com/jdleesmiller) y permite introducir a la edición de documentos en alta calidad utilizando la herramienta LaTeX. 

Las posibilidades que permite el lenguaje son tantas que sería imposible realizar un curso que incluya todas los paquetes y comandos existentes. Solo considerando los números que publica el sitio [CTAN](https://www.ctan.org/) se cuentan con casi 5000 paquetes contribuidos por más de 2000 desarrolladores. CTAN (Comprehensive TeX Archive Network) es el sitio web de referencia para encontrar material y software LaTeX. Además estos números no consideran los paquetes aportados por la comunidad que no se encuentran en la base de CTAN. Varios paquetes muy útiles se pueden encontrar en [GitHub](https://github.com/).

En este curso solo se intenta introducir al lenguaje LaTeX mostrando la estructura básica de un documento hasta la inclusión de paquetes muy útiles a la hora de generar documentos científicos orientado al área de la ingeniería.

# Herramientas informáticas utilizadas en el curso

Los software que se utilizarán son varios pero aquí se hace una distinción. En una primera etapa se hará uso de una plataforma virtual que nos permitirá realizar proyectos LaTeX en las nubes. La segunda etapa, que es la más importante, es la compilación en forma local. 

La finalidad de la separación en estas dos etapas es que el usuario se libere del proceso de compilación y concentrarse en escribir sus primeros comandos en LaTeX. Una vez que haya manejado los comandos básicos podrá introducirse en la compilación local en sus computadoras. Esto lo integrará a medida que vaya avanzando en el curso.

## Plataforma virtual [Overleaf](https://www.overleaf.com/)

La plataforma Overleaf permite realizar la edición de códigos LaTeX y observar automáticamente la salida de los mismos. El concepto "en las nubes" hace referencia a que la herramienta se encuentra en un servidor y nosotros haremos uso de ellas a través de un interfaz, en este caso un navegador web. En esta etapa se requerirá que cada participante del curso gestione una cuenta en Overleaf. Para crear una cuenta haga click [aquí](https://www.overleaf.com/signup).

## Software libre para generar documentos en LaTeX

El curso, al igual que toda su documentación, está pensado para ser distribuida en forma libre. Por lo que sería contradictorio que las herramientas informáticas utilizadas no lo sean. 

La [Licencia Pública del Proyecto LaTeX (LPPL)](http://www.latex-project.org/lppl/) presenta algunas incompatibilidades con la [Licencia Pública General (GPL)](https://www.gnu.org/copyleft/gpl.html). Pero se la considera una licencia que otorga permisos (libertad) al usuario y es por eso que se la categoriza como software libre. Desde la [Fundación para el Software Libre](https://www.fsf.org/es) se realizó un análisis de las incompatibilidades de la licencia LPPL con la GPL. Para ver más información visite este [link](https://www.gnu.org/philosophy/license-list.html).

Un requerimiento que se plantea al comienzo del curso es la utilización de un sistema operativo [GNU/Linux](http://es.wikipedia.org/?title=GNU/Linux). Se optó por utilizar el sistema operativo [Ubuntu 14.04](http://releases.ubuntu.com/14.04/). Sobre este sistema se deberán instalar algunos paquetes para que podamos compilar nuestros documentos LaTeX.
Si no tienes conocimiento del manejo los sistemas operativos GNU/Linux. ¡No te preocupes! La idea es poder introducirte en estos sistemas. La elección del sistema operativo no fue una cuestión trivial, pues así como LaTeX, muchos otros software son fáciles de integrar con la forma en que trabaja estos sistemas operativos. A medida que avancemos en el curso te darás cuenta; por ejemplo:lo fácil que es manejar archivos y controlar el flujo de programación en un terminal. 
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

En el caso de que nunca haya instalado un paquete en GNU/Linux, a continuación se da un pequeño instructivo para realizar la instalación a través de consola en el sistema operativo Ubuntu.

1. Primero debe abrir un terminal. Una forma sería utilizando el lanzador de programas de Ubuntu. Se accede a el lanzador utilizando la combinación de teclas ALT+F2.

1. Escriba sobre la ventana que se abrió: `gnome-terminal`, luego ENTER.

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
- "Edición de Textos Científicos con LATEX. Composición, Gráficos, Inkscape y Presentaciones Beamer" de Alexander Borbon A. and Walter Mora F.. Este puede descargarse de [aquí](http://www.tec-digital.itcr.ac.cr/revistamatematica/Libros/LATEX/LaTeX_2013.pdf).

- "La introducción no-tan-corta a LATEX2ε" por por Tobias Oetiker Hubert Partl, Irene Hyna y Elisabeth Schlegl. La descarga de este libro es desde el siguiente [link](http://mirrors.ctan.org/info/lshort/spanish/lshort-a4.pdf).

Existen muchísimos libros más tanto en español como en inglés. Pero se decidió dejar estos dos como referencias básicas. Se espera que al tomar el curso puedan descubrir más bibliografía y hacer un aporte tanto para sus compañeros como para mejorar el curso.

- "WIKIBOOKS LaTeX" http://en.wikibooks.org/wiki/LaTeX

La WIKIBOOKS de LaTeX no clasifica como libro pero el contenido y la forma en que está diseñada hace que sea una excelente referencia bibliográfica. 

## Soporte de la Comunidad

Existen muchas páginas donde se da soporte para consultas referentes a LaTeX. Las más interesantes son:
- http://tex.stackexchange.com/
- http://stackoverflow.com/tags/latex/info

# Editores para LaTeX y otras yerbas

## Editores de Texto
La necesidad de un editor a la hora de programar siempre es una cuestión importante. Por ejemplo, hay usuarios que se acostumbran a un editor de texto tradicional como el LibreOffice o Microsoft Word que luego le es difícil adaptarse a otro. En el curso se verán varios editores pero el consejo es "trate de utilizar la herramienta informática más cómoda y ofrezca prestaciones a fines de facilitarle la programación/redacción".

En LaTeX, al ser un lenguaje de programación, existen varios editores que ofrecen una gran variedad de funcionalidades. Las opciones, en esta introducción al lenguaje, son:
- [Emacs + AucTeX](http://emacswiki.org/emacs/AUCTeX)
- [TexMaker](http://www.xm1math.net/texmaker/)
- [TexStudio](http://texstudio.sourceforge.net/)     
- [TexWorks](https://sourceforge.net/projects/texworks.mirror/)

La que se recomienza es la utilización del editor [Emacs](https://www.gnu.org/software/emacs/) con el paquete [AucTeX](https://www.gnu.org/software/auctex/). La preferencia por Emacs se debe al potencial que tiene este editor de texto para integrar con otros lenguajes de programación. Además de la variedad de combinaciones de teclas que caracteriza a este editor. Para una introducción a Emacs vea el siguiente [PDF](http://es.tldp.org/Tutoriales/doc-tutorial-emacs/intro_emacs.pdf).

Como se dijo anteriormente, Emacs presenta una gran cantidad de comandos que son útiles a la hora de programar. La mayoría de estos comandos se los puede ver en la siguiente [carta de referencias de Emacs](https://www.gnu.org/software/emacs/refcards/pdf/refcard.pdf). Y también se dispone de una [carta de referencias para AucTeX](ftp://ftp.gnu.org/gnu/auctex/11.86-extra/tex-ref.pdf).

## Editores de Imágenes
LaTeX nos permite obtener documentos de alta calidad. Entonces, no podría ser menos la edición de las imágenes que en nuestros documentos vayan a ser incluidas. 

En la mayoría de las veces que se quiere incluir una imagen en nuestros documentos la primera opción nunca es hacerla por nuestra cuenta. Es decir, se piensa en capturar la imagen que vemos y luego, sin procesamiento, incrustarlo en nuestro editor de texto. Lo que se tratará en este curso es ver la forma más elegante de salvar esta situación. 

Aquí se hablará sobre los [gráficos vectoriales](http://es.wikipedia.org/wiki/Gr%C3%A1fico_vectorial). Este concepto hace referencia a que el gráfico se encuentra formado por vectores y figuras geométrica. Es decir, tenemos la posibilidad de reproducir estas figuras en forma sencilla con la información que ellas disponen. Esto es muy diferente al tratado de imágenes PNG, BMP o JPG que son formatos comprimidos, compuestos de arreglos de puntos que tienen una limitación en su nitidez y así también relacionado a su tamaño (peso del archivo).

La herramienta para la edición de imágenes vectoriales que se utilizará es [Inkscape](https://inkscape.org/es/). Existe material bibliográfico para el manejo de la herramienta que puede ser obtenidos desde el siguiente [link](https://inkscape.org/es/aprende/libros/).

