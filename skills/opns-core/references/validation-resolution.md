# Validación, resolución e identidad

## Qué probar y qué no

| Afirmación | Cómo verificarla |
|---|---|
| El mint es válido | No hace falta: un gasto de un nodo genuine solo confirma si el contrato validó PoW, charset, bitmask y outputs. |
| La inscripción es un nombre genuine | Seguir el árbol desde el genesis hasta el origin de esa inscripción. El marker OP_RETURN es solo una pista. |
| El nombre es único | Un carácter por nodo y un nombre = un camino. La lineage genuine tiene un solo origin. |
| Quién es el dueño | Resolver el ordinal desde el origin hasta el UTXO actual con ordinal tracking estándar. |
| Que es payable | Decodificar y verificar el PushDrop binding del UTXO actual. |

## Algoritmo de indexación

1. Empezar en el genesis outpoint.
2. Para cada nodo, seguir los gastos de sus outputs 0 y 1.
3. Registrar dos tipos de entrada:
   - `prefix nodes`: UTXO vivo de cada prefijo, donde se puede seguir minando.
   - `name origins`: outpoint de la inscripción emitida en cada carácter.
4. Un nombre está tomado si existe un nodo con ese `domain` exacto.
5. Si no está tomado, el prefijo minado más largo indica desde dónde minar;
   cada carácter restante cuesta una transacción.

## API del overlay

```text
GET  /1sat/opns/origin/:name      → { outpoint } del origin
GET  /1sat/opns/mine/:name        → tomado: sin resultado
                                  → libre: { domain, outpoint } del prefijo más largo
POST /1sat/opns/origins           → { outpoint: boolean } para un array de outpoints
POST /1sat/opns/overlay/lookup    → lookup OPNS
POST /1sat/opns/overlay/submit    → submit de transacciones
```

Base por defecto: `https://api.1sat.app/1sat`. `samooth/opns_resolver` usa
estos endpoints y sigue cada spend con `GET /txo/:outpoint` y
`GET /beef/:txid/tx?format=hex` para obtener `miner` y `owner` actuales.

## OrdFS

Desde el origin:

- `GET /content/{outpoint}[:seq]` — contenido. `seq = -2` origin, `-1` tip,
  `0,1,...` sequence absoluta.
- `GET /1sat/ordfs/metadata/{outpoint}[:seq]` — metadata MAP acumulada.
- Los campos MAP se mergean cronológicamente; ganan los últimos.

## PushDrop binding

```text
protocol    = [0, 'p 1sat']
counterparty= anyone
keyID       = opns:<txid>_<vout>   # outpoint del input gastado
fields[0]   = 33-byte compressed identity public key
fields[1]   = display name (UTF-8, opcional)
fields[2]   = avatar outpoint (36 B, opcional)
field sig   = última field, cubre todo lo anterior
```

La clave del lock se deriva de la identity key (`anyone`-side derivation sobre
protocol y keyID) y los campos se firman con la misma derivación: el binding se
verifica offline desde el script. Al gastar el nombre, el binding desaparece;
un nuevo owner debe publicar el suyo.

`registerOpns` / `deregisterOpns` de `@1sat/actions` gestionan este ciclo.
`opns:{txid}_{vout}` se exporta como `opnsRegisterKeyId`.

## Paymail

```text
.well-known/bsvalias
GET  /id/:paymail                         → identity public key (pki)
GET  /public-profile/:paymail             → display name / avatar
POST /p2p-payment-destination/:paymail    → { reference, output script }
POST /receive-beef/:paymail
POST /receive-transaction/:paymail
```

Cada destination es una derivación BRC-29 de un solo uso (anyone key del
servidor vs identity key del destinatario). El pago se internaliza vía
`payment_inbox`. Sin binding válido: no se paga, y no se cae a la dirección
actual del nombre.

Fuentes: `docs.1satordinals.com/name-service/{opns,ecosystem,payments}`,
`docs.1satordinals.com/content-and-resolution/ordfs`,
`github.com/samooth/opns_resolver`.
