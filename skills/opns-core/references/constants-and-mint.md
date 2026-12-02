# Constantes y mint (referencia)

## Constantes del deployment mainnet

```text
genesis outpoint = 58b7558ea379f24266c7e2f5fe321992ad9a724fd7a87423ba412677179ccb25_0
genesis block    = 806214
difficulty       = 22 bits
charset          = a-z (97-122), 0-9 (48-57), - (45)
content type     = application/op-ns
marker           = 1opNSUJVbBc2Vf8LFNSoywGGK4jMcGVrC
```

`genesis` se guarda en el estado del covenant como 36 bytes: 32 de txid en
little-endian + 4 de vout little-endian. El TLD es opcional y se fija al
desplegar; el deployment principal no lo usa.

## Estado del covenant

```text
genesis : 36 bytes   # lineage
claimed : bitmask    # bit n (ASCII) ya reclamado desde este nodo
domain  : bytes      # prefijo minado hasta ahora
pow     : 32 bytes   # semilla del siguiente PoW
```

Un nodo recién creado tiene `claimed = 0x00` y `domain` = su prefijo completo.
El root tiene `domain = ""`.

## PoW

```text
solution hash = hash256(pow || char || nonce)
válido si     = top_22_bits(reverse_bytes(solution hash)) == 0
```

`set bits` ≈ 2²² ≈ 4.2 M intentos. `char` es un byte ASCII. `nonce` lo elige
el minero. El hash ganador pasa a ser el `pow` de los dos nodos hijos, por lo
que las soluciones se encadenan y no se pueden precomputar.

En el contrato sCrypt original la comprobación es:

```ts
const pow = hash256(this.pow + int2ByteString(char) + nonce)
const test = rshift(Utils.fromLEUnsigned(pow), 256n - this.difficulty)
assert(test == 0n, pow + ' invalid pow')
```

`difficulty` es el número de bits, no el target.

## Carácter válido

```ts
const valid = char == 45n || (char >= 48n && char < 58n) || (char >= 97n && char < 123n)
const mask = lshift(1n, char)
assert(and(mask, this.claimed) == 0n, 'char already claimed')
```

## Estructura de outputs del mint

Extender `app` con `l` produce:

```text
Inputs:
  0: nodo "app" (1 sat)
  1+: funding (sin restricciones)

Outputs:
  0: nodo "app"  — 'l' marcado claimed, nuevo pow seed (1 sat)
  1: nodo "appl" — nuevo hijo, claimed = 0, nuevo pow seed (1 sat)
  2: inscripción "appl" → lock elegido por el minero (1 sat)
  3+: change / fees / otros (sin restricciones)
```

`hash256(outputs)` debe igualar `hashOutputs` del sighash preimage. El unlocking
script pushes: `char`, `nonce`, `lock`, `trailingOutputs` y el preimage
`SIGHASH_ALL | ANYONECANPAY | FORKID`.

## Inscripción

```text
<owner lock>
OP_FALSE OP_IF
  OP_PUSH "ord"
  OP_1 OP_PUSH "application/op-ns"
  OP_0 OP_PUSH <name>
OP_ENDIF
OP_RETURN
  OP_PUSH "1opNSUJVbBc2Vf8LFNSoywGGK4jMcGVrC"
  OP_PUSH <36-byte genesis outpoint>
```

## Templates

`@1sat/templates` expone `OpNS` con:

- `lock(claimed, domain, pow): Script` — construye el locking script del nodo.
- `decode(script): OpNSData | null` — lee `{claimed, domain, pow}`.
- `claimBit(claimed, char): number[]`.
- `buildInscription(domain, ownerScript): Script`.
- `testSolution(pow, char, nonce): number[] | null` — devuelve el hash si resuelve.
- `buildOutput(satoshis, script): number[]` — serializa un output para `trailingOutputs`.
- `unlock(char, nonce, ownerScript)` — devuelve `{ sign, estimateLength }`.

Fuente: `docs.1satordinals.com/name-service/opns`, `github.com/op-enheimer/op-ns`,
`github.com/1sat/1sat-stack` y los `.d.ts` de `@1sat/templates`.
