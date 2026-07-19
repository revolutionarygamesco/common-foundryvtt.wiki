**mockUser** mocks Foundry’s [Game.user](https://foundryvtt.com/api/classes/foundry.Game.html#user) accessor method so that you can test code that uses it.

### Examples

```typescript
import { beforeEach, afterEach, describe, expect, it, vi } from 'vitest'
import { mockUser } from '@revolutionarygamesco/common-foundryvtt/mocks'

describe('mockUser', () => {
  it('mocks the user', async () => {
    mockUser()
    expect(game.user.id).toBeDefined()
    expect(game.user.name).toBeDefined()
  })
})
```