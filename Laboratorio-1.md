

# Introducción al diseño digital con HDL y herramientas EDA de síntesis

Este laboratorio consta de un cuestionario previo y 5 ejercicios.

# Cuestionario Previo
  ## Preguntas
1. Investigue las características de las familias TTL bajo las series 74∗xx en particular las
diferencias entre las variantes ∗ ∈ {L, LS y HC}.
2. Investigue las características de la familia CMOS 4000.
3. Investigue qué cuidados deben tenerse al manipular las tecnologías CMOS.
4. Investigue el significado de los parámetros V<sub>IL</sub>, V<sub>IH</sub>, V<sub>OL</sub>, V<sub>OH</sub>, I<sub>IK</sub>, I<sub>OK</sub>
5. Investigue qué son los tiempos de propagación t<sub>PD</sub>, t<sub>PLH</sub> y t<sub>PHL</sub> y los tiempos de transición t<sub>t</sub>, t<sub>r</sub> y t<sub>f</sub> .
6. Investigue qué significa el término fan-out y cuáles valores típicos se encuentran en las familias TTL y CMOS.
7. Para cada una de las variantes TTL y CMOS especifique en una tabla:
   -  Rango de tensión eléctrica de alimentación VCC o VDD, VSS.
   -  Rango de tensiones de entrada y salida.
   -  Tiempos de propagación y transición.
8. Revise la hoja de datos de los circuitos integrados 74∗00,74∗02,74∗04,74∗14, 4001, 4011,
4069 y 40106. Resuma para qué sirve cada uno.

## Respuestas
1.

***
 
2. **Características de la familia CMOS 4000.**  

   Las familias de ICs son circuitos que se fabrican con las mismas propiedades electricas para que su uso a gran escala sea más sencillo de controlar <a href="#ref1">[1]</a>.
   Como se encontró en <a href="#ref2">[2]</a> la familia CMOS 4000 es una serie de circuitos integrados que funcionan como compuertas lógicas que van desde AND, OR o NAND, en esta familia se pueden encontrar contadores y multiplexores. Algunas de las características de esta familia es que está diseñada para trabajar con bajo consumo de potencia. A partir de la información de <a href="#ref3">[3]</a> esta familia cuenta con al menos 150 circuitos lógicos que trabajan en un rango de voltajes de entre los 3V y los 15V.

<figure>
  <img src=https://github.com/ZAYUSUS/Taller-Digitales-/blob/main/Laboratorio_1/Images/4000-series-output.png width="600">
  <figcaption>Fig.1 Curvas características series 4000.</figcaption>
</figure>

