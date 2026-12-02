---
name: opns-core
description: "OPNS: dominios PoW de 1Sat en Bitcoin SV. Constantes, mine tree, mint, PoW de 22 bits, validación de lineage, resolución de nombres y binding Paymail. Úsalo para minar, verificar o resolver un nombre OPNS."
version: 0.1.0
author: samooth / OpenCode agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [bsv, bitcoin-sv, 1sat, ordinals, opns, pow, names, paymail]
    related_skills: [opns-market, 1sat-names-ordfs, 1sat-onchain-orders]
---

# OPNS core

## When to use

- Minar o verificar un nombre OPNS (`alice`, `node-7`, `bsvdirect`).
- Comprobar que una inscripción `application/op-ns` es un mint genuine.
- Encontrar el origin, el nodo vivo desde el que minar o el propietario actual.
- Entender el binding de identidad (PushDrop) que hace payable un nombre.

No uses este skill para vender o pujar: para eso está `opns-market`.

## Regla de oro

**El marker OP_RETURN no prueba nada.** Cualquiera puede poner
`1opNSUJVbBc2Vf8LFNSoywGGK4jMcGVrC` y el genesis en un output. Un nombre es
genuine solo si su mint se traza desde el genesis del covenant. Los mints son
válidos por construcción; la lineage es lo que hay que verificar.

## Constantes

| Constante | Valor |
|---|---|
| Genesis outpoint | `58b7558ea379f24266c7e2f5fe321992ad9a724fd7a87423ba412677179ccb25_0` |
| Bloque del genesis | 806214 |
| Dificultad | 22 bits (~4.2 M intentos de media) |
| Charset | `a-z`, `0-9`, `-` (ASCII 45, 48-57, 97-122) |
| Content type | `application/op-ns` |
| Protocol marker | `1opNSUJVbBc2Vf8LFNSoywGGK4jMcGVrC` |
| Sighash del mint | `SIGHASH_ALL \| ANYONECANPAY \| FORKID` |

El deployment principal usa **sin TLD**. El contrato admite un `tld` opcional
fijado en el deployment; si lo hay, el nombre inscrito es `prefix.tld`.

## Mine tree

Cada UTXO del covenant es un nodo con cuatro variables de estado:

| Campo | Tamaño | Significado |
|---|---|---|
| `genesis` | 36 B | Outpoint del deployment (txid + vout little-endian); identifica la lineage |
| `claimed` | variable | Bitmask little-endian; el bit *n* indica que el carácter ASCII *n* ya se minó desde este nodo |
| `domain` | variable | Prefijo que representa este nodo (el root es la cadena vacía) |
| `pow` | 32 B | Hash PoW anterior; semilla del siguiente intento |

El único método público es `mint(char, nonce, lock, trailingOutputs)` y **no
tiene checkSig**: quien encuentre un PoW válido puede gastar el nodo. El
contrato valida carácter, bitmask y estructura de outputs.

## Procedimiento para minar un carácter

1. **Obtén el nodo vivo** del prefijo más largo existente con
   `GET /1sat/opns/mine/:name` en el overlay (o siguiendo el árbol desde
   genesis). El root es el prefijo vacío.
2. **Elige un carácter** del charset que no esté en `claimed`. Cada carácter se
   puede minar una sola vez por nodo.
3. **Busca el nonce** tal que `hash256(pow ‖ char ‖ nonce)` tenga sus **22 bits
   más altos a cero leyendo el hash byte-reversed**. El hash ganador se convierte
   en el nuevo `pow` de los dos nodos resultantes, así que el trabajo no se
   puede precomputar.
4. **Construye la tx** con el nodo como input 0 y exactamente estos outputs:
   ```
   0: nodo padre restatable — carácter marcado como claimed, nuevo pow (1 sat)
   1: nodo hijo — prefix + char, claimed = 0, mismo nuevo pow (1 sat)
   2: inscripción del nombre completo → lock elegido por el minero (1 sat)
   3+: change, fees y otros outputs (libres)
   ```
   El orden importa: el contrato comprueba `hashOutputs`.
