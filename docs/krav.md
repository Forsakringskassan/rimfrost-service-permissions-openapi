# Krav — Permissions OpenAPI

## FKPOC-1605 — `anvandare: Idtyp` i SidPermissionRequest (1.0.0)

### Bakgrund

Identitet (typ + värde) beskrivs med komponenten `Idtyp { typId, varde }` i Rimfrosts kontrakt. Bodyn i `POST /hasSidPermission` (`SidPermissionRequest`) hade i stället de platta fälten `idTyp`/`idVarde`. Normen och övriga avvikare beskrivs i berättelsen FKPOC-1596.

### Krav

- **IDN-FR-01.1** En identitet (typ + värde) i ett request- eller response-body ska beskrivas med komponenten `Idtyp`, som har de obligatoriska strängfälten `typId` och `varde`.
- **IDN-FR-01.2** Ett schema som innehåller en identitet ska referera till `Idtyp` (`$ref`) under ett beskrivande fältnamn, i stället för att ha platta identitetsfält.
- **IDN-FR-01.3** Beskrivningstexter (description, felmeddelanden) ska använda namnen `typId`/`varde`.
- **IDN-FR-01.4** Ett kontrakt där `$ref` till `Idtyp` står med syskon-keywords (t.ex. `description`) ska vara OpenAPI 3.1.0, så att `$ref` kan skrivas direkt utan `allOf`-wrapper.
- **IDN-FR-04.1** `SidPermissionRequest` ska ha det obligatoriska fältet `anvandare` av typen `Idtyp` i stället för `idTyp`/`idVarde`.
- **IDN-FR-04.2** Kontraktet släpps som en ny major-version (1.0.0) med en CHANGELOG-post som beskriver den brytande ändringen. Version och CHANGELOG skapas av release-workflowen utifrån `feat!`-commiten med `BREAKING CHANGE`, inte för hand.
