**TabbedItemSheet** is a class designed to make it easier to create a custom item sheet with tabs.

### Example

```typescript
import { TabbedItemSheet } from '@revolutionarygamesco/common-foundryvtt/app'
import exampleTab from './tabs/example.ts'

const MODULE_ID = 'example'

interface ExampleData {
  description: string
}

export class ExampleSheet extends TabbedItemSheet<ExampleData> {
  static override tabs: readonly SheetTab<ExampleSheet>[] = [exampleTab]
  static override tabLabelPrefix = `${MODULE_ID}.tabs`

  static PARTS = {
    header: { template: `modules/${MODULE_ID}/templates/header.hbs` }
  }
}

Hooks.once('init', () => {
  foundry.applications.apps.DocumentSheetConfig.registerSheet(
    foundry.documents.Item, MODULE_ID, ExampleSheet, { types: ['example'], makeDefault: true }
  )
})
```

### See also
* [SheetTab](./SheetTab)