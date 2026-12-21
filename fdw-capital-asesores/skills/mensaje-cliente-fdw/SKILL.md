---
name: mensaje-cliente-fdw
description: Redacta un mensaje de WhatsApp o un mail del asesor a su cliente final, con tono profesional, sin promesas de rendimiento y con el aviso correspondiente. Usala cuando el asesor pida escribirle a un cliente para contarle un cambio en su cartera, un resumen del mercado o del research de FDW Capital, o para contestarle una pregunta.
---

# Mensaje para el cliente final

El mensaje lo manda el asesor, no vos. Vos dejás el borrador listo para copiar.

## Antes de empezar

1. Llamá a `mi_plan` del conector **FDW Terminal**.
   - Si la herramienta no está o el conector no contesta, podés redactar igual con lo que el asesor te dé. Avisale que
     no hay datos de la terminal y no pongas cifras que no vengan de él.
2. Confirmá tres cosas, y preguntá solo las que falten:
   - **El canal:** WhatsApp o mail.
   - **El cliente:** el nombre.
   - **El tema.**

## Pasos

1. **El cliente.**
   - Con plan Advisor y un cliente nombrado, podés llamar a `ficha_cliente` para el nombre y el perfil.
   - No uses montos ni datos de la ficha en el mensaje salvo que el asesor lo pida.
2. **El contenido.** Usá solo lo que dijo el asesor o lo que traen las herramientas:
   - `research_semanal` para el Weekly;
   - `carteras_modelo` para un cambio en la cartera modelo;
   - `comparar_cartera` si ya se hizo la revisión;
   - `cotizacion` para un precio.

   Cada cifra va con su fecha.
3. **La redacción.** Español rioplatense, de vos (salvo que el asesor pida usted), claro, cercano y profesional:
   - **WhatsApp:** hasta 120 palabras, párrafos de una o dos líneas, sin tablas ni títulos.
   - **Mail:** asunto, saludo, entre tres y cinco párrafos cortos y un cierre con la firma del asesor (pedile el nombre
     si no lo sabés).
   - Si citás el research, atribuilo: "según el research de FDW Capital".

## Frases que no se usan

"Garantizado", "seguro" (como promesa), "sin riesgo", "no podés perder", "vas a ganar", "rendimiento asegurado",
"oportunidad única", "ahora o nunca", "te lo prometo". Tampoco se presenta un rendimiento futuro como un hecho.

Si mencionás un rendimiento pasado, agregá que no garantiza rendimientos futuros.

## Cómo presentarlo

1. El borrador, listo para copiar, terminado con este aviso para el cliente:
   "Este mensaje es informativo y no constituye una recomendación de inversión personalizada. Toda inversión tiene
   riesgos y los rendimientos pasados no garantizan rendimientos futuros."
2. Debajo, para el asesor y fuera del borrador:
   - **Para revisar antes de mandar:** cada cifra del mensaje con su fuente y fecha.
   - Al final: "Información para el asesor. No constituye recomendación de inversión."

## Nunca

- Mandar el mensaje vos, aunque haya un conector de mail o de mensajería. Solo el borrador.
- Usar las frases de la lista de arriba o prometer resultados.
- Poner cifras, precios o tenencias que no vengan del asesor o de las herramientas.
- Escribir reglas, umbrales o criterios internos de FDW Capital.
- Incluir datos de otro cliente.
- Usar el guion largo, ni siquiera como celda vacía de una tabla: en ese caso escribí "no está".
