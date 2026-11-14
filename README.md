# Laboratorio: Gemelo Digital con Servomotor — Situación 6: Seguidor solar

Gemelo digital de un **seguidor solar**: un servomotor (inclinación del panel) controlado por un potenciómetro y sincronizado en **ambos sentidos** con una escena en **Unity** mediante comunicación serial bidireccional y programación no bloqueante.

**Universidad de San Buenaventura – Facultad de Ingeniería, Bogotá, Colombia**
Docente: Ing. Sergio Alberto Reyes Gómez

## Autores

- William Camilo Aguilar Rojas
- Angela Stefania Buitrago Urrego
- Andrés Felipe Esquivia Roa

## Entregables

| Entregable | Enlace |
|---|---|
| Repositorio (firmware + proyecto Unity) | Este repositorio |
| Video editado (máx. 3 min) | _Pegar enlace aquí_ |
| Póster en PDF (DIN A1 vertical) | [`docs/Poster_Seguidor_solar.pdf`](docs/Poster_Seguidor_solar.pdf) |

---

## 1. Descripción

**Pregunta orientadora:** ¿qué condiciones debe cumplir la relación entre un sistema físico y su representación digital para considerarse un gemelo digital, y cómo se verifica experimentalmente que mantienen un estado coherente cuando pueden ser controlados desde cualquiera de los dos lados?

**Situación asignada (N.° 6):**

| Variable controlada por el ángulo | Comportamiento simulado en Unity |
|---|---|
| Inclinación del panel solar | Un sol recorre el cielo; la potencia generada depende del ángulo de incidencia de la luz sobre el panel y se muestra en la escena |

## 2. Objetivos

1. Implementar un sistema físico con servomotor, mando local por potenciómetro y comunicación serial bidireccional con Unity, mediante programación no bloqueante.
2. Construir una representación digital que simule la situación asignada y se sincronice automáticamente con el sistema físico en ambos sentidos.
3. Diseñar, implementar y justificar una política de arbitraje entre el mando físico y el digital.
4. Medir experimentalmente el error angular y la coherencia de estado entre ambos sistemas.

## 3. Arquitectura y protocolo

```
              S:<angulo>,<fuente>
      ┌────────────────────────────────▶┐
┌─────┴────────────┐              ┌─────┴────────────┐
│     Arduino      │              │      Unity       │
│  + servomotor    │              │   escena solar   │
│  + potenciómetro │              │ + control digital│
└─────┬────────────┘              └─────┬────────────┘
      └◀────────────────────────────────┘
              A:<angulo>
```

Mensajes en texto, **9600 baudios**, terminados en salto de línea (`\n`).

| Sentido | Formato | Función |
|---|---|---|
| Unity → Arduino | `A:<angulo>` | Comando digital. Ángulo entero entre 0 y 180 |
| Arduino → Unity | `S:<angulo>,<fuente>` | Reporte de estado. `<fuente>` = `POT` (mando físico) o `DIG` (comando `A:` desde Unity) |

Ejemplos: `A:90\n` · `S:87,POT\n` · `S:90,DIG\n`

## 4. Sistema físico (Arduino)

**Componentes:** Arduino, servomotor de posición (p. ej., SG90) con indicador visible en el eje, potenciómetro, transportador (para mediciones).

> Si el servomotor reinicia el Arduino o se mueve de forma errática, alimentarlo con una fuente externa **con tierra común**.

**Características del firmware**

- Sin `delay()`: tareas periódicas con `millis()`.
- El potenciómetro controla el ángulo del servomotor; los comandos `A:` también se aplican.
- Valores fuera de rango y mensajes mal formados se descartan sin afectar el funcionamiento.
- El servomotor se mueve de forma progresiva a una velocidad máxima de **60°/s**; el reporte refleja los ángulos intermedios.
- Reporte de estado cada **50 ms (20 Hz)**.

### Política de arbitraje (dualidad de mando)

- Prevalece el **último mando en actuar**.
- El potenciómetro solo recupera el control si se mueve **más de 3°** respecto a su última lectura válida.
- Un filtro ignora el ruido de la lectura analógica del potenciómetro.
- **Alternativa evaluada:** «el potenciómetro siempre manda». Con ella el comando digital se pierde en el siguiente ciclo, y falla además en ajustes menores de 3°.

## 5. Representación digital (Unity)

- Escena de seguidor solar: sol que recorre el cielo y panel que se inclina según el ángulo; la **potencia generada** se calcula según el ángulo de incidencia y se muestra en pantalla.
- La inclinación del panel se actualiza automáticamente con cada reporte `S:` del Arduino.
- Mando digital (control deslizante) cuyo cambio se envía automáticamente como `A:<angulo>`.
- La lectura del puerto serial **no bloquea el hilo principal**.
- Las actualizaciones recibidas del dispositivo **no se reenvían** como comandos; solo los cambios hechos por el usuario en la escena generan `A:`.

