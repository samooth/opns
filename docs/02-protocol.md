# 2. Protocolo

## Constantes

| Constante | Valor |
|---|---|
| Genesis outpoint | `58b7558ea379f24266c7e2f5fe321992ad9a724fd7a87423ba412677179ccb25_0` |
| Bloque | 806214 |
| Dificultad | 22 bits |
| Charset | `a-z`, `0-9`, `-` |
| Content type | `application/op-ns` |
| Marker OP_RETURN | `1opNSUJVbBc2Vf8LFNSoywGGK4jMcGVrC` |

El genesis contiene la instancia root del contrato: el prefijo vacío. La
dificultad y un TLD opcional se fijaron en el deployment; mainnet usa 22 bits y
sin TLD. El código original está en `github.com/op-enheimer/op-ns`.

## 1Sat Ordinals

BSV no tiene taproot ni segwit, así que los ordinals se codifican directamente
en los output scripts siguiendo el esquema pushdata, en una sola fase (no hay
commit + reveal como en BTC). No hay dust limit: 1 satoshi basta. Los números
de ordinal y los formatos de contenido son idénticos a los Ordinals de BTC.

## Mine tree

Cada UTXO vivo del covenant es un nodo de un trie:

| Campo | Tamaño | Descripción |
|---|---|---|
| `genesis` | 36 B | Outpoint del deployment; identifica la lineage |
| `claimed` | variable | Bitmask: bit *n* = carácter ASCII *n* ya minado desde este nodo |
| `domain` | variable | Prefijo que representa el nodo |
| `pow` | 32 B | Última solución PoW, semilla del siguiente intento |

Un nodo nuevo tiene `claimed = 0x00` y `domain` = su prefijo completo. El root
tiene `domain = ""`.

## Mint

`mint(char, nonce, lock, trailingOutputs)` es el único método público. No
comprueba firma. El contrato valida:

1. **Carácter**: ASCII 45, 48-57 o 97-122, y su bit no debe estar en `claimed`.
2. **PoW**: `hash256(pow ‖ char ‖ nonce)` con 22 bits altos a cero en lectura
   byte-reversed. El hash ganador pasa a ser el nuevo `pow`.
3. **Outputs**: `hashOutputs` debe cuadrar con la estructura exacta.

### Estructura de la transacción

```text
Inputs:
  0: nodo "app" (1 sat)
  1+: funding (libre)

Outputs:
  0: nodo "app"  — 'l' marked, nuevo pow (1 sat)
  1: nodo "appl" — child, claimed = 0, nuevo pow (1 sat)
  2: inscripción "appl" → lock del minero (1 sat)
  3+: change / fees (libre)
```

El output 0 mantiene vivo el prefijo para que los caracteres restantes sigan
siendo minables. El output 1 abre el siguiente nivel. El output 2 es el nombre.

El unlocking script hace cinco pushes: `char`, `nonce`, owner lock, outputs
crudos posteriores al 2 y el sighash preimage (`SIGHASH_ALL | ANYONECANPAY |
FORKID`).

### Inscripción

```text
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

El `OP_RETURN` permite reconocer el linaje sin decodificar el árbol, pero un
atacante puede copiarlo: la autenticidad exige verificar la lineage.

## Carreras de minería

Cada gasto consume el nodo y lo recrea en otro outpoint con otra semilla. Dos
mineros desde el mismo nodo compiten por **el mismo UTXO**, aunque elijan
caracteres distintos. Solo confirma una tx; la solución del perdedor queda
inservible porque la semilla cambió. Minar desde un nodo es inherentemente
serial.

[Minería →](03-mining.md)
