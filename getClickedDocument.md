**getDroppedDocument** is a method that takes an HTML element, finds the `data-entry-id` on it or its nearest ancestor, looks that ID up in a specified [Collection](https://foundryvtt.com/api/classes/foundry.utils.Collection.html), and returns the document (if found).

### Parameters

#### `el: HTMLElement`

The HTML element to start from — usually from the `target` property of a [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent).

#### `collection: foundry.utils.Collection<string, T>`

The collection to search in (e.g., `game.actors` or `game.items`).

### Returns

The document that the clicked item refers to or `null` if it could not be found.

### Examples

```typescript
import { getClickedDocument } from '@revolutionarygamesco/common-foundryvtt'

addEventListener('click', (event: Event) => {
  const actor = getClickedDocument<foundry.documents.Actor>(event.target, game.actors)
  if (!actor) return
  event.target.innerHTML = actor.name
})
```