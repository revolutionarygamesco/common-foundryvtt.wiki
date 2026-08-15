**mockItems** is a mock for a [Collection](https://foundryvtt.com/api/classes/foundry.utils.Collection.html) of items (like `game.itemss`). The mock is rather bare, really only covering `get`.

### Examples

```typescript
import { beforeEach, afterEach, describe, expect, it, vi } from 'vitest'
import { getID } from '@revolutionarygamesco/common-foundryvtt'
import { mockItems, mockItem } from '@revolutionarygamesco/common-foundryvtt/mocks'

const item = mockItem({ name: 'Test' })
const dict: Record<string, foundry.documents.Item> = {}
dict[getID(item.uuid)] = item
mockItems(dict)
```