## Getting Started

To install the Revolutionary Games Common Foundry VTT Library in your project, run:

```console
npm install @revolutionarygamesco/common-foundryvtt --save
```

You can then add methods from the library and call them like this:

```typescript
import { generateID } from '@revolutionarygamesco/common-foundryvtt'

const id = generateID() // A random, 16-digit alphanumeric string
```

## Types

This library provides Typescript types for Foundry VTT (verified as of v14), which makes it incompatible with other attempts to provide such types, like [fvtt-types](https://github.com/League-of-Foundry-Developers/foundry-vtt-types).

If you import any methods from this library, it will add all of the types to your global namespace (under `foundry.`, e.g., `foundry.documents.JournalEntry`). If you just want the types but don’t have any use for any other methods, you can include them by adding this to any file in your project:

```typescript
import '@revolutionarygamesco/common-foundryvtt'
```

## Testing

This library ships mocks for [Vitest](https://vitest.dev/) that cover some of Foundry’s methods and objects (including `game` and `foundry`). Add it to your `vitest.config.ts` like so:

```typescript
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    setupFiles: ['@revolutionarygamesco/common-foundryvtt/mocks/setup'],
    unstubGlobals: true
  }
})
```

## Methods

### Application classes

* [TabbedActorSheet](./TabbedActorSheet)
* [TabbedItemSheet](./TabbedItemSheet)

### Utility methods

* [findFolder](./findFolder)
* [generateApplicationPosition](./generateApplicationPosition)
* [getClickedDocument](./getClickedDocument)
* [getDroppedDocument](./getDroppedDocument)
* [generateID](./generateID)
* [getID](./getID)
* [getPronouns](./getPronouns)
* [loadDocument](./loadDocument)
* [makeLink](./makeLink)

### Wrappers

* [check](./check)
* [drawDescription](./drawDescription)
* [drawGuarded](./drawGuarded)
* [drawName](./drawName)
* [drawStr](./drawStr)
* [registerAPI](./registerAPI)
* [roll](./roll)
* [rollTable](./rollTable)
* [scopeLocalizer](./scopeLocalizer)
* [whisper](./whisper)

### Mocks

* [mockActor](./mockActor)
* [mockActors](./mockActors)
* [mockChatMessage](./mockChatMessage)
* [mockCollection](./mockCollection)
* [mockDocument](./mockDocument)
* [mockDragData](./mockDragData)
* [mockFolders](./mockFolders)
* [mockFromUuid](./mockFromUuid)
* [mockHooks](./mockHooks)
* [mockItem](./mockItem)
* [mockItems](./mockItems)
* [mockJournal](./mockJournal)
* [mockJournalEntry](./mockJournalEntry)
* [mockLocalize](./mockLocalize)
* [mockModules](./mockModules)
* [mockRoll](./mockRoll)
* [mockTables](./mockTables)
* [mockUser](./mockUser)