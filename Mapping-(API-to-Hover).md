#### Basic Overview Of API to Hover Mapping
- Security APIs have a broad range of responses and formats. In order to account for this, the live-notebook extension uses a common data model internally, to which all API responses are mapped. This means that for each API you add into the configuration, you must include a mapping from your new APIs response to the extensions data model, so that it knows what data to display, and in which fields, in the Hover.

- Currently only JSON responses are supported.

- If beneficial to users, this may be a feature to change in future development, so that users can define their own data models for each API, instead of needing to conform to a common model.

#### Common Data Model
The following is the basic layout of the common data model. All fields are optionally displayed depending on if the config-defined API has a mapping for that field.

###### The Common Data Model
```javascript
last_modification_date: number | string,
last_analysis_stats: {
    harmless: number,
    malicious: number,
    suspicious: number,
    timeout: number,
    undetected: number,
},
reputation: number,
tags: Array<string>,
total_votes: {
    harmless: number,
    malicious: number,
},
whois: string,
link_self: string,
type: string,
harmful: string | boolean | JSON
````
#### How To Write A Mapping
When writing a mapping you need to know exactly what fields an API responds with