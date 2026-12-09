# rimfrost-service-permissions-openapi

OpenAPI-specifikation för Rimfrost permissions service.

## Endpoints

| Metod | Sökväg | Beskrivning |
|-------|--------|-------------|
| `POST` | `/hasSidPermission` | Kontrollera om en användare har SID-behörighet |

Exempel på body:

```json
{ "anvandare": { "typId": "116759e4-18fd-4209-849c-90abbd257d22", "varde": "123456789" } }
```

## Centrala begrepp

- **anvandare** — identiteten för den användare som kontrolleras, av typen `Idtyp`
- **Idtyp** — en identitet: `typId` (UUID för vilken typ av identifierare, t.ex. `116759e4-18fd-4209-849c-90abbd257d22` för en handläggares kortnummer) och `varde` (identifierarens värde, t.ex. ett kortnummer)
- **SID-behörighet** — behörighet som styr om en användare har tillgång till SID-funktionalitet

## Krav

Se [docs/krav.md](docs/krav.md).
