**SheetTab** is an interface used to define tabs for [TabbedActorSheet](./TabbedActorSheet) and [TabbedItemSheet](./TabbedItemSheet). It is augmented by a generic type parameter called `S` that extends `Sheet` (an intersection of [HandlebarsApplication](https://foundryvtt.com/api/classes/foundry.HandlebarsApplication.html) and [DocumentSheetV2](https://foundryvtt.com/api/classes/foundry.applications.api.DocumentSheetV2.html), as you would get from [HandlebarsApplicationMixin](https://foundryvtt.com/api/functions/foundry.applications.api.HandlebarsApplicationMixin.html)). Most of these properties are optional; provide them if they help with your tab, or leave them blank to skip over them if they don’t help in your case.

### Properties

#### `id: string`

The tab’s unique ID.

#### `templates: Record<string, string>`

A dictionary of templates associated with this tab.

If the tab only has one template, define it as the `default` property, like so:

```typescript
import { type SheetTab } from '@revolutionarygamesco/common-foundryvtt/app'

const example: SheetTab = {
  id: 'example',
  templates: { default: 'modules/example/templates/example.hbs' }
}
```

If you have something more complex, with various templates that you use depending on the state of the application, you can define those here, but they won’t work on their own unless you also define a `getTemplate` function.

#### `icon?: string`

The Font Awesome class used by Foundry VTT to provide an icon for the tab in its standard rendering.

#### `actions?: Record<string, (this: S, ...args: any[]) => unknown>`

Click handlers and other such actions that your tab can handle.

#### `dropSelectors?: string[]`

An array of CSS selectors that will be set up to listen for drop events. To be useful, you will also need to define an `onDrop` method to handle those events (_see below_).

#### `getTemplate?(sheet: S): string`

A method used with `templates` to determine which template to render.

#### `prepareContext?(sheet: S, context: Record<string, any>): void | Promise<void>`

A method that is called by the sheet’s [_preparePartContext](https://foundryvtt.com/api/classes/foundry.applications.apps.DocumentSheetConfig.html#_preparepartcontext) method to prepare context for the tab.

#### `prepareSubmitData?(sheet: S, submitData: Record<string, any>): void`

A method that is called by the sheet’s [_prepareSubmitData](https://foundryvtt.com/api/classes/foundry.applications.api.DocumentSheetV2.html#_preparesubmitdata) to handle data for the tab when submitted.

#### `onDrop?(sheet: S, event: DragEvent): boolean | Promise<boolean>`

A method that is called by the sheet’s `_onDrop` (from [ActorSheetV2](https://foundryvtt.com/api/classes/foundry.applications.sheets.ActorSheetV2.html#_ondrop) or [ItemSheetV2](https://foundryvtt.com/api/classes/foundry.applications.sheets.ItemSheetV2.html#_ondrop), depending on `S`) method to handle drop events for the tab.

#### `onRender?(sheet: S, element: HTMLElement): void`

A method that is called by the sheet’s [_onRender](https://foundryvtt.com/api/classes/foundry.applications.api.DocumentSheetV2.html#_onrender) method to handle any special rendering that the tab may require.

### Examples

```typescript
import { type SheetTab } from '@revolutionarygamesco/common-foundryvtt/app'
import ExampleSheet from './sheet.ts'

const basic: SheetTab<ExampleSheet> = {
  id: 'basic',
  templates: { default: 'modules/examples/templates/basic.hbs' }
}

const dynamic: SheetTab<ExampleSheet> = {
  id: 'context',
  templates: { default: 'modules/examples/templates/basic.hbs' },
  prepareContext (sheet: ExampleSheet, context: Record<string, any>): void | Promise<void> {
    context.headline = 'This tab has a headline!'
  }
}

const multiTemplate: SheetTab<ExampleSheet> = {
  id: 'multi-tpl',
  templates: {
    view: 'modules/examples/templates/view.hbs',
    edit: 'modules/examples/templates/edit.hbs'
  },
  getTemplate (sheet: ExampleSheet): string {
    return sheet.mode === 'edit'
      ? this.templates.edit
      : this.templates.view
  }
}

const clickable: SheetTab<ExampleSheet> = {
  id: 'click',
  templates: { default: 'modules/examples/templates/click.hbs' },
  actions: {
    async onClick (this: ExampleSheet, _event: PointerEvent, target: HTMLElement) {
      console.log('Click!')
    }
  }
}

const submittable: SheetTab<ExampleSheet> = {
  id: 'submittable',
  templates: { default: 'modules/examples/templates/submittable.hbs' },
  prepareSubmitData (sheet: ExampleSheet, submitData: Record<string, any>): void {
    submitData.submitted = true
    submitData.data = { text: 'Hello, world!' }
  }
}

const renderable: SheetTab<ExampleSheet> = {
  id: 'renderable',
  templates: { default: 'modules/examples/templates/renderable.hbs' },
  onRender (sheet: ExampleSheet, element: HTMLElement): void {
    console.log('This tab is rendering.')
  }
}
```