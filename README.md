# PO Delay Root Cause Analyzer

> **MAS Mentor Project — Supply Chain AI**
> Herramienta basada en IA que analiza Purchase Orders (POs) retrasados, identifica la etapa exacta del lifecycle donde ocurrió el delay, y genera explicaciones + acciones recomendadas usando un LLM.

---

## 1. ¿Por qué este proyecto?

Los equipos de supply chain revisan **cientos de Purchase Orders** manualmente buscando retrasos y sus causas. El proceso es lento, inconsistente y propenso a errores humanos:

- Un PO puede retrasarse por **5+ razones diferentes** (vendor, carrier, DC, scheduling).
- La causa real está escondida en **múltiples timestamps del lifecycle**.
- El DC staff ingresa **reason codes manualmente** — a veces no coinciden con lo que realmente pasó.
- Nadie genera una **explicación clara y accionable** para cada caso.
- El equipo necesita **priorizar**: ¿cuáles POs arreglar primero?

Este proyecto construye una herramienta que combina **reglas determinísticas + LLM** para automatizar ese análisis, validar las anotaciones humanas, y entregar recomendaciones por PO.

---

## 2. El PO Lifecycle

Un Purchase Order pasa por estas etapas, y cada una deja un timestamp en la data:

```
PO Placed → STA Assigned → Appt Approved → Trailer Arrives → Check-In → Check-Out → Receipt Posted
  PO_DT       STA_DT         APPROVED_DT    TRAILER_ARRIVE   CHECKIN    CHECKOUT     RECPT_DT
```

**Responsabilidades por etapa:**

| Etapa | Rango | Responsable | Tipo de delay típico |
|---|---|---|---|
| **VENDOR** | `PO_DT → STA_DT` | Vendor | Lead time, late shipment |
| **CARRIER** | `APPROVED_DT → TRAILER_ARRIVE_DT` | Carrier | Trailer llega tarde, carrier miss |
| **DC** | `TRAILER_ARRIVE → CHECKOUT` | DC Operations | Yard congestion, dock processing lento |
| **RECEIPT** | `RECPT_DT vs STA_DT` | — | Veredicto final de on-time / late |

**KPI principal:** `RECPT_DT > STA_DT` → el PO está retrasado.

---

## 3. El dataset

**Archivo:** [`po_root_cause_synthetic.csv`](po_root_cause_synthetic.csv)

Tabla plana (todo pre-joined) con **400 Purchase Orders sintéticos** y **38 columnas** que cubren PO, vendor, DC, carrier, timestamps del lifecycle, cantidades, flags y reason codes.

### Mix de escenarios

| Escenario | % aprox |
|---|---|
| On-time (sin delay) | ~30% |
| Vendor delay (carga/envío tarde) | ~20% |
| Carrier miss (trailer tarde) | ~15% |
| DC yard congestion | ~12% |
| DC dock processing lento | ~8% |
| Appointment rescheduled | ~15% |

### Data quality issues incluidos (intencional)

- ~10% nulls en `TRAILER_ARRIVE_DT`
- ~5% timestamps fuera de orden
- ~20% reason codes incorrectos (mismatch entre lo que dijo el DC staff y lo que muestran los timestamps)

> El primer paso de cualquier pipeline es **data cleaning**.

### Diccionario de campos clave

| Campo | Descripción |
|---|---|
| `PO_NBR` | Identificador del Purchase Order |
| `VENDOR_NBR`, `VENDOR_NAME` | Vendor que suplica |
| `DC_ID`, `DC_LOC_NAME` | Distribution Center destino |
| `PO_DT` | Fecha en que se creó el PO |
| `STA_DT` | Fecha prometida de llegada (Ship-To-Arrive) |
| `APPROVED_DT` | Cuándo se aprobó el appointment en el DC |
| `TRAILER_ARRIVE_DT` | Cuándo el trailer llegó físicamente al DC |
| `CHECKIN_DT`, `CHECKOUT_DT` | Inicio y fin del procesamiento en dock |
| `RECPT_DT` | Cuándo se registró el recibo — veredicto final |
| `TOT_ORG_QTY`, `TOT_RCVD_QTY` | Cantidad ordenada vs recibida |
| `NUM_CASES_ORDERED`, `NUM_CASES_SHIPPED` | Cases para detectar short ship |
| `CARRIER_PARTY_NAME` | Carrier que transportó |
| `HOT_PO_FLAG`, `HOT_APPT_FL` | PO / appointment urgente |
| `REASON_CD`, `REASON_DSC` | Causa ingresada por DC staff (manual, a veces incorrecta) |
| `IS_LATE` | Y/N — ¿llegó después del STA? |
| `DELAY_DAYS`, `YARD_WAIT_HRS`, `DOCK_HRS` | Métricas de delay pre-calculadas |

---

## 4. Lógica de clasificación (reglas)

### Stage 1 — Pre-Arrival (Vendor / Carrier)

```
STA Push:       APPROVED_DT > STA_DT
Late Shipment:  VENDOR_SHIP_DT > STA_DT
Carrier Miss:   TRAILER_ARRIVE > APPROVED_DT + threshold
Rescheduled:    DT_APPT_CURRENT_APPROVED != DT_APPT_FIRST_APPROVED
```

### Stage 2 — At the DC

```
Yard Congestion: CHECKIN_DT - TRAILER_ARRIVE > 4 hrs
Long Dock:       CHECKOUT_DT - CHECKIN_DT   > 6 hrs
```

### Cross-stage / Prioridad

```
Late Receipt:    RECPT_DT > STA_DT            (KPI principal)
Short Ship:      CASES_SHIPPED / CASES_ORDERED < 0.9
Hot PO Delayed:  HOT_PO_FLAG = 1 + any delay
Short Lead Time: STA_DT - PO_DT < 3 days
```

