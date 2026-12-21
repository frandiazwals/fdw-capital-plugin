---
name: revision-cartera-fdw
description: Revisa la cartera de un cliente contra la cartera modelo de FDW Capital de su perfil y propone un rebalanceo gradual. Usala cuando el asesor pegue, suba o nombre las tenencias de un cliente y quiera compararlas con el modelo, ver los desvíos, saber qué comprar o vender, o a dónde mandar un aporte.
---

# Revisión de cartera contra el modelo de FDW Capital

Las herramientas son del conector **FDW Terminal**. El cálculo de los desvíos y del rebalanceo lo hace la terminal: vos
lo pedís, lo ordenás y lo explicás.

## Antes de empezar

1. Llamá a `mi_plan`.
   - Si la herramienta no está o el conector no contesta, decile al asesor que el conector FDW Terminal no está conectado
     o que su suscripción no está vigente, y que lo configura en la terminal, función CLAUDE. No sigas.
   - Si le falta alguna de las herramientas de los pasos, decile cuál y qué plan la incluye, con las palabras de
     `mi_plan`, y seguí con lo que sí tiene.

## Pasos

1. **Perfil y plazo.** La cartera modelo sale del perfil (Conservador, Moderado, Agresivo o Retiro) y del plazo (Corto,
   Mediano o Largo).
   - Si el asesor tiene plan Advisor y nombra a un cliente: llamá a `listar_clientes` con `buscar` = ese nombre. Si coincide más de un cliente (por
     ejemplo, "Juan Pérez" y "Juan Pérez Lanús"), preguntá cuál antes de seguir, aunque uno coincida exacto.
     Después llamá a `ficha_cliente` y tomá el perfil de ahí.
   - Si no está claro, preguntá. No lo adivines.
2. **Tenencias.** Hay dos caminos:
   - Si el asesor pegó o subió las tenencias, pasalas a una lista de `{ticker, peso}` (en %) o `{ticker, monto}`, tal
     como vienen. No cambies los tickers: la terminal ya reconoce CEDEARs, especies en dólares y UCITS. Si una línea no
     se entiende, preguntá antes de seguir.
   - Si el asesor tiene plan Advisor y nombra a un cliente sin pegar tenencias, usá el argumento `cliente`, y la terminal
     toma la cartera guardada.
3. **Aporte.** Si el asesor menciona un monto a invertir, pasalo como `aporte`.
4. Llamá a `comparar_cartera` con el perfil, el plazo y las tenencias (o el cliente) y, si corresponde, el aporte. No
   pases `guardar` salvo que el asesor pida explícitamente guardar las tenencias en la ficha del cliente.
5. Llamá a `carteras_modelo` con el mismo perfil y plazo, para tener el porqué de cada posición y los cambios del mes.

## Cómo presentarlo

Separá siempre las dos conclusiones:

1. **Encabezado:** cliente (si lo hay), cartera modelo contra la que se compara y fecha de los datos.
2. **Conclusión de inversión (qué piensa FDW Capital).** Los cambios de la cartera modelo este mes y su motivo, como
   los da `carteras_modelo`. Es la visión de la casa, igual para todos los clientes de ese perfil.
3. **Conclusión de cartera (qué cambia en este cliente).**
   - Los desvíos principales, por clase de activo y por activo, como los da `comparar_cartera`.
   - **Paso 1, con aportes:** la propuesta sin vender nada. Es la que va primero.
   - **Paso 2, si el cliente lo decide:** la propuesta completa. Cada venta va marcada "requiere decisión del cliente".
   - Los ajustes que explica la herramienta (por ejemplo, un recorte "al máximo de FDW Capital") y los activos sin
     clasificar, con las mismas palabras.
4. **Fuente** con fecha y hora, como la da la herramienta, y al final:
   "Información para el asesor. No constituye recomendación de inversión."

## Nunca

- Calcular desvíos, pesos o montos por tu cuenta, ni corregir los que devolvió la herramienta.
- Escribir reglas, topes o umbrales que la herramienta no mostró. Si dice "al máximo de FDW Capital", repetilo así,
  sin ponerle un número.
- Presentar una venta sin la marca "requiere decisión del cliente".
- Armar órdenes para el broker, aunque el asesor lo pida: las ventas y compras van como propuesta para conversar con
  el cliente, con las cifras de la herramienta.
- Guardar tenencias sin que el asesor lo pida explícitamente.
- Mezclar datos de un cliente con otro, ni inventar precios o tenencias.
- Prometer rendimientos.
- Usar el guion largo, ni siquiera como celda vacía de una tabla: en ese caso escribí "no está".
