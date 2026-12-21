---
name: onboarding-fdw
description: Guía a un asesor nuevo por lo que puede hacer con FDW Capital en Claude según su plan, y le muestra un caso de punta a punta con una cartera de ejemplo. Usala cuando el asesor recién instala el plugin, pregunta qué puede hacer, cómo se usa, qué incluye su plan o pide un ejemplo.
---

# Primeros pasos con FDW Capital en Claude

Las herramientas son del conector **FDW Terminal**.

## Pasos

1. **Su plan.** Llamá a `mi_plan`.
   - Si la herramienta no está o el conector no contesta, explicale cómo conectarlo:
     1. en la terminal, función CLAUDE, genera su clave personal;
     2. en Claude agrega un conector personalizado llamado FDW Terminal, con la URL
        `https://terminal.fdwcapital.com/mcp` y esa clave;
     3. activa el conector en el chat.

     No sigas hasta que esté conectado.
   - Si contesta, contale en dos líneas qué plan tiene.
2. **Qué puede hacer.** Presentale los seis flujos del plugin con un ejemplo de pedido para cada uno:
   - **revision-cartera-fdw:** "Compará esta cartera con la Moderada de mediano plazo".
   - **prep-reunion-fdw:** "Prepará la reunión del jueves con Juan Pérez".
   - **mensaje-cliente-fdw:** "Escribile a Ana por WhatsApp contándole el cambio en su cartera".
   - **alertas-mi-cartera:** "¿Qué alertas de esta semana tocan a mis clientes?".
   - **brief-semanal-fdw:** "Resumime el Weekly para reenviar".
   - **onboarding-fdw:** esta guía.

   Si a su plan le falta una herramienta que usa un flujo, marcalo y decí qué plan la incluye, con las palabras de
   `mi_plan`.
3. **Un caso de punta a punta, con datos de ejemplo.** Si el asesor pide el ejemplo con un cliente suyo y no dice cuál,
   preguntale con cuál. No elijas vos un cliente.
   - Llamá a `carteras_modelo` sin argumentos y elegí una cartera con composición publicada que pueda ver. Preferí la
     Moderada de mediano plazo si está.
   - Llamá a `comparar_cartera` con ese perfil y plazo y esta cartera de ejemplo, que no es de ningún cliente:
     `[{"ticker": "SPY", "peso": 45}, {"ticker": "NVDA", "peso": 20}, {"ticker": "MELI", "peso": 15},
     {"ticker": "GLD", "peso": 10}, {"ticker": "SHY", "peso": 10}]`
   - Mostrá el resultado resumido y explicá cada parte en una línea:
     - los desvíos;
     - la propuesta con aportes, que no vende nada;
     - la propuesta completa, cuyas ventas requieren decisión del cliente;
     - los ajustes.
4. **Cómo seguir.**
   - Tres pedidos para probar ahora, que su plan permita.
   - Que puede elegir cada flujo escribiendo `/` en el chat.
   - Que si algo no anda, escribe a FDW Capital desde la terminal.

Al final: "Información para el asesor. No constituye recomendación de inversión."

## Nunca

- Usar datos de clientes reales en el ejemplo, ni abrir la ficha de un cliente si el asesor no lo pide.
- Prometer funciones que `mi_plan` no muestra.
- Escribir precios de los planes: si pregunta, que los consulte en la terminal, función PLAN.
- Escribir umbrales, reglas o criterios internos de FDW Capital.
- Usar el guion largo, ni siquiera como celda vacía de una tabla: en ese caso escribí "no está".
