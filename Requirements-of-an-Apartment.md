This page serves to document the structure of a HostMe residence listing in a more intuitive way than a DB schema.
# Primary Information
- `string` listing ID
- `string` building name
- `string` room #
- `string` street address
  - `number` NPA
  - `string` locality
- `number` monthly rent
- `number` number of beds
- `number` area (m²)
- `boolean` furniture provided
- `string` bathroom
- `string` kitchen
- `string` laundry
- `boolean` pets allowed
- `array[Image]` preview photos
  - `reference` image path `format: projects/{project#}/storage/{database}/files/apartments%2F{proprietor_name_room}`

`image path` is the actual field stored in the Firebase document and references the directory of `preview photos` that will be stored in the `Listing` object.
## Administrative Data
- `boolean` available
- `string` proprietor
- `string` uid
- `number` utilities cost
- `number` security deposit
- `number` lease duration (months)
- `timestamp` current lease start date

The `available` and `current lease start date` fields are mutually exclusive: there will only be a lease timestamp
if the apartment is currently unavailable.
## Meta Data/ Additional Supported Fields 
_These items are not necessary for every listing, but may exist and need to be stored somewhere._
- `timestamp` opening date
- `array[string]` amenities
- `array[string]` terms of residence
---
```
This space may be used later to define apartments that were collected via a web scraper rather than posted by a
HostMe user, a workflow that is not currently supported by our business model.
```