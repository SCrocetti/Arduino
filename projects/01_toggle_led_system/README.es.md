# 🔹 01 - Sistema de Conmutación de LED

[Lea este README en Inglés (English)](README.md)

### Descripción General
Este proyecto es una introducción fundamental al control de **GPIO (Entrada/Salida de Propósito General)**. Demuestra cómo manejar una salida digital (LED) y una entrada digital (Pulsador) simultáneamente para cambiar el estado de un sistema.

### Características
* **Parpadeo Continuo**: El LED cambia de estado en un intervalo fijo.
* **Control de Entrada**: Al presionar el botón, se detiene o se reanuda el parpadeo.
* **Configuración Pull-down**: Utiliza una resistencia para asegurar un estado lógico estable cuando el botón está abierto.

### Componentes de Hardware
* **Arduino Uno / Nano** (1)
* **LED** (1)
* **Resistencia 220Ω** (1) - *Limitadora para el LED*
* **Resistencia 10kΩ** (1) - *Pull-down para el botón*
* **Pulsador** (1)

> [!NOTA]
> Para la lista completa de piezas, consulta el [BOM](./hardware/bom.md) en la carpeta de hardware.

### Diseño del Circuito
El LED está conectado a un pin de salida digital, mientras que el botón está conectado a un pin de entrada digital con una resistencia pull-down a tierra.

![Esquema y Diagrama de Cableado](./media/circuit_schemma.png)

### Montaje Físico
Este es el cableado real del Arduino Uno, el pulsador y el LED, utilizando una protoboard para las resistencias limitadoras de corriente.

![Montaje Físico](./media/mounting.jpeg)