# 4. Validación y resolución

## Reglas

- **Los mints son válidos por construcción**: el contrato fuerza PoW, charset,
  bitmask y estructura de outputs. Un gasto observado de un nodo genuine es un
  mint válido.
- **La lineage debe verificarse**: cualquier cosa en un script se puede copiar.
  Un nombre es genuine solo si su mint traza hasta el genesis. Los indexers
  siguen el árbol desde el genesis, no patrones de script.
- **Los nombres son únicos**: un carácter por nodo, un nombre = un camino; un
  nombre genuine tiene un solo origin.
- **Las transferencias no necesitan validación OPNS**: una vez minado, el ordinal
  sigue reglas normales.

## Indexación

Desde el genesis, seguir los gastos de los outputs 0 y 1 de cada mint:

1. `prefix nodes` — UTXO vivo de cada prefijo, donde continúa la minería.
2. `name origins` — outpoint de la inscripción donde se minó cada nombre.

Un nombre está tomado si existe un nodo con ese `domain` exacto (se creó cuando
se minó el nombre). Si no, el prefijo más largo es el nodo desde el que minar.

## API del overlay

Base: `https://api.1sat.app/1sat`.

| Endpoint | Retorno |
|---|---|
| `GET /opns/origin/:name` | Origin outpoint del nombre |
| `GET /opns/mine/:name` | Tomado: nada. Libre: prefijo más largo + nodo vivo |
| `POST /opns/origins` | Array de outpoints → cuáles son origins genuine |

También están los endpoints genéricos de overlay: `/opns/overlay/lookup`,
`/opns/overlay/submit`, `requestForeignGASPNode`, `requestSyncResponse`,
`listLookupServiceProviders` y `listTopicManagers`.

`samooth/opns_resolver` usa estos endpoints y hace ordinal tracking hops con
`GET /txo/:outpoint` y `GET /beef/:txid/tx?format=hex` para devolver `miner`
(lock original del mint) y `owner` (holder actual), con `hops` y `spend`.

## Desde el origin al contenido

- **Owner**: ordinal tracking estándar desde el origin hasta el UTXO actual.
- **Contenido**: OrdFS `GET /content/{outpoint}[:seq]`. `seq = -2` origin,
  `-1` tip, `0,1,...` sequence absoluta.
- **Metadata**: `GET /1sat/ordfs/metadata/{outpoint}[:seq]`; los campos MAP se
  mergean cronológicamente y ganan los últimos.

## Binding de identidad

Un nombre no es payable hasta que el holder publica un binding: re-lockea su
ordinal con un signed PushDrop.

```text
protocol     = [0, 'p 1sat']
counterparty = anyone
keyID        = opns:<txid>_<vout>
fields       = [identity pubkey 33B, display name?, avatar outpoint?]
firma        = último field, cubre los anteriores
```

La clave del lock deriva de la identity key y los campos se firman con la misma
derivación: se verifica offline desde el script. El binding vive y muere con el
UTXO; transferir, listar o quemar el nombre lo elimina. No hay fallback a la
dirección del holder.

Los endpoints Paymail son `.well-known/bsvalias`, `/id/:paymail`,
`/public-profile/:paymail`, `/p2p-payment-destination/:paymail`,
`/receive-beef/:paymail` y `/receive-transaction/:paymail`.

[Mercado →](05-market.md)
