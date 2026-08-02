**mockHooks** mocks Foundry’s [Hooks](https://foundryvtt.com/api/classes/foundry.helpers.Hooks.html) class to help you test your hooks.

### Examples

```typescript
import { describe, it, expect } from 'vitest'
import { mockHooks } from '@revolutionarygamesco/common-foundryvtt/mocks'

describe('testRun', () => {
  it('runs the hook', () => {
     const hooks = mockHooks()
     Hooks.on('someEvent', (a: number) => {})
     Hooks.call('someEvent', 42)
    expect(hooks.call).toHaveBeenCalledWith('someEvent', 42)
  })
})
```