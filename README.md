# OPNS — skills y documentación

Repositorio de conocimiento sobre **OPNS**, los dominios de proof-of-work de la
Blockchain de Bitcoin SV construidos como inscripciones 1Sat Ordinals.

Contiene dos skills listas para copiar en OpenCode/Hermes y una documentación
de referencia: protocolo, minería, validación, resolución, identidad/Paymail y
mecánicas de mercado (Ordinal Lock y PSBT) para vender y pujar por nombres OPNS.

## ¿Qué es OPNS?

Un nombre OPNS (`alice`, `pizza`, `node-7`) es **un satoshi** en BSV. Se obtiene
minando un carácter por transacción con PoW de baja dificultad (22 bits). No hay
registrador, subasta ni renovación. El contrato es un covenant con estado que
forma un trie: cada UTXO vivo representa un prefijo, y cada gasto válido añade
un carácter y emite la inscripción del nuevo nombre. Tras el mint, el nombre es
un ordinal 1Sat ordinario: se guarda, envía, vende y nunca expira.

| Constante | Valor |
|---|---|
| Genesis outpoint | `58b7558ea379f24266c7e2f5fe321992ad9a724fd7a87423ba412677179ccb25_0` (bloque 806214) |
| Dificultad | 22 bits (~4.2 M intentos de media) |
| Charset | `a-z`, `0-9`, `-` |
| Content type | `application/op-ns` |
| Marker OP_RETURN | `1opNSUJVbBc2Vf8LFNSoywGGK4jMcGVrC` |

## Estructura

```text
skills/
  opns-core/      # minar, validar lineage, resolver, binding Paymail
  opns-market/    # vender/comprar: Ordinal Lock, PSBT, @1sat/actions
docs/             # documentación de referencia (índice en llms.txt)
llms.txt          # índice legible por agentes
```

## Uso de los skills

Copia la carpeta de cada skill a tu directorio de skills de OpenCode:

```bash
cp -r skills/opns-core ~/.config/opencode/skills/
cp -r skills/opns-market ~/.config/opencode/skills/
```

También pueden copiarse a `.opencode/skills/` dentro de un proyecto para que
estén disponibles solo en ese repo.

## Fuentes

- [1Sat Ordinals — Introduction](https://docs.1satordinals.com/readme/introduction)
- [1Sat Ordinals — OpNS](https://docs.1satordinals.com/name-service/opns)
- [1Sat Ordinals — Adding metadata](https://docs.1satordinals.com/adding-metadata)
- [1Sat Ordinals — Ecosystem](https://docs.1satordinals.com/name-service/ecosystem)
- [1Sat Ordinals — Payments](https://docs.1satordinals.com/name-service/payments)
- [1Sat Ordinals — Ordinal Lock](https://docs.1satordinals.com/ordinal-lock)
- [1Sat Ordinals — Partially Signed Transactions](https://docs.1satordinals.com/partially-signed-transactions)
- [OP Standard — OP-NS](https://op0-2.gitbook.io/op-standard/protocols/op-ns)
- [Contrato original](https://github.com/op-enheimer/op-ns)
- [Referencia de implementaciones](https://docs.1satordinals.com/libraries)

## Aviso

Ordinal Lock está marcado como **experimental** en la documentación oficial.
Los ejemplos de PSBT y los fragmentos de `@1sat/actions` son referencia de
protocolo; verifica siempre la transacción real y sus firmas antes de aceptar
una orden. La licencia MIT de este repo cubre estos documentos y skills, no el
código del contrato original de OP-NS.
