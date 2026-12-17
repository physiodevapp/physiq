# Cribado rápido de capacidad — documento de diseño

> Estado: idea / diseño. Sin código. Umbrales orientativos, pendientes de ajuste clínico.

## Objetivo

Medir sobre la marcha (4-6 min por región) para **orientar el enfoque del programa de ejercicios**, no para documentar una valoración completa. El valor está en la salida: una prioridad de programa justificada con 2-3 datos.

## Principios

- **Embudo:** test global primero → tests segmentarios solo del eslabón que falla → fuerza → salto (solo si procede).
- **Reutilizar, no duplicar:** usa la lógica de `force` (Tindeq/Progressor), `motion` (inclinómetro), `kinematics` (MediaPipe) y `jump` (tiempo de vuelo por vídeo). Satélite ligero, no copia.
- **Misma sesión IDB:** escribe en `force`, `rom` y `jump` (en el canal, `jumps`), así informe y copiloto lo aprovechan sin trabajo extra, y desde el resultado se puede abrir el satélite completo.
- **La cámara da patrón, no grados exactos** (salvo ángulos sagitales en sentadilla, etiquetados como aproximados).
- **Dolor 0-10 en cada test.**

## Flujo de miembro inferior

1. **Sentadilla (cribado de entrada).**
2. **Tests segmentarios**, solo los que señale la sentadilla.
3. **Fuerza con Tindeq** de la región.
4. **Salto vertical**, solo si pasa la puerta de seguridad.

### 1. Sentadilla bipodal — vista lateral

Toma estandarizada:
- Cámara perpendicular a la altura de la cadera, a unos 3 m.
- Talones en el suelo, pies al ancho de caderas, brazos al frente, ropa ajustada.
- 3 repeticiones; se analiza el fotograma más profundo de la mejor.

Ángulos en el punto más bajo (MediaPipe):
- Flexión de rodilla.
- **Ángulo tronco-muslo** (incluye la contribución lumbopélvica; no es flexión de cadera pura).
- Inclinación de la tibia (dorsiflexión funcional).
- Inclinación del tronco.

Alternativa sin cámara: inclinómetro en la tibia y en el tronco con el paciente en el punto más bajo.

Opcional: toma frontal para traslación del peso o valgo, ya que la vista lateral no muestra asimetrías.

| Patrón | Interpretación probable | Abre |
|---|---|---|
| Tibia poco inclinada + tronco muy inclinado | Limitación de dorsiflexión | Lunge en carga (tobillo) |
| Rodilla y tibia bien, ángulo tronco-muslo corto | Cadera / lumbopélvica | Flexión y RI de cadera con inclinómetro |
| Poca profundidad sin eslabón claro | Control, miedo, dolor o fuerza | Dolor + Tindeq de extensores |
| Profundidad buena, tronco ≈ paralelo a la tibia | Sin limitación de movilidad | Directo a fuerza |

### 2-3. Plantillas segmentarias

Fuerza: mejor de 2-3 isométricos de unos 5 s, por lado. Se registra la colocación del anclaje (posición y distancia).

| Región | Fuerza (Tindeq) | ROM (inclinómetro) | Patrón (cámara, opcional) |
|---|---|---|---|
| Rodilla | Extensores (sentado, 60-90°, anclaje en el tobillo) y flexores | Flexión y extensión | Step-down o sentadilla unipodal (valgo) |
| Cadera | Abductores (decúbito lateral) y extensores | RI y RE sentado a 90° | Sentadilla unipodal (caída pélvica, valgo) |
| Tobillo | Flexión plantar sentado, rodilla a 90° (sóleo) | Lunge en carga (tibia) | — |

### 4. Salto vertical (método del satélite `jump`)

**Puerta de seguridad** — solo si se cumple todo:
- Sin lesión aguda ni fase postquirúrgica temprana.
- Dolor ≤ 3/10 en sentadilla y en fuerza.
- Sentadilla sin limitación marcada.
- LSI de fuerza ≥ 80 %.

