# 7. Fuentes y referencias

## Documentación

- 1Sat Ordinals — Introduction: <https://docs.1satordinals.com/readme/introduction>
- 1Sat Ordinals — Protocol: <https://docs.1satordinals.com/readme>
- 1Sat Ordinals — OpNS: <https://docs.1satordinals.com/name-service/opns>
- 1Sat Ordinals — Ecosystem: <https://docs.1satordinals.com/name-service/ecosystem>
- 1Sat Ordinals — Payments: <https://docs.1satordinals.com/name-service/payments>
- 1Sat Ordinals — Adding metadata: <https://docs.1satordinals.com/adding-metadata>
- 1Sat Ordinals — Ord schema: <https://docs.1satordinals.com/adding-metadata/ord-schema-type>
- 1Sat Ordinals — OrdFS: <https://docs.1satordinals.com/content-and-resolution/ordfs>
- 1Sat Ordinals — Ordinal Lock: <https://docs.1satordinals.com/ordinal-lock>
- 1Sat Ordinals — Partially Signed Transactions: <https://docs.1satordinals.com/partially-signed-transactions>
- OP Standard — OP-NS: <https://op0-2.gitbook.io/op-standard/protocols/op-ns>
- Índice GitBook (llms.txt): <https://docs.1satordinals.com/llms.txt>

## Código

- Contrato original OP-NS (sCrypt): <https://github.com/op-enheimer/op-ns>
- Contrato Ordinal Lock: <https://github.com/shruggr/ordinal-lock>
- PSBT listing/bidding: <https://github.com/libsv/go-bt/tree/master/ord>
- 1sat-stack (Go: template/opns y opns overlay): implementación de referencia
  citada en la documentación oficial.
- `@1sat/templates` — clase `OpNS`: `lock`, `decode`, `claimBit`,
  `buildInscription`, `testSolution`, `buildOutput`, `unlock`.
- `@1sat/actions` — módulo opns: `listOpns`, `internalizeOpns`, `registerOpns`,
  `deregisterOpns`, `sendOpns`, `sellOpns`, `cancelOpnsListing`, `buyOpns`.
- `samooth/opns_resolver` — resolución de nombres y Express middleware firmado:
  <https://github.com/samooth/opns_resolver>

## APIs

- 1Sat Stack: <https://api.1sat.app/1sat/docs>
- Overlay endpoints usados en este repo: `/opns/origin/:name`,
  `/opns/mine/:name`, `POST /opns/origins`, `/opns/overlay/*`.

## Nota de versiones

Las firmas de `@1sat/actions` y `@1sat/templates` se verificaron contra las
versiones locales `0.0.196` y `0.0.30`. Comprueba siempre el paquete instalado
en tu proyecto: las APIs pueden cambiar entre versiones.