## 6. Estructura del repositorio

> Ajusta los nombres a los de tu repositorio.

```
├── arduino/        # Firmware (.ino)
├── unity/          # Proyecto de Unity
├── docs/           # Póster (PDF) y material de apoyo
└── README.md
```

## 7. Cómo ejecutarlo

### Requisitos

- Arduino IDE y placa Arduino (librería `Servo.h`, incluida con el IDE)
- Servomotor, potenciómetro y cables
- Unity (versión: _indicar aquí_)
- Cable USB

### Conexiones

| Elemento | Pin Arduino |
|---|---|
| Señal del servomotor | _indicar pin (debe ser compatible con `Servo.h`)_ |
| Potenciómetro (salida) | _indicar pin analógico_ |
| Alimentación y tierra | 5 V / GND (tierra común si hay fuente externa) |

### Pasos

1. **Firmware:** abrir el sketch de `arduino/` en el Arduino IDE, seleccionar la placa y el puerto, y cargarlo.
2. **Prueba rápida del firmware:** abrir el Monitor Serial a 9600 baudios con fin de línea «Nueva línea». Mover el potenciómetro y verificar los reportes `S:<angulo>,POT`. Enviar `A:90` y verificar `S:<angulo>,DIG`. **Cerrar el Monitor Serial** antes de ejecutar Unity (el puerto no se puede compartir).
3. **Unity:** abrir la carpeta `unity/` con Unity Hub y cargar la escena principal.
4. Configurar el **puerto serial** (p. ej., `COM3` en Windows o `/dev/ttyUSB0` en Linux) y los 9600 baudios en el componente de comunicación serial.
5. Presionar **Play**. Mover el potenciómetro (el panel debe inclinarse en la escena) y mover el control deslizante (el servomotor debe girar).

## 8. Experimentos y resultados

**Tolerancia:** 3° entre el servomotor y la escena.

### Experimento A: error angular

Cinco ángulos, tres repeticiones cada uno; posición del servomotor medida con transportador y comparada con el valor mostrado en la escena.

| Ángulo (°) | Error medio (°) | Error máx. (°) |
|:---:|:---:|:---:|
| 20 | 11,15 | 14,45 |
| 55 | 2,37 | 5,00 |
| 90 | 1,35 | 1,95 |
| 125 | 8,95 | 8,95 |
| 160 | 2,35 | 3,05 |
| **Global** | **5,23** | **14,45** |

El error **depende del ángulo** (de 1,35° a 11,15°).

### Experimento B: coherencia tras conflicto

Diez alternancias entre mando físico y digital.

| Métrica | Resultado |
|---|---|
| Alternancias coherentes (≤ 3°) | 2 de 10 (20 %) |
| Diferencia media | 9,25° (POT 9,23°; DIG 9,27°) |
| Tiempo medio de estabilización | 3,3 s |

## 9. Preguntas de análisis

1. **¿Ángulo medido u ordenado?** El Arduino reporta el ángulo **ordenado**, no el medido. En la alternancia 10, la escena marcó 180° y el servomotor midió 170°, es decir, la escena puede mostrar un estado falso. Para conocer el ángulo real se necesitaría un sensor de realimentación (p. ej., el potenciómetro interno del servo o un encoder). Esta limitación afecta la fidelidad del gemelo digital.
2. **Arbitraje vs. alternativa.** Ver sección 4. «El último que actúa» conserva ambos mandos pero depende del umbral de 3°; «el pot siempre manda» pierde el comando digital y falla en ajustes menores de 3°. En el experimento B la diferencia fue igual con ambos mandos, lo que apunta a un error de conversión de ángulos y no a la política de arbitraje.
3. **Un solo flujo de datos.** Sin el sentido digital → físico, el sistema sería una **sombra digital**; sin el físico → digital, un modelo digital con control remoto. En un seguidor solar real, no poder ordenar el ángulo desde la escena impediría optimizar la captación de forma automática.

## 10. Conclusiones

- El sistema actualiza la escena y el servomotor en ambos sentidos, con error medio de 5,23° (máximo 14,45°).
- Solo 2 de 10 alternancias coincidieron (tolerancia de 3°); la diferencia fue igual con ambos mandos, lo que sugiere un origen en la conversión de ángulos.
- **Mejora:** calibrar la conversión escena–servomotor y repetir las mediciones.

## 11. Referencias

1. W. Kritzinger et al., “Digital Twin in manufacturing: A categorical literature review and classification,” *IFAC-PapersOnLine*, vol. 51, n.º 11, pp. 1016–1022, 2018.
2. M. Grieves y J. Vickers, “Digital Twin: Mitigating Unpredictable, Undesirable Emergent Behavior in Complex Systems,” Springer, 2017.
3. Arduino, “Servo library,” Arduino Documentation.
4. Arduino, “millis(),” Arduino Language Reference.
5. Arduino, “attachInterrupt(),” Arduino Language Reference.