![Logic Gate CMOS 400 Series](https://www.futurlec.com/Pictures/Package/PDIP16_200.jpg)

***
5. **Tiempos de propagación y tiempos de transmisión**  
    - **Tiempos de propagación**
       * t<sub>PHL</sub> : Tiempo de propagación del output para cambiar de High a Low.
       * t<sub>PLH</sub> : Tiempo de propagación Low to High, es lo contrario al t<sub>PHL</sub>.
       * t<sub>PD</sub>  : Retraso de propagación. Según <a href="#ref4">[4]</a> el retraso de propagación es la diferencia de tiempo por la que la entrada y la salida pasan por el 50% de su amplitud.

<figure>
   <img src=https://github.com/ZAYUSUS/Taller-Digitales-/blob/main/Laboratorio_1/Images/propagation_times.png alt="Propagation Delay" width="400"/>
   <img src=https://github.com/ZAYUSUS/Taller-Digitales-/blob/main/Laboratorio_1/Images/propagation_delay.png alt="Propagation Delay" width="600"/>
<figcaption>Fig.2 Tiempos de propagación.</figcaption>
 </figure>

   - **Tiempos de transición**
       * t<sub>r</sub> : Tiempo que le toma a la salida pasar de Low a High.<a href="#ref4">[4]</a>
       * t<sub>f</sub> : Tiempo que le toma a la salida pasar de High a Low.<a href="#ref4">[4]</a>

<figure>
  <img src=https://github.com/ZAYUSUS/Taller-Digitales-/blob/main/Laboratorio_1/Images/rise_fall.png width="400">
  <figcaption>Fig.3 Tiempos de transición.</figcaption>
</figure>

***
8. **Circuitos integrados 74∗00,74∗02,74∗04,74∗14, 4001, 4011, 4069 y 40106**

   **Circuito 74*00**

      Quad 2-Input Nand. Tiene una característica de Low power Schottky esta basandonos en <a href="ref5">[5]</a> nos dice que nos garantiza disipación y tiempo de propagación pequeño, por lo que es muy eficiente.

   **Circuito 74*02**

      Quad 2-Input NOR Gate <a href="ref6">[6]</a>, al ser parte de la familia 74 comparte características con el 74*00.

   **Circuito 74*04**

      Hex Inverting Gates<a href="ref7">[7]</a>, posee 6 pins independientes, cada uno funciona como un inversor.

   **Circuito 74*14**

      Schmitt Trigger Dual Gate Hex inverter<a href="ref8">[8]</a>, transforma señales de entrada con cambios lentos en señales de salida nítidas y sin vibraciones.

   **Circuito 4001**

     Este circuito según <a href="ref8">[8]</a> es una NOR Buffered B series Gate, con caracterísitca Low Power TTL, salidas simétricas, entre otras.
     
   **Circuito 4011**
     
     El 4011 es una NAND Buffered B series Gate que posee las mismas características que el 4011.

   **Circuito 4069**

     Circuito inversor <a href= "ref10">[10]<a/>, contiene 6 circuitos inversores en su interior.

   **Circuito 40106**

     Hex Schmitt trigger <a href="ref11">[11]<a/>,Consta de seis circuitos de disparo Schmitt. Cada circuito funciona como un inversor con 
     acción de disparo Schmitt en la entrada.

***
11. **Circuito Schmitt Trigger**

      En <a href = "ref12">[12]<a/> encontramos la siguiente definición _"" Un disparador Schmitt es una forma de circuito comparador que tiene histéresis o diferentes niveles de conmutación de entrada para cambiar la salida entre los dos estados.""_, su funcionamiento para cancelar el ruido consta de dos voltajes de umbral uno superior VUT y el otro inferior VUL, esto hace que la señal de salida se encuentre en baja hasta que la entrada llega al VUT y que esté en alta hasta que la entrada pase por el VUL.
<figure>
   <img src=https://github.com/ZAYUSUS/Taller-Digitales-/blob/main/Laboratorio_1/Images/schmitt.png alt="Propagation Delay" width="400"/>
   <img src=https://github.com/ZAYUSUS/Taller-Digitales-/blob/main/Laboratorio_1/Images/funcion_schmitt.png alt="Propagation Delay" width="600"/>
<figcaption>Fig.4 Circuito Schmitt Trigger y ejemplo de su funcionamiento.</figcaption>
 </figure>

***

14. **Modelado de compartamiento y de estructura en diseño digital**
   
     En este caso se basa la definición en <a href = "ref13">[13]<a/>, el modelado de comportamiento se trata de describir circuitos complejos por medio de un lenguage de programación por ejemplo VHDL. El modelado de estructura consiste en conectar componentes instanciados en el lenguaje para funcionar como un circuito. 

***

17. **Proyectos en YOSYS y nextpnr**
  
    Como lo dice la página oficial de YOSYS <a href="ref14">[14]</a> :

    * YOSYS : Yosys es un framework para la síntesis de RTL y más. Actualmente tiene un amplio soporte para Verilog-2005 y proporciona un conjunto básico de algoritmos de síntesis para varias aplicaciones.
    * nextpnr : nextpnr tiene como objetivo ser una herramienta de colocación y enrutamiento de FPGA independiente del proveedor, orientada al tiempo y de software libre (FOSS).

***

# Referencias
<a id="ref1">[1]</a> A. Garaipoom, “CMOS circuit 4000 Series and how to use”, Eleccircuit.com, 20-may-2020. [En línea]. Disponible en: https://www.eleccircuit.com/cmos-circuit. [Consultado: 30-jul-2024].

<a id="ref2">[2]</a> “CMOS 4000 Series”, Futurlec.com. [En línea]. Disponible en: https://www.futurlec.com/IC4000Seriesb.shtml. [Consultado: 29-jul-2024].

<a id = "ref3">[3]</a> [En línea]. Disponible en: http://chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://wiki.analog.com/_media/university/courses/4000_series_article.pdf. [Consultado: 30-jul-2024].  

<a id="ref4">[4]</a> [En línea]. Disponible en: http://chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://ece-research.unm.edu/payman/classes/ECE321/lectures/lecture12.pdf. [Consultado: 29-jul-2024].

<a id="ref5">[5]</a> J. L. Marin, “Curso de electr�nica digital (II)”, Www.uv.es. [En línea]. Disponible en: https://www.uv.es/~marinjl/electro/digital2.html. [Consultado: 30-jul-2024].

<a id="ref6">[6]</a> “74LS02 Datasheet”, Futurlec.com. [En línea]. Disponible en: https://www.futurlec.com/74LS/74LS02.shtml. [Consultado: 30-jul-2024].

<a id="ref7">[7]</a>“74LS04 Datasheet”, Futurlec.com. [En línea]. Disponible en: https://www.futurlec.com/74LS/74LS04.shtml. [Consultado: 30-jul-2024].

<a id="ref8">[8]</a>“74LS14 datasheet(1/3 pages) MOTOROLA”, Alldatasheet.com. [En línea]. Disponible en: https://html.alldatasheet.com/html-pdf/5655/MOTOROLA/74LS14/257/1/74LS14.html. [Consultado: 30-jul-2024].

<a id="ref9">[9]</a> Electroschematics.com. [En línea]. Disponible en: https://www.electroschematics.com/wp-content/uploads/2013/08/CD4001-datasheet.pdf. [Consultado: 31-jul-2024].

<a id="ref10">[10]</a> “CD4069 Datasheet(PDF)”, Alldatasheet.es. [En línea]. Disponible en: https://www.alldatasheet.es/datasheet-pdf/pdf/50860/FAIRCHILD/CD4069.html. [Consultado: 01-ago-2024].

<a id="ref11">[11]</a> “HCF40106 datasheet, PDF”, Alldatasheet.com. [En línea]. Disponible en: https://www.alldatasheet.com/view.jsp?Searchword=Hcf40106%20datasheet&gad_source=1&gclid=Cj0KCQjwwae1BhC_ARIsAK4Jfrys6_wOLKlJanR4E7-W5zKuiaffNLzn_-MUYsCjfwvF6yBi49LgKNIaAgTTEALw_wcB. [Consultado: 01-ago-2024].

<a id="ref12">[12]</a> “Schmitt Trigger: ¿Qué es y cómo funciona?”, Descubrearduino.com, 05-abr-2021. .

<a id="ref13">[13]</a> Amd.com. [En línea]. Disponible en: https://www.amd.com/content/dam/amd/en/documents/university/vivado-teaching/hdl-design/2013x/Nexys4/VHDL/docs-pdf/VHDL-Lab1_Vivado.pdf. [Consultado: 01-ago-2024].

<a id="ref14">[14]</a> “Open source”, Yosyshq.com. [En línea]. Disponible en: https://www.yosyshq.com/open-source. [Consultado: 01-ago-2024].

