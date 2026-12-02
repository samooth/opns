# 6. Metadata y Paymail

## Metadata MAP

La metadata va **después** de `OP_RETURN` en el output script de la
inscripción:

```text
1SAT_P2PKH <INSCRIPTION> OP_RETURN METADATA
```

Usa Magic Attribute Protocol, prefijo `1PuQa7K62MiKCtssSLKy1kh56WWU7MtUR5`.
No se usa `OP_FALSE OP_RETURN`: omitir `OP_FALSE` permite gastar el output.

```text
OP_DUP OP_HASH160 <PUBKEY> OP_EQUALVERIFY OP_CHECKSIG
OP_FALSE OP_IF "ord" OP_1 <content-type> OP_0 <data> OP_ENDIF
OP_RETURN MAP SET app <platform> type ord name <name> ...
```

El schema base `ord` requiere `app`, `type: "ord"` y `name`. Opcionales:
`subType`, `subTypeData`, `royalties`, `previewUrl`. Los valores MAP son
strings; `royalties` y `subTypeData` son JSON stringificado.

## Contenido y OrdFS

Los campos MAP se acumulan a lo largo de la cadena de transferencias y se
mergean cronológicamente (ganan los últimos). OrdFS expone:

- `GET /content/{outpoint}[:seq][/filepath]`
- `GET /1sat/ordfs/metadata/{outpoint}[:seq]`
- `POST /1sat/ordfs/metadata`
- `GET /1sat/ordfs/stream/{outpoint}`

`seq`: omitido = sin crawl, `-2` = origin, `-1` = tip, `0,1,...` = sequence
absoluta. El contenido con seq fijo es inmutable y cacheable; el tip no.

## Binding de identidad

Para que un nombre OPNS sea payable, el holder re-lockea su ordinal con un
signed PushDrop:

| Parámetro | Valor |
|---|---|
| Protocol | `[0, 'p 1sat']` |
| Counterparty | `anyone` |
| Key ID | `opns:{txid}_{vout}` del input gastado |
| Fields | `[identity pubkey (33 B), display name?, avatar outpoint?]` |
| Firma | field signature sobre los campos anteriores |

El field 1 (display name) y el 2 (avatar, 36 B: txid LE + vout LE) son solo
presentación: el nombre OPNS es el valor único y poseído. Un field unset
trailing se omite; si solo hay avatar, el field 1 es un push vacío.

El binding es self-certifying: la clave del lock deriva de la identity key y
los campos se firman con la misma derivación. Se verifica offline desde el
script. Vive en el UTXO actual: se pierde al transferir, listar o quemar.

## Paymail

`<name>@<domain>` usa el alias = nombre OPNS y cualquier host que sirva las
capacidades:

| Capacidad | Endpoint |
|---|---|
| `pki` | `GET /id/:paymail` |
| `f12f968c92d6` | `GET /public-profile/:paymail` |
| `2a40af698840` | `POST /p2p-payment-destination/:paymail` |
| `5c55a7fdb7bb` | `POST /receive-beef/:paymail` |
| `5f1323cddf31` | `POST /receive-transaction/:paymail` |

El flujo: resolver origin → UTXO actual → decodificar y verificar binding →
derivar un destino BRC-29 de un solo uso → broadcast → remittance al
`payment_inbox` del destinatario. Sin binding válido, no hay pago.

[Mercado →](05-market.md) · [Fuentes →](07-sources.md)
