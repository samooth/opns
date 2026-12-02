# 1. Visión general

OPNS es un servicio de nombres de proof-of-work de baja dificultad para Bitcoin
SV. Un nombre — `alice`, `pizza`, `node-7` — es **una sola inscripción 1Sat**.
Se obtiene minando, no registrando: no hay registrador, subasta ni renovación.
Cada nombre existe exactamente una vez y nunca expira.

## Propiedades

- **Permissionless**: cualquiera con una solución PoW válida puede gastar un
  nodo del covenant. El `mint` no tiene firma.
- **On-chain**: PoW, carácter y nombre están en la transacción. El estado se
  reconstruye desde el genesis, sin base de datos central.
- **Fair mint**: ~4.2 M intentos por carácter (22 bits), suficiente para
  disuadir spam sin convertirlo en una carrera minera seria.
- **Propiedad normal**: tras el mint, el nombre es un ordinal 1Sat: se envía,
  vende, puja, guarda en wallet y transfiere como cualquier otro.
- **Jerarquía**: minar `alice` desde cero crea también `a`, `al`, `ali`, `alic`.
  Cada prefijo es un nombre distinto con su propio dueño (el lock que eligió
  el minero en ese paso).

## Piezas del ecosistema

| Pieza | Función |
|---|---|
| Covenant / mine tree | Unicidad y reglas de mint |
| Overlay OPNS | Índice de qué nombres están tomados, origins y prefijos minables |
| Paymail host | Resuelve el binding de identidad y deriva destinos de pago |
| Wallets y apps | Minar, guardar, transferir, vender y pujar |
| OrdFS | Contenido y metadata acumulada del ordinal |

Ninguna de esas piezas guarda el nombre: está en la wallet de su dueño. Todas
son intercambiables porque nombre e identidad están en la cadena.

## Coste y escala

Cada carácter cuesta una transacción con tres outputs de 1 sat (más change).
Un namespace en uso implica millones de microtransacciones; OPNS lo trata como
algo ordinario a cambio de mantener el estado on-chain. Los indexadores no
reconstruyen desde el genesis en cada lookup: usan una overlay como caché, no
como autoridad.

## Siguiente

[Protocolo →](02-protocol.md)
