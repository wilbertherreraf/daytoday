# Especificación Conceptual Consolidada: App Mi Día a Día (v1.3 sin código)

- **Estado:** Falseable, depurada y consolidada (sin pantallas, UI/UX, arquitectura ni código).
- **Usuario objetivo (v1):** Estudiantes o trabajadores jóvenes con ingresos variables/irregulares y agendas partidas que abandonan apps de control por culpa o rigidez, y que ya tienen al menos 1 compromiso fijo y 1 objetivo de estudio/entrega en el mes.
- **Tesis del MVP:** Un andamio ligero con recurrencia, modos adaptables, captura mínima y cierre sin culpa reduce el abandono tras desvíos en dinero, tareas y estudio.

## 1. Glosario operativo y desambiguación
Cada término tiene un único sentido y un límite verificable (se elimina la sobrecarga de "ancla" y "tramo"):

| Término | Definición operativa | Límite / umbral verificable |
|---|---|---|
| **Cadencia** | Periodicidad de una recurrencia (semanal, quincenal, mensual). | Regla de repetición de la plantilla. |
| **Compromiso fijo** | Ingreso o gasto recurrente con fecha conocida. | *Fijo duro* (contractual/obligatorio) o *estimado*. |
| **Riesgo de quiebre** | Compromiso fijo no cubierto por saldo/margen disponible. | *Inminente* (`<= 24 h`, puede interrumpir foco) o *próximo* (`24–48 h`, encola). |
| **Reserva protegida** | Dinero apartado para emergencias o pagos fijos futuros. | Excluida del margen diario salvo decisión explícita. |
| **Piso de seguridad** | Margen mínimo aceptable por día/ventana antes de alertar. | Por defecto: `15%` del margen variable diario proyectado; si margen `<= 0`, pasa a `0` y prioriza liquidez/quiebres. |
| **Ventana de choque** | Lapso de evaluación de conflictos. | Jornada actual (tareas/estudio); `7 días` móviles (dinero, incluso en ciclos mensuales). |
| **Bloque protegido** | Franja reservada para estudio o tarea crítica. | Exige fecha, hora de inicio y duración mínima (`>= 25 min`). |
| **Invasión horaria** | Solapamiento entre dos *bloques protegidos* de ejes distintos (estudio y tarea crítica). | Requiere fecha, hora de inicio y duración `>= 25 min` en ambos; una tarea sin bloque horario no dispara choque. |
| **Marcador de hilo** | Último punto de estudio + *frase de arranque* opcional (1 línea). | No sustituye el bloque ni bloquea el cierre si falta. |
| **Pausa declarada** | Marca explícita de `1` toque que sustituye al mínimo de retención de estudio del bloque/día. | Exime del mínimo de estudio sin contar como bloque vencido. |
| **Rebote** | Tarea con `>= 2` movimientos sin cierre. | Movimiento = reprogramar fecha comprometida o enviar a cola en espera; no cuentan edición de título, nota o prioridad. Se limpia al completar o archivar. |
| **Eje tensionado** | Estado observable de un eje que alimenta el cruce triple. | Dinero: margen bajo *piso de seguridad*. Tareas: al menos `1` tarea en *rebote*. Estudio: *bloque protegido* de hoy vencido sin registro de estudio ni *pausa declarada*. |
| **Ciclo operativo** | Periodo de referencia del usuario. | Por defecto: `7 días` o quincena de cobro. |
| **Hueco / inactividad** | Ausencia de registros. | `>= 2` días calendario (métrica base de retorno); `>= 3` días = *bache operativo*. |
| **Ventana puente** | Tramo de salida tras retorno o salida de *contención*. | `2` días calendario (fecha de activación y día siguiente), sin tope por ciclo. Días excluidos de cierre omitido y de la métrica de adhesión. Dos ventanas consecutivas = señal de bache (v1.1), sin bloquear el retorno. |
| **Época** | Corte histórico tras cambio estructural (v1.1). | Archivo de lectura; no gobierna reglas actuales. |
| **Etapa cargada / bache** | *Cargada* sostenida = alta demanda activa. *Bache* = caída de continuidad. | Bache: `>= 3` días sin registro, `>= 50%` de cierres omitidos en un ciclo o `>= 2` ventanas puente consecutivas. |

