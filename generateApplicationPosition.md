**generateApplicationPosition** is a method that returns the `Partial<foundry.types.ApplicationPosition>` you need to pass to [setPosition](https://foundryvtt.com/api/classes/foundry.applications.api.ApplicationV2.html#setposition) or the `position` property of [DEFAULT_OPTIONS](https://foundryvtt.com/api/classes/foundry.applications.api.ApplicationV2.html#default_options) when you create an [ApplicationV2](https://foundryvtt.com/api/classes/foundry.applications.api.ApplicationV2.html).

### Parameters

#### `options: ApplicationPositionOptions`

An options object. Each property is optional.

##### `height?: number | 'auto'`

A whole number or `'auto'` is passed through. A number less than 1 is used to calculate the height as a percentage of the window height (e.g., `0.5` would calculate the height as half the window’s inner height).

_Default:_ `0.5`

##### `width?: number | 'auto'`

A whole number or `'auto'` is passed through. A number less than 1 is used to calculate the width as a percentage of the window width (e.g., `0.5` would calculate the width as half the window’s inner width).

_Default:_ `0.5`

##### `left?: number`
The pixels to the left of the window where the panel should appear.

_Default:_ The panel is centered horizontally in the window.

##### `top?: number`
The pixels from the top of the window where the panel should appear.

_Default:_ The panel is centered vertically in the window.

##### `viewport?: { innerHeight: number, innerWidth: number }`
The viewport in which the application will appear. Useful for testing, but probably best left to the default in production.

_Default:_ `window`

### Returns

A `Partial<foundry.types.ApplicationPosition>` that you can pass to [setPosition](https://foundryvtt.com/api/classes/foundry.applications.api.ApplicationV2.html#setposition) or the `position` property of [DEFAULT_OPTIONS](https://foundryvtt.com/api/classes/foundry.applications.api.ApplicationV2.html#default_options) when you create an [ApplicationV2](https://foundryvtt.com/api/classes/foundry.applications.api.ApplicationV2.html).

### Examples

```typescript
import { generateApplicationPosition } from '@revolutionarygamesco/common-foundryvtt'

const { ApplicationV2, HandlebarsApplicationMixin } = foundry.applications.api

export class MyApplication extends HandlebarsApplicationMixin(ApplicationV2) {
  static DEFAULT_OPTIONS = {
    id: 'my-app',
    tag: 'section',
    /**
     *  This will create a panel that’s two-thirds of the window’s height,
     *  half its width, and centered within it.
     **/
    position: generateApplicationPosition({ height: 2/3, width: 1/2 })
  }
}
```