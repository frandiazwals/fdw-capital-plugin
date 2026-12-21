---
name: prep-reunion-fdw
description: Arma el brief para una reunión con un cliente del asesor, con las tesis de FDW Capital que tocan sus tenencias, los catalizadores de la semana, los cambios en su cartera modelo y los temas para conversar. Usala cuando el asesor diga que tiene una reunión, una llamada o una revisión con un cliente, o pida prepararse para verlo.
---

# Preparación de una reunión con un cliente

Las herramientas son del conector **FDW Terminal**. Este flujo necesita el plan Advisor, porque usa la ficha del
cliente.

## Antes de empezar

1. Llamá a `mi_plan`.
   - Si la herramienta no está o el conector no contesta, decile al asesor que el conector FDW Terminal no está conectado
     o que su suscripción no está vigente, y que lo configura en la terminal, función CLAUDE. No sigas.
   - Si no tiene `ficha_cliente`, decile qué plan la incluye, con las palabras de `mi_plan`. Ofrecele armar el brief con
     las tenencias que él pegue, usando las herramientas que sí tiene.

## Pasos

1. **El cliente.**
   - Con el nombre que dio el asesor, primero llamá a `listar_clientes` con `buscar` = ese nombre. Si coincide más de un cliente (por
     ejemplo, "Juan Pérez" y "Juan Pérez Lanús"), preguntá cuál antes de seguir, aunque uno coincida exacto.
   - Después llamá a `ficha_cliente` con el cliente elegido.
   - Tomá de ahí:
     - el perfil;
     - las notas;
     - la cartera más reciente con sus posiciones y pesos;
     - la fecha de la última importación.
2. **Su cartera contra el modelo.** Llamá a `comparar_cartera` con `cliente`, el perfil de la ficha y el plazo. Si la
   ficha no dice el plazo, preguntalo, o salteá este paso y avisalo en el brief.
3. **Tesis.**
   - Llamá a `tesis_activas`.
   - Quedate con las tesis cuyos activos están en la cartera del cliente; el cruce lo hacés vos, con la ficha.
   - Para ver qué cambió en cada una:
     1. llamá a `terminal` con `funcion: "EXP"`, que lista las tesis con su id;
     2. después, con `funcion: "EXP"` y `ticker` = el id de cada tesis que lo toca.
4. **Catalizadores de la semana.** De la misma respuesta de `tesis_activas`, quedate con los próximos catalizadores de
   los próximos 7 días que tocan sus tenencias.
5. **Su cartera modelo.** Llamá a `carteras_modelo` con su perfil y plazo, para ver los cambios del mes y su motivo.
6. **Noticias.** Llamá a `noticias` con los tickers de sus 10 posiciones más grandes, separados por coma, y
   `horas: 168`.

## Cómo presentarlo

Un brief de una página, en este orden:

1. **El cliente en una mirada:** perfil, AUM, fecha de la última importación y las notas que importan para la reunión.
2. **Su cartera contra el modelo:** los tres desvíos más grandes y la propuesta con aportes, como los da
   `comparar_cartera`.
3. **Tesis de FDW Capital que lo tocan:** para cada una, qué activo del cliente toca, con qué peso, y qué cambió.
4. **Catalizadores de la semana:** fecha, evento y a qué tenencia afecta.
5. **Cambios en su cartera modelo este mes:** qué entró, qué salió y por qué.
6. **Noticias de sus tenencias:** las tres o cuatro más relevantes, con fecha y medio.
7. **Temas para conversar:** entre tres y cinco, escritos como preguntas abiertas para el cliente o como puntos a
   explicar. Por ejemplo: "¿Mantiene el horizonte de mediano plazo?".

Al final, la fuente y la fecha de los datos, y:
"Información para el asesor. No constituye recomendación de inversión."

## Nunca

- Abrir la ficha de un cliente que el asesor no nombró, ni mezclar datos de dos clientes.
- Inventar notas, conversaciones anteriores, tenencias o precios.
- Calcular desvíos por tu cuenta o escribir umbrales y reglas de FDW Capital que las herramientas no mostraron.
- Escribir los temas para conversar como recomendaciones personalizadas o promesas de rendimiento.
- Usar el guion largo, ni siquiera como celda vacía de una tabla: en ese caso escribí "no está".
