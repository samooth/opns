---
name: opns-market
description: "Mercado de OPNS: vender, listar, pujar, cancelar y comprar nombres PoW de Bitcoin SV mediante Ordinal Lock, PSBT y @1sat/actions. Úsalo para construir o validar órdenes de venta/puja de un dominio OPNS."
version: 0.1.0
author: samooth / OpenCode agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [bsv, 1sat, ordinals, opns, marketplace, ordlock, psbt, sell, bid]
    related_skills: [opns-core, 1sat-onchain-orders, 1sat-names-ordfs]
---

# Mercado de OPNS

## When to use

- Publicar un nombre OPNS en venta a un precio fijo.
- Comprar un listing de OPNS de forma trustless.
- Crear una puja (bid) que el dueño pueda aceptar sin confiar en ti.
- Validar, indexar o cancelar órdenes sobre nombres OPNS.

Un nombre OPNS, tras el mint, es un **ordinal 1Sat normal**. Todo el mercado de
ordinales aplica. La parte OPNS específica es cómo identificar el nombre
genuine y qué pasa con su binding de identidad al listarlo.

## Reglas OPNS-specific

1. Resuelve primero el nombre con `opns-core`: origin genuine desde el genesis
   y UTXO actual del ordinal. El outpoint del listing **no es** el origin.
2. El precio sale del output/lock comprometido en la cadena, nunca de un campo
   offchain.
3. Listar el nombre **gasta el UTXO con binding PushDrop**: el binding de
   Paymail se pierde. Tras la compra, el nuevo dueño debe hacer
   `registerOpns` de nuevo si quiere cobrar en ese nombre.
4. No mezcles el listing de ordinal con el contrato del covenant: el covenant solo
   gobierna el mint; las transferencias usan reglas de ordinal.

## Mecanismo 1 — Ordinal Lock (venta fija on-chain)

Contrato sCrypt: el ordinal se bloquea en un output de 1 sat con el script del
contrato más el envelope de inscripción:

```text
1Sat_ORDINAL_LOCK <INSCRIPTION>
```

Propiedades: `seller: PubKeyHash`, `payOutput: ByteString`.

```ts
@method(SigHash.ANYONECANPAY_ALL)
public purchase(destOutput: ByteString, trailingOutputs: ByteString) {
  assert(hash256(destOutput + this.payOutput + trailingOutputs) == this.ctx.hashOutputs)
}
@method()
public cancel(sig: Sig, pubkey: PubKey) {
  assert(this.seller == hash160(pubkey), 'bad seller')
  assert(this.checkSig(sig, pubkey), 'signature check failed')
}
```

- **Comprar**: cualquiera aporta inputs; el contrato exige que `hashOutputs`
  sea exactamente `destOutput + payOutput + trailingOutputs`.
  `destOutput` = dónde recibe el comprador el nombre; `payOutput` = pago al
  vendedor (su valor es el precio); `trailingOutputs` = change, fees, comisión.
- **Cancelar**: solo el seller (hash160 + checkSig) recupera el ordinal.
- El orden de outputs está comprometido por el hash. Reordenar invalida el fill.
- El `payOutput` serializado empieza con `uint64 LE` del precio, seguido de
  varint + script de pago. `@1sat/templates` expone `OrdLock` con `decode`,
  `cancelWithWallet` y las constantes `ORDLOCK_PREFIX` / `ORDLOCK_SUFFIX`.

> La documentación oficial marca Ordinal Lock como **experimental**.

## Mecanismo 2 — PSBT de listing (venta / Dutch auction)

1. El vendedor crea una tx con **1 input** (el UTXO del nombre) y **1 output**
   (script de pago con el precio).
2. Firma ese input con `SIGHASH_SINGLE | SIGHASH_ANYONECANPAY` (FORKID).
3. Publica el PSBT. Otros pueden añadir inputs/outputs sin cambiar el pago ni
   el ordinal comprometidos. Bajar el precio = re-firmar el PSBT (Dutch auction).
4. Para aceptar, el comprador construye:
   - Inputs: 2 dummy, el input del PSBT, sus inputs de funding.
   - Outputs en orden: ① dummy que devuelve la suma de los 2 dummy, ② su output
     para recibir el nombre, ③ el output de pago del PSBT, ④ change, ⑤ fee de
     plataforma opcional.
   - Firma sus propios inputs con `SIGHASH_ALL`.
5. Código: `github.com/libsv/go-bt/blob/master/ord/listing.go`.

## Mecanismo 3 — PSBT de bid (puja)

