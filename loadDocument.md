**loadDocument** is a method that will take a UUID and return the full document.

### Parameters

#### `uuid: string`

The UUID of the document that you would like to load.

#### `type?: string`

A filter that requires that the document match the given type (e.g., `'Actor'`, `'Item'`, `'JournalEntry'`, etc.).

#### `subtype?: string`

A filter that requires that the document match the given subtype (the `type` property on the document).

### Returns

A Promise of the document dropped if it _(a)_ can be found and _(b)_ matches the `type` and `subtype` provided, or `null` otherwise.

### Examples

```typescript
import { loadDocument } from '@revolutionarygamesco/common-foundryvtt'

const actor = await loadDocument<foundry.documents.Actor>('Actor.1111111111111111', 'Actor', 'character')
```