> Estas condiciones pueden superponerse — un PO puede tener **múltiples causas**.

### El valor del `REASON_DSC`

`REASON_DSC` es la anotación **humana** del staff del DC. El equipo puede:

1. Computar la etapa de delay con timestamps (lógica).
2. Comparar con el reason code humano.
3. **Matches** = validación de que la regla funciona.
4. **Mismatches** = donde el AI agrega valor real sobre la anotación manual.
5. Usar ambos como **few-shot examples** para el LLM.

---

## 5. Prompt LLM (template de referencia)

```text
### System
You are a supply chain analyst that investigates Purchase Order delays.
You explain root causes clearly and recommend specific actions.

### User
Analyze this delayed PO:

PO: {PO_NBR} | Vendor: {VENDOR_NAME}
DC: {DC_ID} | Carrier: {CARRIER_NAME}

Timeline:
  PO Placed:       {PO_DT}
  STA (promised):  {STA_DT}
  Appt Approved:   {APPROVED_DT}
  Trailer Arrived: {TRAILER_ARRIVE_DT}
  Check-In:        {CHECKIN_DT}
  Check-Out:       {CHECKOUT_DT}
  Receipt Posted:  {RECPT_DT}

Computed delays:
  STA to Arrival:    {days_late} days late
  Yard wait:         {yard_hours} hrs
  Dock time:         {dock_hours} hrs
  Classified stage:  {STAGE}

DC Reason Code: {REASON_DSC}
Hot PO: {HOT_PO_FLAG}
Short Ship: {short_ship_pct}%

Generate:
  (1) root cause explanation in 2-3 sentences
  (2) recommended action
  (3) severity: HIGH / MEDIUM / LOW
```

El output del LLM debe:

- Identificar la etapa exacta (vendor, carrier, DC).
- Cuantificar el delay (X días / Y horas).
- Explicar si el `REASON_DSC` coincide o no.
- Mencionar agravantes (hot PO, short ship).
- Dar una acción concreta (contactar vendor, escalar a carrier, revisar capacidad DC).
- Asignar severidad: **HIGH** si hot PO + delay, **MEDIUM** si delay normal, **LOW** si borderline.

> El `REASON_DSC` no siempre es correcto — el LLM debe usar los timestamps como fuente de verdad y mencionar discrepancias con el reason code.

---

## 6. Criterios de evaluación

| Dimensión | Cómo medirla | Umbral | Tipo |
|---|---|---|---|
| **Stage Classification** | % de POs delayed donde la etapa clasificada coincide con el gap más grande en timestamps | > 80% | Requerido |
| **Reason Code Agreement** | % de POs donde tu clasificación coincide con el `REASON_DSC` | Reportar % | Requerido |
| **LLM Explanation Quality** | Revisar 20 POs: ¿menciona etapa correcta, cuantifica delay, recomienda acción viable? | 4/5 puntos | Requerido |
| **Severity Ranking** | POs con `HOT_PO_FLAG=Y` y delay > 3 días deben tener severity=HIGH | > 95% | Requerido |
| **Mismatch Analysis** | Documentar 5+ casos donde la clasificación computada discrepa del reason code y es más precisa | 5+ casos | Stretch |

---

## 7. Timeline sugerido

| Semana | Foco |
|---|---|
| **Sem 1** | Data pipeline + cleaning. Cargar el CSV, limpiar timestamps (nulls, orden incorrecto), validar. EDA: ¿cuántos POs tienen delay? Distribución por vendor/DC. |
| **Sem 2** | Clasificación por etapa. Implementar reglas que asignan vendor/carrier/DC. Comparar con `REASON_DSC`. Documentar matches vs mismatches. |
| **Sem 3** | LLM integration. Diseñar prompt, generar root cause explanations para todos los POs delayed. Asignar severidad. Primera evaluación. |
| **Sem 4** | Demo + evaluación final. Notebook/app interactivo: seleccionar PO → ver timeline, causa, explicación. Medir métricas. Presentar hallazgos. |

---

## 8. Stack técnico sugerido

- **pandas** — joins, cleaning, timestamp math.
- **Claude API (`claude-sonnet-4-6`)** — root cause explanations.
- **datetime / timedelta** — cálculos de gaps entre timestamps.
- **Jupyter Notebook** — exploración + demo interactivo.
- **GitHub** — versionado y entrega.

---

## 9. Entregables

1. **Presentación final** — slides + demo: seleccionar un PO delayed y ver la explicación del AI en vivo.
2. **Repositorio de código** — pipeline, reglas de clasificación, integración LLM, script de evaluación. Con README.
3. **Documentación técnica** — umbrales elegidos, lógica de clasificación, diseño del prompt, iteraciones y decisiones.
4. **Data artifacts** — CSV de input + CSV de output con: `PO_NBR`, `stage`, `severity`, `LLM explanation`, `recommended action`.
5. **Evaluación** — tabla de métricas + análisis de mismatches entre clasificación computada vs reason codes del DC.
6. **Hallazgos** — ¿dónde el AI es más preciso que la anotación humana? ¿Dónde falla? Recomendaciones para producción.

---

## 10. Contenido de este repo

| Archivo | Descripción |
|---|---|
| [`README.md`](README.md) | Este documento |
| [`po_root_cause_synthetic.csv`](po_root_cause_synthetic.csv) | Dataset sintético — 400 POs, 38 columnas |
| [`kickoff_po_root_cause.html`](kickoff_po_root_cause.html) | Presentación de kickoff (ES) |
| [`kickoff_po_root_cause_en.html`](kickoff_po_root_cause_en.html) | Presentación de kickoff (EN) |

---

**Mentor:** Supply Chain AI — MAS Team
**Modelo sugerido:** `claude-sonnet-4-6`
