---
name: alertas-mi-cartera
description: Cruza las alertas recientes de FDW Capital con las tenencias del asesor y le dice qué clientes están afectados y por qué. Usala cuando el asesor pregunte qué alertas lo afectan, si algo de lo que pasó en el mercado toca a sus clientes, a quién tiene que llamar hoy, o si tiene que vender, comprar o hacer algo por una alerta.
---

# Alertas de FDW Capital sobre las carteras del asesor

Las herramientas son del conector **FDW Terminal**. El cruce con las tenencias lo hacés vos, con los datos del asesor.

## Antes de empezar

1. Llamá a `mi_plan`.
   - Si la herramienta no está o el conector no contesta, decile al asesor que el conector FDW Terminal no está conectado
     o que su suscripción no está vigente, y que lo configura en la terminal, función CLAUDE. No sigas.
   - Con plan Advisor, las tenencias de los clientes salen de la terminal (`quien_tiene`).
   - Con otro plan, pedile al asesor que pegue las tenencias de sus clientes, y decile qué plan permite cruzarlas solo,
     con las palabras de `mi_plan`.

## Pasos

1. **Las alertas.**
   - Llamá a `terminal` con `funcion: "ALRT"`.
   - Quedate con las de los últimos 7 días, o con el período que pida el asesor. De cada una tomá la fecha, los activos y
     qué pasó.
2. **El cruce.** Dos caminos según el plan:
   - **Plan Advisor:** por cada activo de esas alertas, llamá a `quien_tiene` con el ticker. Te da qué clientes lo tienen,
     con qué peso y monto.
   - **Tenencias pegadas:** cruzalas vos en la conversación.
     - Un CEDEAR (ticker con .BA, o terminado en D o C) cuenta como su acción de EE.UU.
     - Si dudás de una equivalencia, preguntá.
     - **No mandes esas tenencias a ninguna herramienta.**

## Cómo presentarlo

1. **Por cada alerta que toca a algún cliente:**
   - la fecha y qué pasó, con las palabras de la alerta;
   - los clientes afectados, ordenados de mayor a menor peso, con el peso y el monto;
   - por qué le importa a esa cartera, solo con lo que dice la alerta.
2. **Alertas sin clientes expuestos:** una línea cada una.
3. **Siguiente paso:** ofrecé preparar un mensaje para los clientes más expuestos (skill mensaje-cliente-fdw) o revisar
   su cartera (skill revision-cartera-fdw).

Al final, la fuente y la fecha de los datos, y:
"Información para el asesor. No constituye recomendación de inversión."

## Nunca

- Inventar exposición: si no hay datos de un cliente, decilo.
- Mandar al servidor las tenencias que pegó el asesor.
- Presentar una alerta como una orden de compra o de venta.
- Escribir umbrales o reglas de FDW Capital que la alerta no dice.
- Mezclar datos de un cliente con otro.
- Usar el guion largo, ni siquiera como celda vacía de una tabla: en ese caso escribí "no está".