## 2. Invariantes del sistema (reglas únicas)
- **No-culpa y cero deuda visual:** las ausencias son tramos en silencio, no rachas rotas ni deuda acumulada; nunca se exige reconstruir el pasado.
- **Memoria vs. regla activa:** el historial se conserva como referencia, pero nunca gobierna como exigencia vigente.
- **No-autonomía reactiva:** el sistema nunca reescribe metas ni cambia modos en silencio; el defecto de un toque en alertas/cierres es **neutro o conservador** (*mantener / posponer al cierre*).
- **Protección de foco:** los tres ejes comparten contexto por detrás, pero no interrumpen bloques activos salvo *riesgo de quiebre inminente* (`<= 24 h`).

## 3. Plantilla inicial de recurrencia (base mínima)
- **Campos mínimos (4):** concepto, sentido (ingreso/salida), monto de referencia (acepta rango con punto medio o borrador *por confirmar*) y cadencia.
- **Campos opcionales (ocultos por defecto):** cuenta/origen, flexibilidad y nota de choque.
- **Operación:** activación selectiva (ingreso base + 2–3 salidas pesadas), actualización por excepción al abrir ciclo y desacoplo del marcado diario.

## 4. Modelo mínimo de tiempo, estudio y captura en un paso
- **Cálculo de margen diario:** `(ingreso base − compromisos fijos del ciclo − reservas protegidas) / días restantes del ciclo`.
- **Captura sin fricción:** texto libre o un dato (ej. `"café 18"`, `"leer cap 4"`), con inferencia de eje y estado *borrador sin clasificar*. **Captura válida** = completada en `<= 15 s` sin categoría previa obligatoria.
- **Choques de estudio:** *Tareas ↔ Estudio* solo se disparan si existe *bloque protegido* con fecha, hora de inicio y duración mínima.

## 5. Modos y matriz operativa
Cadencia: **diario-adaptable con ancla semanal** (confirmación matinal de excepción temporal; cambio de base al cerrar ciclo o por *cruce triple* confirmado).

| Eje | Modo Normal | Modo Cargada | Modo Contención |
|---|---|---|---|
| **Dinero** | Margen variable proyectado; *ritmo excesivo* si gasto `> 120%` del ritmo lineal esperado. | Base fija intacta; menor margen diario sugerido para absorber picos sin tocar reservas. | Congela metas no esenciales del tramo; prioriza liquidez mínima y quiebres fijos. |
| **Tareas** | Carga estándar; *rebote* tras `>= 2` movimientos sin cierre. | Limita entradas no críticas; exige fecha o motivo al mover. | Núcleo de supervivencia (1–2 ítems); resto a cola en espera. |
| **Estudio** | Bloques regulares y ritmo acumulado. | Bloques más cortos conservando el hilo. | Mínimo de retención (micro-revisión o pausa declarada); conserva marcador. |
| **Cierre y retorno** | Balance estándar (~2 min). | Enfocado en *trade-offs* conscientes. | Cierre ultrabreve; salida con *ventana puente* de 2 días. |

## 6. Flujo diario (mañana, movimiento, cierre)
1. **Mañana:** confirmar si hay excepción temporal al modo, leer margen variable y *bloque protegido*, recolocar pendientes con intención.
2. **En movimiento:** captura en `<= 15 s`, aislamiento en foco activo y alertas según precedencia.
3. **Cierre:** síntesis breve (*qué cambió hoy*, margen restante, estado de tareas y marcador de estudio/pausa) y apagado sin deuda.

## 7. Alertas de choque: precedencia, filtros y ciclo de vida

### 7.1 Ejes tensionados
- **Dinero:** margen disponible bajo el *piso de seguridad* (ya existe la condición de alerta de dinero).
- **Tareas:** al menos una tarea en *rebote* (`>= 2` movimientos sin cierre; ver glosario).
- **Estudio:** un *bloque protegido* de hoy ya terminó sin registro de estudio ni *pausa declarada*.
- La tensión es un estado interno: no implica una alerta visible.

