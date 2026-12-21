# FDW Capital para Asesores

Plugin de FDW Capital para asesores financieros que usan la Terminal de FDW Capital. Trae seis flujos de trabajo listos
para pedirle a Claude, que trabajan con los datos de la terminal a través del conector FDW Terminal.

## Antes de instalarlo

Necesitás una suscripción vigente a la Terminal de FDW Capital con el conector de Claude (plan Pro Max o Advisor) y el
conector agregado en tu cuenta de Claude:

1. En la terminal, función CLAUDE, generá tu clave personal.
2. En Claude, en Ajustes, Conectores, agregá un conector personalizado llamado FDW Terminal con la URL
   `https://terminal.fdwcapital.com/mcp` y tu clave.
3. En Claude, en Personalizar, Plugins, Agregar, Agregar marketplace, pegá
   `https://github.com/frandiazwals/fdw-capital-plugin` y agregá FDW Capital para Asesores.
4. Probá en un chat nuevo: "¿Cómo empiezo con FDW?".

**Claude Team o Enterprise:** el conector lo agrega el administrador y la clave queda compartida por toda la
organización. Quien lo use ve los datos de la cuenta dueña de la clave, clientes incluidos. Para uso personal,
conectalo desde una cuenta individual.

Sin el conector y una suscripción vigente, las skills no pueden traer ningún dato.

## Qué trae

- **revision-cartera-fdw:** compara las tenencias de un cliente con la cartera modelo de su perfil y propone un
  rebalanceo gradual.
- **prep-reunion-fdw:** arma el brief para una reunión con un cliente.
- **mensaje-cliente-fdw:** redacta un mensaje de WhatsApp o mail para el cliente final.
- **alertas-mi-cartera:** cruza las alertas recientes de FDW Capital con tus tenencias y te dice qué clientes están
  afectados.
- **brief-semanal-fdw:** resume el Weekly Research de FDW Capital para reenviar o presentar.
- **onboarding-fdw:** te muestra qué podés hacer con tu plan y un caso de punta a punta.

Lo podés usar escribiendo lo que necesitás ("prepará la reunión con Juan Pérez") o eligiendo la skill con `/`.

## Datos

Las skills le piden a terminal.fdwcapital.com los datos de tu cuenta (carteras modelo, research, alertas y, en el plan
Advisor, tus clientes) con tu clave. Las tenencias que pegás en el chat se mandan a la terminal solo para compararlas con
una cartera modelo, y no se guardan salvo que lo pidas explícitamente. El plugin no guarda nada por su cuenta.

Todo lo que devuelve es información para el asesor. No constituye recomendación de inversión.