5. **Desbloquea** con cinco pushes: `char`, `nonce`, owner locking script para
   el output 2, bytes serializados de los outputs posteriores al 2 y el
   sighash preimage.
6. **Recuerda**: minar `appl` cuando solo existe `ap` también emite la
   inscripción de `app`. Cada prefijo intermedio es un nombre distinto.
7. **Carreras**: dos mineros desde el mismo nodo compiten por el mismo UTXO,
   aunque elijan caracteres distintos. Solo confirma uno; el perdedor pierde el
   trabajo porque la semilla cambia.

## Inscripción emitida

```
<owner locking script>
OP_FALSE OP_IF
  "ord"
  OP_1 "application/op-ns"
  OP_0 <name>
OP_ENDIF
OP_RETURN
  "1opNSUJVbBc2Vf8LFNSoywGGK4jMcGVrC"
  <36-byte genesis outpoint>
```

El `OP_RETURN` permite a un indexer reconocer la línea, pero **no sustituye** a
la verificación de lineage.

## Validación y resolución

- **Mint**: válido por construcción. Un gasto de un nodo genuine no puede ser
  un mint inválido.
- **Lineage**: hay que reconstruir el árbol desde el genesis siguiendo los
  outputs 0 y 1 de cada mint. Nunca confíes solo en el marker.
- **Unicidad**: un carácter por nodo, un nombre = un camino → un solo origin.
- **Transferencias**: no requieren validación OPNS; se resuelven como ordinal.

| Endpoint (`api.1sat.app/1sat`) | Uso |
|---|---|
| `GET /opns/origin/:name` | Origin outpoint del nombre |
| `GET /opns/mine/:name` | Nombre tomado, o prefijo minado más largo + nodo vivo |
| `POST /opns/origins` | Array de outpoints → cuáles son origins genuine |
| `POST /opns/overlay/lookup` / `submit` | Lookup y submit de la overlay OPNS |

Desde el origin, resuelve el sat con ordinal tracking estándar para obtener el
outpoint y el lock actuales. Contenido y MAP acumulado están en OrdFS.

## Binding de identidad (Paymail)

El nombre **no es payable por defecto**. El holder publica un binding
re-lockingeando su ordinal con un **signed PushDrop**:

| Parámetro | Valor |
|---|---|
| Protocol | `[0, 'p 1sat']` |
| Counterparty | `anyone` |
| Key ID | `opns:{txid}_{vout}` del input gastado |
| Fields | `[identity pubkey 33B, display name?, avatar outpoint?]` |
| Firma | field signature sobre todos los campos anteriores |

El binding vive en el **locking script del UTXO actual**. Se pierde al
transferir, listar o quemar el nombre. Sin binding válido no hay pago: no se
usa como fallback la dirección del holder.

Capacidades Paymail: `pki` (`/id/:paymail`), `public-profile`,
`p2p-payment-destination`, `receive-beef`, `receive-transaction`.

## Quick reference

- `@1sat/templates` `OpNS`: `lock`, `decode`, `claimBit`, `buildInscription`,
  `testSolution`, `buildOutput`, `unlock`.
- `@1sat/actions` OpNS: `listOpns`, `internalizeOpns`, `registerOpns`,
  `deregisterOpns`, `sendOpns`, `sellOpns`, `cancelOpnsListing`, `buyOpns`.
- Go: `1sat-stack/pkg/template/opns` y `pkg/opns` (índice + HTTP API).

## Pitfalls

- No confíes en un OP_RETURN con el marker: verifica lineage desde genesis.
- `GET /opns/mine/:name` no mina por ti; solo dice desde qué nodo continuar.
- El hash se lee byte-reversed; comparar los primeros bytes del hash normal
  da un resultado distinto.
- Un nombre listado para venta ya no tiene binding PushDrop: vuelve a
  re-lockearse con la identidad del nuevo dueño tras la compra.
- El genesis, la dificultad y el TLD quedaron fijados en el deployment.

## Referencias

Ver `references/constants-and-mint.md`, `references/validation-resolution.md`
y la documentación del repo `docs/01` a `docs/04`.
