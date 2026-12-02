# Ordinal Lock y PSBT — referencia

## Ordinal Lock

Script de listing: `1Sat_ORDINAL_LOCK <INSCRIPTION>` sobre un output de 1 sat.

```ts
export class OrdinalLock extends SmartContract {
    @prop() seller: PubKeyHash
    @prop() payOutput: ByteString

    @method(SigHash.ANYONECANPAY_ALL)
    public purchase(destOutput: ByteString, trailingOutputs: ByteString) {
        assert(hash256(destOutput + this.payOutput + trailingOutputs) == this.ctx.hashOutputs)
    }

    @method()
    public cancel(sig: Sig, pubkey: PubKey) {
        assert(this.seller == hash160(pubkey), 'bad seller')
        assert(this.checkSig(sig, pubkey), 'signature check failed')
    }
}
```

- `destOutput`: output que recibe el ordinal (el nombre OPNS).
- `payOutput`: output de pago predefinido; su satoshi value es el precio.
- `trailingOutputs`: change, fees y comisión de plataforma.
- El contrato comprueba `hashOutputs` contra la concatenación exacta en ese orden.
- `cancel` exige la clave del seller.
- Repositorio: `github.com/shruggr/ordinal-lock`.

### Formato del payout en `@1sat/actions`

`buildOrdLockScript(cancelAddress, payAddress, price)` inserta:

```text
ORD_LOCK_PREFIX
<20-byte cancel PKH>
<uint64 LE price><varint len><payout script>
ORD_LOCK_SUFFIX
```

`OrdLock.decode(script)` extrae `price` y `payout`. En `buyOrdinal`, el payout
se lee con `readUInt64LEBn()` + `readVarIntNum()` + `read(len)`.

## PSBT de listing (venta)

```text
Seller:
  in[0] = ordinal UTXO
  out[0] = pago al vendedor con el precio
  sign in[0]: SIGHASH_SINGLE | SIGHASH_ANYONECANPAY | FORKID

Buyer (fill):
  in[0], in[1] = dummy inputs
  in[2] = input del PSBT
  in[3+] = funding del comprador
  out[0] = dummy = suma de in[0] + in[1]
  out[1] = comprador recibe el ordinal
  out[2] = output de pago del PSBT
  out[3+] = change + fee de plataforma
  firma in[3+] con SIGHASH_ALL
```

Permite Dutch auction: el vendedor re-firma con precio decreciente.
Código: `github.com/libsv/go-bt/blob/master/ord/listing.go`.

## PSBT de bid (puja)

```text
Bidder:
  in[0], in[1] = dummy inputs
  in[2] = ordinal UTXO (SIN firmar)
  in[3+] = funding del pujador
  out[0] = dummy = suma de in[0] + in[1]
  out[1] = pujador recibe el ordinal
  out[2] = output dummy del vendedor (precio de la oferta)
  out[3+] = change + fee de plataforma
  firma todos SALVO in[2] con SIGHASH_SINGLE | FORKID

Seller (accept):
  sustituye el script de out[2] por el suyo
  firma in[2] con SIGHASH_ALL
```

Código: `github.com/libsv/go-bt/blob/master/ord/bidding.go`.
Verifica los flags exactos en go-bt antes de implementar un firmador.

## Por qué los dummy inputs

Con `SIGHASH_SINGLE`, el input en índice *i* compromete el output en índice *i*.
Los dos dummy inputs reservan los índices 0 y 1 para los outputs dummy y dejan
el índice 2 para el ordinal/pago. Su output debe devolver exactamente su suma
para que no haya pérdida ni valor extra comprometido.

## Chequeo de una orden OPNS

1. `onesat_resolve(name)` / `GET /1sat/opns/origin/:name` → origin genuine.
2. Seguir el ordinal hasta el UTXO listado.
3. Si es OrdLock: `OrdLock.decode` y comparar precio y payout.
4. Si es PSBT: reconstruir preimage y verificar flags + orden de outputs.
5. Comprobar que el fill transfiere el sat del nombre al destino correcto.

Fuentes: `docs.1satordinals.com/ordinal-lock`,
`docs.1satordinals.com/partially-signed-transactions`.
