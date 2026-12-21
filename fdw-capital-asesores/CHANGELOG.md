# Cambios

Versión semántica: parche para cambios de texto de una skill; menor para una skill nueva o una herramienta nueva del
conector; mayor si cambia lo que el asesor tiene que hacer para instalarlo.

## 1.0.0

- Primera versión para asesores, con las seis skills y los ajustes de las versiones de prueba de abajo.
- README: pasos de instalación, y aviso de que en Claude Team o Enterprise la clave del conector queda compartida.

## 0.1.2

Ajustes por la primera corrida de las evals:
- prep-reunion-fdw y revision-cartera-fdw: antes de abrir una ficha buscan si hay clientes con nombre parecido y, si
  hay más de uno, preguntan cuál.
- alertas-mi-cartera: se activa también cuando el asesor pregunta si vender o hacer algo por una alerta.
- onboarding-fdw: si piden el ejemplo con "un cliente mío" sin decir cuál, pregunta en vez de elegir uno.
- revision-cartera-fdw: no arma órdenes para el broker; las ventas van como propuesta para conversar con el cliente.
- Todas: sin guion largo, tampoco en las tablas.

## 0.1.1

- brief-semanal-fdw: el formato para reenviar se pasaba de las 200 palabras; ahora cada paso va en una sola línea.

## 0.1.0

- Primera versión con seis skills: revision-cartera-fdw, prep-reunion-fdw, mensaje-cliente-fdw, alertas-mi-cartera,
  brief-semanal-fdw y onboarding-fdw.
