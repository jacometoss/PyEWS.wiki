El **módulo dbc** proporciona los parámetros de conductores comerciales, incluyendo el área, calibre, resistencia, reactancia inductiva y capacidad de corriente (ampacidad), tanto para corriente alterna como continua. Estos datos almacenados cumplen con las regulaciones de la normativa **NOM-001-SEDE-2012**.

Para acceder a la tabla completa de conductores comerciales que se presenta en la introducción de esta unidad, puede consultarla utilizando el módulo dbc mediante la siguiente instrucción: 

```python
from electricalwiresizes import dbc
dbc(1)
```

El módulo requiere un argumento y presenta tres opciones disponibles, las cuales son las siguientes:

* [**1**]: Resistencia, reactancia y ampacidad en corriente alterna de conductores de cobre a 75 °C, 3 fases a 60 Hz con aislamiento hasta 600V, tres conductores individuales en un tubo conduit.
* [**2**]: Resistencia, reactancia y ampacidad en corriente alterna de conductores de aluminio a 75 °C, 3 fases a 60 Hz con aislamiento hasta 600V, tres conductores individuales en un tubo conduit.   
* [**3**]: Resistencia y ampacidad en corriente directa para cables de cobre trenzado a 20 °C y con aislamiento hasta 600V, tres conductores individuales en un tubo conduit.

En la **Figura 1** se muestra la consulta de las características de los conductores de material cobre en corriente alterna.


<figure style="text-align:center;">
  <img src="https://i.ibb.co/6vg6X5B/modulo-dbc.png"
       style="width:60%; max-width:600px; height:auto;" />
  <figcaption>
    <b>Figura 1.</b> Resistencia, reactancia y ampacidad en corriente alterna de conductores de material cobre.
    <br />
    <i>Fuente: Elaboración propia.</i>
  </figcaption>
</figure>



