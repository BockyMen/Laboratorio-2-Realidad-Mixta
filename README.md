# Seguidor solar: gemelo digital (Laboratorio, Situación 6)

Gemelo digital de un seguidor solar: un servomotor (inclinación del panel) controlado por potenciómetro y sincronizado en ambos sentidos con una escena en Unity por comunicación serial.

**Universidad de San Buenaventura – Facultad de Ingeniería, Bogotá, Colombia**
Autores: William Camilo Aguilar Rojas, Angela Stefania Buitrago Urrego, Andrés Felipe Esquivia Roa

## Contenido

```
├── arduino/   # Firmware
├── unity/     # Proyecto Unity
└── docs/      # Póster (PDF)
```

## Protocolo serial

9600 baudios, mensajes de texto terminados en `\n`.

| Sentido | Formato | Descripción |
|---|---|---|
| Unity → Arduino | `A:<angulo>` | Comando digital (entero 0–180) |
| Arduino → Unity | `S:<angulo>,<fuente>` | Estado; `<fuente>` = `POT` o `DIG` |

## Cómo ejecutarlo

**Requisitos:** Arduino IDE, Arduino, servomotor, potenciómetro y Unity (versión: _indicar_).

**Conexiones:** servomotor en el pin _indicar_, potenciómetro en el pin _indicar_.

1. Abrir el sketch de `arduino/` en el Arduino IDE, seleccionar placa y puerto, y cargarlo.
2. Cerrar el Monitor Serial (el puerto no se puede compartir con Unity).
3. Abrir la carpeta `unity/` con Unity Hub y cargar la escena principal.
4. Configurar el puerto serial (p. ej., `COM3`) a 9600 baudios.
5. Presionar Play: al mover el potenciómetro se inclina el panel en la escena, y al mover el control deslizante gira el servomotor.

## Política de arbitraje

Prevalece el último mando en actuar. El potenciómetro solo recupera el control si se mueve más de 3° y un filtro ignora su ruido.

## Resultados

| Experimento | Resultado |
|---|---|
| A: error angular | Medio 5,23°, máximo 14,45° |
| B: coherencia (tolerancia 3°) | 2 de 10 alternancias (20 %), estabilización media 3,3 s |

## Entregables

- Póster: [`docs/Poster_Seguidor_solar.pdf`](docs/Poster_Seguidor_solar.pdf)
- Video: _pegar enlace_
