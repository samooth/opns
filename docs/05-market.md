# 5. Mercado: vender y pujar por OPNS

Tras el mint, un nombre OPNS es un ordinal 1Sat ordinario. Las tres mecánicas
documentadas para comercializarlo son Ordinal Lock, PSBT de listing y PSBT de
bid, más la capa de alto nivel `@1sat/actions`.

## Ordinal Lock

Listing público on-chain en un output de 1 sat:

```text
1Sat_ORDINAL_LOCK <INSCRIPTION>
```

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

- `destOutput`: donde el comprador recibe el nombre.
- `payOutput`: pago al vendedor; su valor es el precio.
- `trailingOutputs`: change, fees, comisión de plataforma.
- El orden de outputs está comprometido; cancelar solo puede el seller.
- Experimental según la documentación oficial.

`OrdLock.decode(script)` extrae el precio y el payout. En `@1sat/actions`, el
payout se serializa como `uint64 LE price` + `varint` + `payout script`.

## PSBT de listing

El vendedor crea una tx con 1 input (el nombre) y 1 output (pago al precio), y
firma con `SIGHASH_SINGLE | SIGHASH_ANYONECANPAY` (FORKID). El comprador añade:

```text
inputs:  2 dummy, input del PSBT, funding propio
outputs: ① dummy (suma de los 2 dummy)
         ② comprador recibe el nombre
         ③ pago del PSBT
         ④ change
         ⑤ fee de plataforma (opcional)
```

Firma sus inputs con `SIGHASH_ALL`. Permite Dutch auction re-firmando a menor
precio. Código: `go-bt/ord/listing.go`.

## PSBT de bid

El pujador crea:

```text
inputs:  2 dummy, ordinal (sin firmar, índice 2), funding propio
outputs: ① dummy
         ② pujador recibe el nombre
         ③ output dummy del vendedor (precio)
         ④ change, ⑤ fee de plataforma
```

Firma todo salvo el input del ordinal con `SIGHASH_SINGLE` (FORKID). El vendedor
acepta sustituyendo el script del output #2 por el suyo y firmando el input del
ordinal con `SIGHASH_ALL`. Código: `go-bt/ord/bidding.go`.

Los 2 dummy inputs existen porque con `SIGHASH_SINGLE` el input *i* compromete
el output *i*; su output debe devolver exactamente su suma.

## `@1sat/actions`

Los nombres en la wallet viven en `OPNS_BASKET` con tags `opns`,
`type:application/op-ns`, `origin:`, `name:`, `id:`.

| Acción | Input principal | Efecto |
|---|---|---|
| `listOpns` | `names`, `tags` | Listar nombres de la wallet |
| `sellOpns` | `id`, `price`, `payAddress?` | Crear listing Ordinal Lock |
| `cancelOpnsListing` | `id` del listing | Cancelar y devolver al basket |
| `buyOpns` | `outpoint`, `inputBEEF?`, `marketplaceAddress?`, `marketplaceRate?` | Comprar y archivar en OPNS basket |
| `sendOpns` | `id`, `counterparty?` / `address?` | Transferir |

`sellOpns` lee el precio de vuelta desde el script con `OrdLock.decode` para
que el tag `price:N` no pueda divergir de lo que la cadena fuerza. `buyOpns`
resuelve origin/content type, decodifica el OrdLock y añade una comisión
`ceil(price * marketplaceRate)` si se configura.

## Verificación antes de aceptar una orden

1. El nombre resuelve a un origin OPNS genuine (lineage desde genesis).
2. El outpoint comprado es el UTXO **actual** del ordinal, no el origin.
3. `OrdLock.decode` da el precio esperado y `hashOutputs` cuadra.
4. La comisión se calcula sobre el precio correcto.
5. Se acepta que el binding PushDrop del vendedor desaparece al listar.
6. FORKID y flags de firma correctos; orden de outputs intacto.

[Metadata →](06-metadata.md)
