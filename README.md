# Ruleta digital de 25 LEDs

> Ruleta electrónica construida con lógica digital discreta, sin microcontrolador.

| Materia o contexto | Año | Equipo | Plataforma |
|---|---|---|---|
| Diseño Lógico Digital | 2024 | 2 personas | Circuitos integrados TTL y CMOS |

<p align="center">
  <img src="media/montaje.jpg" alt="Montaje final de la ruleta digital" width="480">
</p>

## Descripción

Al presionar un pulsador, un temporizador genera pulsos que recorren 25 LEDs de forma secuencial y producen el efecto de una ruleta. El circuito se desarrolló en etapas de 9, 17 y 25 salidas.

## Características principales

- Generación de pulsos con un temporizador NE555.
- Tres contadores CD4017 conectados en cascada mediante lógica combinacional.
- Una sola salida activa por pulso.
- Simulación adicional con displays de 7 segmentos para mostrar el número del LED activo.

## Arquitectura

```mermaid
flowchart LR
    BTN[Pulsador] --> T555[Temporizador NE555]
    T555 -->|Pulsos de reloj| CNT[3 contadores CD4017]
    CNT <--> AND[Compuertas AND 74LS08]
    CNT --> LED[25 LEDs]
```

<p align="center">
  <img src="media/esquematico.jpg" alt="Esquemático del circuito de 25 salidas" width="720">
</p>

## Tecnologías

| Área | Herramientas |
|---|---|
| Diseño y simulación | Proteus |
| Lógica digital | NE555, CD4017, 74LS08 |
| Montaje | Protoboard, transistores 2N3904, LEDs |

## Estructura del repositorio

```text
digital-roulette/
├── docs/Proyecto_RuletaDigital.pdf
└── media/
```

## Puesta en marcha

1. Montar el circuito según el esquemático y la lista de componentes del informe.
2. Alimentar el circuito y presionar el pulsador para iniciar el recorrido.

## Resultados

Circuito de 25 salidas simulado, montado en protoboard y verificado en funcionamiento. También se elaboró un diseño de PCB como ejercicio de diseño electrónico.

<p align="center">
  <img src="media/pcb.jpg" alt="Diseño de PCB de la ruleta" width="320">
</p>

## Documentación

- [Informe completo del proyecto (PDF)](docs/Proyecto_RuletaDigital.pdf)

## Autores

- Victor Gabriel Curiel Gonzalez
- Ximena Lujan Quenhan Riveros

Ingeniería Mecatrónica, Facultad de Ingeniería, Universidad Nacional de Asunción (FIUNA).

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).
