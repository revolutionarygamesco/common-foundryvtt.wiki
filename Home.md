## Getting Started

To install the Revolutionary Games Common Foundry VTT Library Library in your project, run:

```console
npm install @revolutionarygamesco/common-foundryvtt --save
```

You can then add methods from the library and call them like this:

```typescript
import { generateID } from '@revolutionarygamesco/common-foundryvtt'

const id = generateID() // A random, 16-digit alphanumeric string
```

## Methods

### Methods

* [getDroppedDocument](./getDroppedDocument)
* [generateID](./generateID)
* [getID](./getID)
* [getPanelDimensions](./getPanelDimensions)
* [makeLink](./makeLink)

### Wrappers

* [drawDescription](./drawDescription)
* [drawName](./drawName)
* [roll](./roll)
* [rollTable](./rollTable)

### Mocks

* [mockDragData](./mockDragData)
* [mockFromUuid](./mockFromUuid)
* [mockLocalize](./mockLocalize)
* [mockRoll](./mockRoll)
* [mockTable](./mockTable)