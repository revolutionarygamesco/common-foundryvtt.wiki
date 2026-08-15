**mockItem** is a method designed to make it easy to create fake items for testing.

### Examples

```typescript
import { beforeEach, afterEach, describe, expect, it, vi } from 'vitest'
import { mockItem } from '@revolutionarygamesco/common-foundryvtt/mocks'

const item = mockItem({ name: 'Test', documentName: 'Item' })
```