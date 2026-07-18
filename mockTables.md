**mockTables** mocks Foundry’s [RollTable class](https://foundryvtt.com/api/classes/foundry.documents.RollTable.html) so that you can test code that uses it.

### Parameters

#### `tables: Record<string, Partial<{ uuid: string, name: string, roll: number, results: foundry.documents.TableResult[] }>>`
Options concerning the roll tables you’d like to mock. The keys are UUIDs for each roll table.

_Default:_ `{}`

##### `tables[uuid].uuid`
The UUID of the roll table you’d like the mock to return (a real roll table in Foundry will always begin with `RollTable.`).

_Default:_ `RollTable.` concatenated with an ID generated using [generateID](../generateID).

##### `tables[uuid].name`
The name of the roll table you’d like the mock to return.

_Default:_ `'Mock RollTable'`

##### `tables[uuid].roll: number`
The `total` for the `roll` property that you’d like the mock to return when you call `.draw`.

_Default:_ `1`

##### `tables[uuid].results: foundry.documents.TableResult[]`
The results that you would like the mock to return when you call `.draw`. As full Foundry [Documents](https://foundryvtt.com/api/classes/foundry.abstract.Document.html), a full [TableResult](https://foundryvtt.com/api/classes/foundry.documents.TableResult.html) object would be impractical to write out. We recommend sticking to those elements that your code actually uses, as in the example below.

_Default:_

```typescript
[{
  name: 'Mock RollTable Result #1',
  description: 'This is the first result in the mock RollTable.'
} as foundry.documents.TableResult]
```

### Examples

```typescript
import { beforeEach, afterEach, describe, expect, it, vi } from 'vitest'
import { mockTables } from '@revolutionarygamesco/common-foundryvtt/mocks'
import { drawName } from '@revolutionarygamesco/common-foundryvtt'

describe('drawName', () => {
  const uuid = 'RollTable.1111111111111111'
  const roll = 10
  const name = 'Name'
  const description = 'Description'

  beforeEach(() => {
    mockTables({
      [uuid]: { uuid, name, roll, results: [{ name, description } as foundry.documents.TableResult] }
    })
  })

  afterEach(() => {
    vi.unstubAllGlobals()
  })

  

  it('draws the name from the first table result', async () => {
    const actual = await drawName('table')
    expect(actual).toBe(name)
  })
})
```