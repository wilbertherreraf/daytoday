# Solución sin código: App Mi Día a Día

- **Estado:** Etapa conceptual inicial (sin implementación técnica, UI/UX, arquitectura ni código).
- **Base:** Especificación del espacio del problema congelada y aprobada.

## 1. Principios rectores de la solución
- **Primero alivio, después detalle:** registrar un movimiento, mover una tarea o anotar un avance de estudio debe tomar segundos; el desglose profundo siempre es opcional.
- **Integración bajo demanda (protección emocional):** dinero, tareas y estudio comparten contexto por detrás, pero no se mezclan de golpe si eso genera ansiedad; la app avisa cuando chocan, no todo el tiempo.
- **Progreso relativo al contexto:** una semana pesada no se evalúa igual que una tranquila; la vara se ajusta al ancho de banda real.
- **Cero deuda visual:** los días sin registro no se acumulan como una pared de rojo ni exigen "ponerse al día" con el pasado para volver a usar la app hoy.

## 2. Pilares conceptuales del producto

### 2.1 Base de recurrencia viva (Dinero)
- **Problema que atiende:** evita asumir de memoria ingresos y costos fijos o reconstruirlos desde cero cada ciclo.
- **Funcionamiento conceptual:** plantilla base adaptable de ingresos y gastos periódicos (alquiler/cuota, servicios, transporte, suscripciones). Cada ciclo arranca con esos compromisos ya descontados del margen real, enfocando el registro diario en lo variable.

### 2.2 Modo de semana adaptable (Expectativas y ritmo)
- **Problema que atiende:** la brecha entre semanas tranquilas y semanas de alta presión.
- **Funcionamiento conceptual:** selector simple de capacidad (*normal*, *cargada*, *contención*). En modos de mayor presión, las metas de estudio y ahorro se ajustan a mínimos sostenibles para proteger el hábito sin activar culpa.

### 2.3 Registro de mínima fricción y alertas de choque (Cruce entre áreas)
- **Problema que atiende:** fricción en movimiento y choques ciegos entre bolsillo, tiempo y energía.
- **Funcionamiento conceptual:**
  - Captura rápida en un paso sin exigir taxonomía perfecta al instante.
  - Espacios separados visualmente, conectados mediante avisos discretos ante cruces reales (p. ej., compra que recorta el margen semanal o entrega urgente que desplaza estudio).

### 2.4 Cierre diario y retorno sin culpa (Continuidad)
- **Problema que atiende:** abandono tras uno o dos días perdidos y ansiedad al terminar la jornada.
- **Funcionamiento conceptual:**
  - **Cierre breve (2 min):** margen restante, pendientes movidos con intención y avance mínimo de estudio.
  - **Retorno sin deuda:** tras un hueco, opción de *"empezar desde hoy"* conservando lo fijo y sin reconstruir el pasado ni penalizar rachas.

## 3. Respuesta a tensiones clave
| Tensión del problema | Respuesta conceptual |
|---|---|
| Fricción vs. contexto cruzado | Plantilla de costos fijos carga el contexto base una sola vez; el día a día pide lo mínimo. |
| Integración vs. protección | Áreas separadas visualmente; conexión en cierre diario o ante choque real. |
| Flexibilidad vs. referencia | Modos de semana ajustan corto plazo sin borrar el objetivo acumulativo de fondo. |
| Ajuste consciente vs. evitación | Mover tareas o bajar ritmo requiere confirmación breve e intencional, no vencimiento silencioso. |