1. El comprador crea una tx con: 2 dummy inputs, el input del ordinal (sin
   firmar, índice 2), sus inputs de funding.
2. Outputs en orden: ① dummy (suma de los 2 dummy), ② output donde el
   comprador recibe el nombre, ③ output dummy del vendedor (precio de la
   oferta), ④ change, ⑤ fee de plataforma.
3. Firma todos los inputs **excepto** el del ordinal (índice 2) con
   `SIGHASH_SINGLE` (FORKID).
4. El vendedor acepta sustituyendo el script del output #2 por el suyo y
   firmando el input del ordinal con `SIGHASH_ALL`.
5. Código: `github.com/libsv/go-bt/blob/master/ord/bidding.go`.

## Mecanismo 4 — `@1sat/actions` (alta nivel, wallet BRC-100)

Los nombres propios viven en el basket `OPNS_BASKET` con tags `id:`, `opns`,
`type:application/op-ns`, `origin:` y `name:`.

| Acción | Uso | Input clave |
|---|---|---|
| `listOpns` | Listar nombres de la wallet | `names`, `tags`, `ids` |
| `sellOpns` | Crear listing Ordinal Lock | `id`, `price`, `payAddress?` |
| `cancelOpnsListing` | Cancelar y devolver al basket | `id` del listing |
| `buyOpns` | Comprar listing y archivar en OPNS basket | `outpoint`, `inputBEEF?`, `name?`, `origin?`, `marketplaceAddress?`, `marketplaceRate?` |
| `sendOpns` | Transferir | `id`, `counterparty?`, `address?` |
| `registerOpns` / `deregisterOpns` | Binding Paymail | `id` |

Detalles verificados en `@1sat/actions@0.0.196`:

- `sellOpns` valida `price > 0`, deriva `payAddress` por defecto con
  `P1SAT keyID '1sat 0'` y `cancelAddress` con la clave derivada del outpoint;
  construye el script con `buildOrdLockScript(cancelAddress, payAddress, price)`,
  lo decodifica con `OrdLock.decode` y guarda `price:<n>` leído del propio
  script para que el tag no pueda divergir del precio on-chain.
- El output listado lleva 1 sat, tags `ordlock` y `price:N`, y
  `customInstructions` con `{protocolID, keyID: outpoint, name?}`.
- `buyOpns` delega en `buyOrdinal`: resuelve origin/name/content type, decodifica
  el OrdLock, lee el pago del `payout`, añade el nombre al basket OPNS y admite
  `marketplaceRate` (comisión `ceil(price * rate)`).
- Un listing se cancela con `OrdLock.cancelWithWallet(...)`; el unlocking
  script declarado mide 108 bytes en `cancelOpnsListing`.

## Estados de una orden

| Estado | Señal |
|---|---|
| `listed` | UTXO con script Ordinal Lock (o PSBT publicado en la overlay) |
| `price` | Valor del `payOutput` / output de pago / output #2 del bid |
| `filled` | El UTXO listado se gasta y aparecen `destOutput` + `payOutput` |
| `cancelled` | El seller gasta por la ruta `cancel` (o retira el PSBT) |
| `expired` | Dado de baja por la overlay o re-firmado con otro precio |

## Validación antes de aceptar

- [ ] El nombre resuelve a un origin OPNS genuine (lineage desde genesis).
- [ ] El outpoint que se compra es el UTXO actual de ese ordinal, no el origin.
- [ ] `OrdLock.decode` funciona y el precio es el que esperas.
- [ ] `hashOutputs` cuadra con `destOutput + payOutput + trailingOutputs`.
- [ ] Comisión de plataforma aplicada sobre el precio correcto.
- [ ] Aceptas que el binding PushDrop del vendedor desaparece con la venta.
- [ ] FORKID presente en todas las firmas; flags y orden de outputs correctos.

## Pitfalls

- El orden de outputs está firmado: reordenar invalida el fill.
- Los 2 dummy inputs existen por `SIGHASH_SINGLE` (índice input = índice output);
  su output debe devolver exactamente su suma.
- `ANYONECANPAY` permite que terceros añadan inputs: no asumas que el firmante
  controla todos.
- En bidding, el output #2 es del vendedor: no lo reemplaces por el del comprador.
- Un listing OPNS no es un nombre payable: el binding se perdió al listar.
- No confíes en el precio anunciado fuera de la cadena.

## Referencias

Ver `references/ordlock-and-psbt.md` y `references/actions-api.md`. Docs:
`docs.1satordinals.com/ordinal-lock` y
`docs.1satordinals.com/partially-signed-transactions`.
