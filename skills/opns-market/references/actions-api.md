# `@1sat/actions` — API de mercado OPNS

Versión observada: `@1sat/actions@0.0.196`, con `@1sat/templates@0.0.30`.
Los nombres en la wallet se guardan en `OPNS_BASKET` con tags:

```text
opns
type:application/op-ns
origin:<txid_vout>
name:<name>            # máx 64 chars
id:<actionId>_<vout>   # tracking id del basket
```

## sellOpns

```ts
await sellOpns.execute(ctx, {
  id,            // id del basket OPNS
  price,         // sats, > 0
  payAddress,    // opcional; por defecto P1SAT keyID '1sat 0', counterparty self
})
```

Flujo interno:

1. Carga el output y su BEEF del basket (`loadBasketOutputBeef`).
2. Deriva `cancelAddress` de la clave P1SAT del outpoint y `payAddress` por defecto.
3. `buildOrdLockScript(cancelAddress, payAddress, price)`.
4. `OrdLock.decode(script)` para leer el precio real y taggear `price:<n>`.
5. `createAction` con 1 input (unlockingScriptLength calculado desde
   `customInstructions`) y 1 output de 1 sat con el script OrdLock.
6. Firma el ordinal con `signOrdinalInput`.

Resultado: `{ txid?, tx?, error? }`.

## cancelOpnsListing

```ts
await cancelOpnsListing.execute(ctx, { id })  // id del listing
```

- Lee `customInstructions` del listing: `{protocolID, keyID, counterparty}`.
- Deriva la dirección de cancelación del **nuevo** outpoint.
- Usa `OrdLock.cancelWithWallet(wallet, protocolID, keyID, counterparty)`.
- Devuelve el nombre al `OPNS_BASKET` con los tags originales; `unlockingScriptLength: 108`.

## buyOpns

```ts
await buyOpns.execute(ctx, {
  outpoint,            // outpoint del LISTING (no del origin)
  inputBEEF,           // opcional; si no, se pide vía services
  name,                // hint opcional
  origin,              // hint opcional
  marketplaceAddress,  // opcional
  marketplaceRate,     // opcional (0-1)
})
```

Delega en `buyOrdinal`:

1. `resolveOrdinalTags` resuelve origin, content type y nombre; elige basket OPNS
   cuando el content type es `application/op-ns`.
2. Obtiene BEEF (provisto o vía `services.getBeefForTxid`).
3. `OrdLock.decode(listingOutput.lockingScript)` → `price` y `payout`.
4. Outputs: ① nombre (1 sat, P2PKH del comprador, basket OPNS con tags),
   ② pago al vendedor, ③ comisión `ceil(price * marketplaceRate)` si aplica.
5. `buildPurchaseUnlockingScript` serializa el output 0 y los outputs ≥2.
6. Archiva el nombre con `customInstructions` y tags completos.

## registerOpns / deregisterOpns

`registerOpns({ id, profileName?, avatar? })`:

- `keyID = opnsRegisterKeyId(output.outpoint)`.
- `PushDrop.lock([identityPubKey(33B), ...profileFields, sigPlaceholder],
  P1SAT_PROTOCOL, keyID, 'anyone', true, false)`.
- `profileFields`: display name UTF-8, avatar outpoint 36 B; campos unset se omiten.
- Añade tag `OPNS_PUBLISHED_TAG`.

`deregisterOpns({ id })`: gasta el PushDrop de vuelta a P2PKH normal.

## sendOpns

`sendOpns({ id, counterparty? | address? })`: transfiere el ordinal. Con
`counterparty: 'self'` hace un self-move dentro del basket; si no, P2PKH al
destinatario. El binding no viaja con la transferencia.

## Notas de integración

- `requiresServices: true` en `buyOpns`: sin `ctx.services` no puede fetch del BEEF.
- Todas las acciones devuelven `{ txid?, tx?, error? }`; comprueba `error` antes
  de asumir éxito.
- `executeTrackedAction` usa `options.randomizeOutputs: false`: el orden de
  outputs es parte del contrato.
- Verifica la tx resultante con el intérprete/overlay antes de marcar la orden
  como `filled`.

Fuente: `node_modules/@1sat/actions/dist/opns/index.js` y
`dist/ordinals/index.js`.
