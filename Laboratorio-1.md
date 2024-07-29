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
   Como se encontró en <a href="#ref1" id="ref1">[1]</a> la familia CMOS 4000 es una serie de circuitos integrados que funcionan como compuertas lógicas que van desde AND, OR o NAND, en esta familia se pueden encontrar contadores y multiplexores. Algunas de las características de esta familia es que está diseñada para trabajar con bajo consumo de potencia. 

![Logic Gate CMOS 400 Series](https://www.futurlec.com/Pictures/Package/PDIP16_200.jpg)

***
5. **Tiempos de propagación y tiempos de transmisión**  
    - **Tiempos de propagación**
       * t<sub>PHL</sub> : Tiempo de propagación del output para cambiar de High a Low.
       * t<sub>PLH</sub> : Tiempo de propagación Low to High, es lo contrario al t<sub>PHL</sub>.
       * t<sub>PD</sub>  : Retraso de propagación. Según <a href="#ref2" id="ref2">[2]</a> el retraso de propagación es la diferencia de tiempo por la que la entrada y la salida pasan por el 50% de su amplitud.

<figure>
   <img src=https://github.com/ZAYUSUS/Taller-Digitales-/blob/main/Laboratorio_1/Images/propagation_times.png alt="Propagation Delay" width="400"/>
   <img src=https://github.com/ZAYUSUS/Taller-Digitales-/blob/main/Laboratorio_1/Images/propagation_delay.png alt="Propagation Delay" width="600"/>
<figcaption>Fig.1 Tiempos de propagación.</figcaption>
 </figure>

   - **Tiempos de transición**
       * t<sub>r</sub> : Tiempo que le toma a la salida pasar de Low a High.<a href="#ref2" id="ref2">[2]</a>
       * t<sub>f</sub> : Tiempo que le toma a la salida pasar de High a Low.<a href="#ref2" id="ref2">[2]</a>

<figure>
  <img src=https://github.com/ZAYUSUS/Taller-Digitales-/blob/main/Laboratorio_1/Images/rise_fall.png width="400">
  <figcaption>Fig.2 Tiempos de transición.</figcaption>
</figure>




***

# Referencias

<a id="ref1" href="#ref1">[1]</a> “CMOS 4000 Series”, Futurlec.com. [En línea]. Disponible en: https://www.futurlec.com/IC4000Seriesb.shtml. [Consultado: 29-jul-2024].  
<a id="ref2" href="#ref2">[2]</a> [En línea]. Disponible en: http://chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://ece-research.unm.edu/payman/classes/ECE321/lectures/lecture12.pdf. [Consultado: 29-jul-2024].