Protocolo:
- **CMJ bipodal**, 3 intentos, manos en la cadera.
- **CMJ unipodal**, 3 por pierna.
- Altura por tiempo de vuelo con vídeo a cámara lenta (≥ 120 fps). Se aterriza con las piernas extendidas, porque aterrizar con las rodillas flexionadas infla el tiempo de vuelo.

Para el cribado sobran el SJ, el drop jump y el índice de fatiga; se quedan en `jump`.

## Hombro

| Fuerza (Tindeq) | ROM (inclinómetro) | Patrón (cámara, opcional) |
|---|---|---|
| RE y RI a 0° de abducción, codo a 90° | RE y RI a 90° de abducción; flexión | Elevación en plano frontal (asimetría, compensación) |

## Métricas

- **Fuerza:** LSI (afecto/sano × 100), N/kg y ratio entre antagonistas (solo con el mismo brazo de palanca).
- **Movilidad:** diferencia con el lado contralateral y comparación con una referencia orientativa.
- **Patrón:** banderas cualitativas.
- **Potencia:**
  - LSI del CMJ unipodal.
  - Altura del CMJ bipodal (seguimiento intra-paciente).
  - **Brecha fuerza-salto** = LSI de fuerza − LSI de salto.

## Umbrales iniciales (orientativos)

| Dominio | Sin déficit | Déficit | Déficit marcado |
|---|---|---|---|
| Fuerza (LSI) | ≥ 90 % | 80-89 % | < 80 % |
| Salto unipodal (LSI) | ≥ 90 % | 80-89 % | < 80 % |
| Movilidad (contralateral) | < 5° | 5-10° | > 10° o claramente bajo la referencia |
| Patrón | Sin banderas | 1 bandera | ≥ 2 banderas o constante |
| Dolor en el test | ≤ 3 | 4-6 | ≥ 7 |
| Brecha fuerza-salto | < 10 puntos | ≥ 10 puntos | — |

## Reglas de prioridad (gana la primera que se cumple)

1. Dolor ≥ 4 en el test de fuerza → **Fuerza limitada por dolor**: carga tolerable, isométricos y progresión según síntomas. El LSI se marca como no válido.
2. Movilidad con déficit marcado que impide la posición del ejercicio → **Movilidad primero**, con fuerza en el rango disponible.
3. Fuerza con déficit marcado → **Prioridad fuerza**.
4. Fuerza con déficit + movilidad con déficit → **Mixto**: fuerza en rango y movilidad en paralelo.
5. Fuerza normal + patrón con banderas → **Control y técnica**.
6. Fuerza normal + salto con déficit, o brecha fuerza-salto ≥ 10 → **Prioridad potencia / reactividad**: el déficit aparece en la expresión rápida, así que pliometría progresiva y RFD.
7. Nada relevante → **Rendimiento**; abrir `force` y `jump` para un análisis completo.

La pantalla de resultado muestra la etiqueta, los 2-3 datos que la justifican (p. ej. *"LSI extensores 94 % · LSI CMJ unipodal 78 %"*) y enlaces a los satélites.

## Casos a prever

- **Bilateral o sin lado sano:** el LSI no sirve; se usan N/kg, la altura del CMJ y la línea base propia, con aviso de que la referencia es débil.
- **Primera visita:** el perfil se apoya en el LSI. En las siguientes, el dato clave es el cambio respecto a la sesión previa.
- **Salto no realizado** (puerta de seguridad no superada): las reglas 6-7 no se evalúan y se indica el motivo.

## Riesgos

- Que vaya creciendo hasta duplicar `force`, `motion` y `jump`.
- Normas por test y población escasas: priorizar el LSI y la evolución intra-paciente.
- Presentar los resultados de la cámara como medidas precisas.
- Tindeq mide fuerza, no momento: sin registrar el anclaje no hay comparación entre sesiones.
