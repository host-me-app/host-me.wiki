This page serves to document the structure of a HostMe residence listing in a more intuitive way than a DB schema.
# Primary Information
- `string` building name
- `string` room #
- `string` address
- `number` monthly rent
- `number` number of occupants
- `boolean` furniture provided
- `string` bathroom
- `string` kitchen
- `string` laundry
- `boolean` pets allowed
- `Image` preview photos
## Administrative Data
- `string` proprietor
- `number` utilities cost
- `string` minimum lease duration
## Meta Data/ Additional Supported Fields 
_These items are not necessary for every listing, but may exist and need to be stored somewhere._
- `string` x
---
```
This space may be used later to define apartments that were collected via a web scraper rather than posted by a
HostMe user, a workflow that is not currently supported by our business model.
```