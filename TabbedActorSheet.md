**TabbedActorSheet** is a class designed to make it easier to create a custom actor sheet with tabs.

### Example

```typescript
import { TabbedActorSheet, type SheetTab } from '@revolutionarygamesco/common-foundryvtt'

const MODULE_ID = 'example'

interface ExampleData {
  description: string
}

const text: SheetTab<ExampleSheet> = {
  id: 'text',
  icon: 'fa-regular fa-file-lines,
  templates: { default: `modules/${MODULE_ID}/templates/text.hbs` },
  async prepareContext (sheet, context) {
    context.text = sheet.system.description
  }
}

export class ExampleSheet extends TabbedActorSheet<ExampleData> {
  static override tabs: readonly SheetTab<ExampleSheet>[] = [text]
  static override tabLabelPrefix = `${MODULE_ID}.tabs`

  static PARTS = {
    header: { template: `modules/${MODULE_ID}/templates/header.hbs` }
  }
}

Hooks.once('init', () => {
  foundry.applications.apps.DocumentSheetConfig.registerSheet(
    Actor, MODULE_ID, ExampleSheet, { types: ['example'], makeDefault: true }
  )
})
```

### See also
* [SheetTab](./SheetTab)