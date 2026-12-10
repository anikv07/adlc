# Domain contract: <name>

Owner domain: <one of: crm | marketing | documents | websites | receptionist | benefits | inventory | pos | platform>
Version: <semver>  ·  Location: contracts/<domain>/<name>.<ext>  ·  Consumers: <domains>

## Entities owned
| Entity | Primary key | Tenant key | Owner-only write? |
|---|---|---|---|

## Operations / events
| Name | Kind (command, query, event) | Idempotency key | Ordering guarantee | Errors |
|---|---|---|---|---|

## State transitions
`<entity>: <from> --<event>--> <to>` (actor, guard condition)

## Compatibility
- Breaking change? yes / no. If yes: deprecation window and consumer list.
- Migration: expand → dual-write or dual-read → contract.

## Graphify impact
Graph commit: <hash>. Dependents checked: <list>. Unverified edges: none | <list>.

## Black-box surface
The Verifier tests this contract directly. Examples that must pass:
- <request/response or event sample>
