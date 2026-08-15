**mockJournal** is a mock for a [Collection](https://foundryvtt.com/api/classes/foundry.utils.Collection.html) of journal entries (like `game.journal`). The mock is rather bare, really only covering `get`.

### Examples

```typescript
import { beforeEach, afterEach, describe, expect, it, vi } from 'vitest'
import { getID } from '@revolutionarygamesco/common-foundryvtt'
import { mockJournal, mockJournalEntry } from '@revolutionarygamesco/common-foundryvtt/mocks'

const entry = mockJournal({ name: 'Test' })
const dict: Record<string, foundry.documents.JournalEntry> = {}
dict[getID(entry.uuid)] = item
mockJournal(dict)
```