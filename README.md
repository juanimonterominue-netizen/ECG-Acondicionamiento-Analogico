# ECG: Acondicionamiento Analógico de Señales

Diseño, simulación y construcción de un electrocardiógrafo (ECG) analógico por módulos. La señal de los electrodos se amplifica y se filtra en cuatro etapas independientes hasta poder observarla en un osciloscopio.

Trabajo Práctico N°3 de **Electrónica Aplicada II**, UTN Facultad Regional La Rioja, 2026.

<p align="center">
  <img src="Imagenes/Resultado.jpeg" alt="Señal ECG medida en el osciloscopio" width="350"><br>
  <em>Señal captada con electrodos y acondicionada por los módulos</em>
</p>

> ⚠️ **Proyecto académico. No es un dispositivo médico** y no sirve para diagnóstico. No tiene aislación para el paciente: no conectar electrodos a una persona si el circuito o los instrumentos pueden quedar vinculados a la red eléctrica.

## Diagrama de etapas

```mermaid
flowchart LR
    A[Electrodos] --> B["1. Preamplificador<br>AD620 + RLD"]
    B --> C["2. Pasa altos<br>0,05 Hz"]
    C --> D["3. Notch<br>50 Hz"]
    D --> E["4. Pasa bajos<br>100 Hz nominal"]
    E --> F[Osciloscopio]
```

## Etapas

### 1. Preamplificación
Un amplificador de instrumentación **AD620** toma la diferencia entre el electrodo de pecho (C) y la Terminal Central de Wilson, formada por tres resistencias de 5 kΩ. Un lazo de pierna derecha activa (RLD) con **TL071** reinyecta invertida la tensión de modo común para reducir la interferencia.

$$G = 1 + \frac{49{,}4\ k\Omega}{R_G} = 1 + \frac{49{,}4\ k\Omega}{669{,}6\ \Omega} \approx 74{,}8 \quad (37{,}5\ dB)$$

### 2. Filtro pasa altos
Dos celdas Sallen-Key de ganancia unitaria en cascada (4.º orden, **TL082**), con capacitores de 1 µF. Elimina la componente continua de los electrodos y la deriva de la línea base.

| Celda | Resistencias | f₀ | Q |
|---|---|---|---|
| A | 2,7 MΩ y 3,3 MΩ | 0,053 Hz | 0,55 |
| B | 2,2 MΩ y 4,7 MΩ | 0,049 Hz | 0,73 |

### 3. Filtro rechaza banda (notch)
Red pasiva doble T seguida de un seguidor con **TL071**, para atenuar la interferencia de la red eléctrica.

$$f_0 = \frac{1}{2\pi RC} = \frac{1}{2\pi \cdot 33\ k\Omega \cdot 100\ nF} = 48{,}2\ Hz \qquad Q = 0{,}25$$

### 4. Filtro pasa bajos
Dos celdas Sallen-Key de ganancia unitaria en cascada (4.º orden, **TL082**), con capacitores de 20 nF y 10 nF. Atenúa el ruido muscular y de alta frecuencia.

| Celda | Resistencias | f₀ | Q |
|---|---|---|---|
| A | 51 kΩ y 240 kΩ | 101,7 Hz | 0,54 |
| B | 43 kΩ y 300 kΩ | 99,1 Hz | 0,47 |

## Respuesta teórica y limitaciones

Valores calculados con componentes ideales, a partir de las resistencias y capacitores usados (no son mediciones):

- El diseño buscaba una respuesta Butterworth de 4.º orden (Q = 0,54 y 1,31), pero los valores implementados dan un Q menor en una celda de cada filtro.
- El corte real a −3 dB del **pasa bajos** es de unos **44 Hz**, no de 100 Hz.
- El corte real a −3 dB del **pasa altos** es de unos **0,08 Hz**.
- El **notch** atenúa unos 35 dB en 50 Hz, pero por su bajo Q también afecta frecuencias útiles (−2,4 dB en 10 Hz y −9,6 dB en 25 Hz).

### Mejoras posibles
- Usar C₁/C₂ ≥ 6,83 en la segunda celda del pasa bajos: con la relación actual (2) el Q máximo posible es 0,71.
- Usar R_masa/R_realimentación ≈ 6,8 en la segunda celda del pasa altos.
- Aumentar el Q del notch realimentando el nodo central desde la salida del operacional.
- Incorporar aislación y protección de entrada.

## Prototipos

> El filtro notch está armado en una **placa perforada**; las demás etapas, en PCB.

| Preamplificador AD620 | Notch |
|:---:|:---:|
| <img src="Imagenes/PCB%20ad620.jpeg" width="300"> | <img src="Imagenes/Placa%20Notch.jpeg" width="300"> |
| **Pasa altos** | **Pasa bajos** |
| <img src="Imagenes/PCB%20PasaAltos.jpeg" width="300"> | <img src="Imagenes/PCB%20PasaBajos.jpeg" width="300"> |

## Estructura del repositorio

```
├── Documentación/   Informe completo con cálculos
├── Imagenes/        Fotos de las placas y del resultado
├── Kicad/           Esquemáticos y PCB de los filtros pasa altos y pasa bajos
└── Simulaciones/    Proyectos de Proteus (por etapa y completo) y señal ECG en .wav
```

## Cómo usarlo

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/juanimonterominue-netizen/ECG-Acondicionamiento-Analogico.git
   ```
2. **Simulación:** abrir los archivos `.pdsprj` con Proteus. El circuito completo es `ECG circuito final.pdsprj`.
3. **PCB:** abrir los archivos `.kicad_pro` con KiCad.
4. La señal de prueba es `senal_ECG_normal_60_lpm.wav` (ECG normal, 60 latidos por minuto).

Más detalle en el [informe del proyecto](Documentaci%C3%B3n/Informe%20-%20ECG.pdf).

## Autores

- Nicolás Sosa
- Juan Montero
- Santiago Otarola

**JTP:** Ing. Nadia Olivera

### Mi participación

**Juan Montero:** diseño de las placas PCB de los filtros pasa altos y pasa bajos en KiCad ([ver archivos](Kicad/)).