### 7.2 Precedencia (mayor a menor)
1. **Riesgo de quiebre** (`<= 48 h` y no cubierto): el *inminente* (`<= 24 h`) puede interrumpir foco y se muestra incluso en retorno, *ventana puente* o *contención*; el *próximo* (`24–48 h`) espera en cola y solo puede mostrarse en el siguiente punto de control fuera de retorno o *ventana puente*. Si pasa a inminente, escala; si queda cubierto, se descarta.
2. **Cruce triple:** 2 ejes tensionados + movimiento relevante en el tercer eje (dinero: gasto `>= 15%` del margen diario proyectado; tareas/estudio: crear o mover un *bloque protegido* de `>= 25 min` o mover una tarea que invada un bloque). Si los tres ejes ya están tensionados, la condición ya se cumple. Sugiere `normal → cargada` o `cargada → contención`; en `contención`, congela `1` ítem no esencial (que no sea compromiso fijo ni bloque protegido). Toda sugerencia es confirmable con defecto **mantener**; nunca cambia modo o base en silencio.
3. **Choque entre ejes:** dinero bajo *piso de seguridad* o *invasión horaria* de *bloque protegido*.
4. **Avisos secundarios:** suprimidos en retorno, *ventana puente* y *contención*.

### 7.3 Invasión horaria y rebote
- **Invasión horaria:** hay choque solo cuando dos *bloques protegidos* de ejes distintos se solapan en fecha/hora o cuando se mueve un bloque de tarea dentro de uno de estudio. Una tarea con solo título, fecha límite o prioridad no dispara choque horario.
- **Movimiento de tarea:** reprogramar la fecha comprometida o enviar la tarea a la cola en espera. No cuentan editar título, nota o prioridad.
- **Rebote:** al segundo movimiento sin cierre; es una marca neutral que se mantiene hasta completar o archivar la tarea.

### 7.4 Cola, reaparición y resolución
- **Tope:** máximo **1 alerta activa visible**; el resto queda en cola silenciosa por precedencia.
- **Liberación:** al resolver la visible, la siguiente no aparece de inmediato; se libera en el siguiente punto de control (mañana o cierre) solo si sigue vigente. Las obsoletas se descartan.
- **Foco activo:** las alertas no inminentes se difieren al cierre o cambio de contexto.
- **Retorno y ventana puente:** solo puede mostrarse el *riesgo de quiebre inminente*; cruce triple, choque entre ejes y avisos secundarios se evalúan en silencio y se encolan para el primer punto de control tras la ventana (máximo 1 vigente).
- **Reaparición:** una alerta no vuelve en la misma *ventana de choque* salvo cambio `>= 20%` en el monto original, cambio `>= 20%` en la duración del bloque, cambio de hora de inicio que altere el solapamiento, o que la condición se resuelva y se reabra.
- **Decidir:** *aceptar* (asumir el trade-off y cerrar), *diferir* (reprogramar al cierre o momento elegido; cuenta como decisión, no genera alerta nueva y su recheck no cuenta como reaparición) o *recortar* (aplicar una reducción concreta). **Descartar** = cerrar sin elegir salida; se registra en la matriz si ocurre `>= 3` veces en un ciclo.

## 8. Retorno tras huecos y recalibración de base
- **Retorno (v1):** se activa tras `>= 2` días calendario sin registros ni cierres. Apertura neutra → confirmar modo o excepción temporal → *"empezar desde hoy"* (conserva plantilla y marcador; no reconstruye el pasado) → `1` gesto breve → *ventana puente*.
- **Ventana puente:** `2` días calendario (fecha de retorno y día siguiente); también se activa al confirmar la salida de *contención*. Sin tope por ciclo: el retorno siempre está disponible. Solo puede mostrarse el *riesgo de quiebre inminente*; el resto se encola según la sección 7. No exige metas completas: captura mínima y cierre ultrabreve. Sus días no cuentan como cierre omitido ni entran en la métrica de adhesión al cierre; se reportan aparte.
- **Baches:** dos *ventanas puente* consecutivas se registran como señal de bache para la recalibración de v1.1, sin bloquear el retorno.
- **Recalibración (v1.1):** ante *baches* sostenidos, consulta neutra para cerrar con **época**, editar recurrencia por excepción, **archivar (reversible en 1 paso)** la cola y calibrar `1` ciclo operativo.

