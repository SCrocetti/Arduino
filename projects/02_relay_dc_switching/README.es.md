# 🔹 02 - Conmutación DC mediante Relé

[Lea este README en Inglés (English)](README.md)

## Descripción General
Este proyecto demuestra el **Aislamiento de Potencia** utilizando un relé mecánico. El Arduino controla la bobina del relé (5V), mientras que el relé actúa como un puente para conmutar un circuito de mayor voltaje (una batería de 9V que alimenta LEDs) de forma segura.

## Características
* **Desacoplamiento de Potencia**: Separa el circuito lógico (Arduino) del circuito de carga (Batería 9V).
* **Conmutación Biestable**: Utiliza un pulsador para cambiar el estado del relé.
* **Indicación de Estado Dual**: Retroalimentación visual para los estados Normalmente Cerrado (NC) y Normalmente Abierto (NO).

## Componentes de Hardware
* **Arduino Uno / Nano** (1)
* **Módulo de Relé 5V** (1)
* **Pulsador Táctil** (1)
* **LEDs (Rojo/Verde)** (2)
* **Batería 9V** (1)

> [!IMPORTANTE]
> Las especificaciones detalladas y los valores de las resistencias están disponibles en el [BOM](./hardware/bom.es.md).

## Diseño del Circuito
El Arduino activa la bobina del relé a través del pin digital 7. El pin Común (COM) del relé se conecta al terminal positivo de la batería de 9V, alternando la energía entre el LED Rojo (NC) y el LED Verde (NO).

![Esquema y Diagrama de Cableado](./media/circuit_schemma.png)

## Montaje Físico
Este es el cableado en el mundo real del Arduino Uno, el relé, el pulsador y los LEDs, utilizando una protoboard para las resistencias limitadoras de corriente.

### Montaje Apagado
![Montaje físico apagado](./media/mounting_off.jpeg)
 
### Montaje Encendido
![Montaje físico encendido](./media/mounting_on.jpeg)