**generateID** generates a random 16-digit alphanumeric string — the sort that Foundry VTT uses for IDs.

### Returns

A random 16-digit alphanumeric string.

### Examples

```typescript
import { generateID } from '@revolutionarygamesco/common-foundryvtt'

const id = generateID() // A random 16-digit alphanumeric string.
```