## 9. Alcance v1 vs. v1.1 y regla de corte
- **MVP v1:** plantilla mínima, 3 modos, captura `<= 15 s`, alertas con precedencia, cierre breve y retorno *"empezar desde hoy"*.
- **v1.1 (diferido):** *épocas* y archivo reversible de cola (no bloquea pruebas `<= 2` semanas).
- **Fuera del alcance:** sincronización bancaria/calendarios/plataformas, analítica/proyecciones avanzadas, gamificación/rachas, funciones sociales y automatización predictiva.
- **Regla de corte:** si no ayuda a confirmar o refutar el abandono tras una semana desigual, se pospone.

## 10. Protocolo de prueba falseable (v1)
- **Semana desigual:** al menos 1 de: (a) `>= 1` examen/entrega/turno extra no previsto; (b) desvío de gasto variable `>= 25%`; o (c) `>= 2` días sin registro. Solo entran al denominador quienes vivan `>= 1` semana desigual.
- **Abandono:** `7` días corridos sin registros ni cierres (sin retorno posterior) o baja explícita.
- **Cohorte y censura:** `12–15` usuarios durante `14` días (o `21` en quincena). Huecos iniciados tras el día `7` se reportan como *censurados* para retorno a 7 días.
- **Métricas y umbrales:**
  - *Retorno tras hueco* (huecos censurados): meta `>= 60%`.
  - *Adhesión al cierre* (solo cierres completos; "sin cierre" va aparte; días de *ventana puente* excluidos del denominador y reportados aparte): `>= 55%` en semana 2 (`>= 1` registro/cierre entre días 8 y 14).
  - *Captura sin fricción:* `>= 70%` de entradas en `<= 15 s` sin categoría previa.
  - *Confirmación vs. falsación:* confirma si retorno `>= 60%` y abandono `< 25%`; refuta si retorno `< 40%` o abandono `> 50%` (comparado contra línea base histórica o control libre).

| Indicador | Señal de que funciona | Señal de alerta |
|---|---|---|
| **Retorno tras hueco** | Vuelve con *"empezar desde hoy"* sin borrar historial. | Desaparece tras el primer bache sin reenganchar. |
| **Modos** | Cambia en picos y sale con *ventana puente* de 2 días. | Inmovilidad total o alternancia sin criterio. |
| **Cierre diario** | Completa cierres breves sostenidos. | Omite o abandona cierres de forma recurrente. |
| **Captura** | `>= 70%` en `<= 15 s` sin categoría previa. | Parálisis por taxonomía. |
| **Alertas** | Resuelve con *trade-off* consciente. | Descarta sin decidir `>= 3` veces en un ciclo. |
| **Recurrencia** | Ajusta solo excepciones al abrir ciclo. | Abandona o vacía la plantilla. |
| **Estudio** | Retoma desde el *marcador de hilo*. | Reinicia desde cero tras pausas. |

## 11. Riesgos de v1 y mitigaciones acopladas

| Tipo | Riesgo | Mitigación efectiva en v1 |
|---|---|---|
| **Simplicidad** | Competir peor que una nota suelta. | Síntesis *"qué cambió hoy"* en el cierre. |
| **Simplicidad** | Ceguera ante goteos graduales. | Evaluar acumulado en *ventana de choque* de 7 días. |
| **Simplicidad** | Baja confianza en el margen. | Etiquetar estimaciones/borradores y *reservas protegidas*. |
| **Simplicidad** | Pérdida de hilo académico. | *Marcador de hilo* con frase opcional (no bloqueante). |
| **Peso** | Fatiga por decisiones constantes. | Defecto neutro/conservador y cola silenciosa (tope 1). |
| **Peso** | Evitación disfrazada de autocontrol. | *Ventana puente* finita (`2` días) que no bloquea *riesgo de quiebre* ni captura; dos ventanas consecutivas se registran como señal de bache para v1.1 sin bloquear el retorno. |
| **Peso** | Complejidad taxonómica visible. | Exponer solo modos y retorno; ocultar capas/umbrales. |
| **Peso** | Fricción al abrir ciclo. | Botón único de *"ajustar base de hoy"* sobre plantilla previa. |