**getDroppedDocument** is a method that will take the drop event from a [DragDrop](https://foundryvtt.com/api/classes/foundry.applications.ux.DragDrop.html) instance and return the document that was dropped.

### Parameters

#### `event: DragEvent`

The drop event.

#### `type?: string`

A filter that requires that the document match the given type (e.g., `'Actor'`, `'Item'`, `'JournalEntry'`, etc.).

#### `subtype?: string`

A filter that requires that the document match the given subtype (the `type` property on the document).

### Returns

A Promise of the document dropped if it _(a)_ can be found and _(b)_ matches the `type` and `subtype` provided, or `null` otherwise.

### Examples

```typescript
import { getDroppedDocument } from '@revolutionarygamesco/common-foundryvtt'

// Inside an ApplicationV2 drop handler
async _onDrop (event: DragEvent) {
  const character = await getDroppedDocument(event, 'Actor', 'character')
  if (!character) return
  await this.character = character
}
```