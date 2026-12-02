# 3. Minería de un nombre

## Cálculo del PoW

```text
h = hash256( pow || char || nonce )
```

El hash se interpreta byte-reversed: sus **22 bits más altos** deben ser cero.
En el contrato sCrypt original:

```ts
const pow = hash256(this.pow + int2ByteString(char) + nonce)
const test = rshift(Utils.fromLEUnsigned(pow), 256n - this.difficulty)
assert(test == 0n)
```

`difficulty` es el número de bits (22), no un target. El hash ganador se convierte
en la semilla `pow` de los dos nodos resultantes, por lo que el trabajo futuro
no se puede precomputar.

## Ejemplo: minar `ab` desde un árbol vacío

### Paso 1 — minar `a` desde el root

```text
Input: nodo "" (seed S0)

Outputs:
  0: nodo ""  — 'a' claimed, seed S1
  1: nodo "a" — nada claimed, seed S1
  2: inscripción "a" → lock del minero
```

El minero encontró un nonce con `hash256(S0 ‖ 'a' ‖ nonce)` válido; ese hash es S1.

### Paso 2 — minar `b` desde el nodo `a`

```text
Input: nodo "a" (seed S1)

Outputs:
  0: nodo "a"  — 'b' claimed, seed S2
  1: nodo "ab" — nada claimed, seed S2
  2: inscripción "ab" → lock del minero
```

Ahora existen `a` y `ab`, cada uno un ordinal de 1 sat. El root todavía puede
minar `b`...`z`; el nodo `a` puede minar cualquier carácter salvo `b`; `ab` está
abierto a un tercer carácter. Ninguna tx puede volver a minar `a` ni `ab`.

## Herramientas

`@1sat/templates` (`OpNS`) expone las primitivas verificadas:

| Método | Función |
|---|---|
| `lock(claimed, domain, pow)` | Construye el locking script del nodo |
| `decode(script)` | Lee `{ claimed, domain, pow }` |
| `claimBit(claimed, char)` | Marca el bit del carácter |
| `buildInscription(domain, ownerScript)` | Inscripción del nombre |
| `testSolution(pow, char, nonce)` | Devuelve el hash si resuelve, o `null` |
| `buildOutput(satoshis, script)` | Serializa un output para `trailingOutputs` |
| `unlock(char, nonce, ownerScript)` | `{ sign, estimateLength }` del unlock |

`1sat-stack` (Go) tiene `pkg/template/opns` y `pkg/opns` con el índice y la API.

## Seguir minando

Si el nombre está tomado, `GET /1sat/opns/mine/:name` devuelve el prefijo más
largo ya minado y su nodo vivo. Cada carácter restante es una transacción. El
nombre solo existe cuando se mina su último carácter; mientras tanto, los
prefijos intermedios ya son nombres independientes.

[Validación y resolución →](04-validation-resolution.md)
