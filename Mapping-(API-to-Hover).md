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
When writing a mapping you need to know with exactly what fields an API responds. Then you must decide to which attribute of the common data model you want that field mapped. Once you know both, you can define or update an APIs mapping field in the configuration.

###### Example Of API Mapping
Let us say that your API returns a response of the same structure as the following:
```javascript
{
    "data": {
        "analysis": {
            "dangerous": true,
            "voteharmful": 20
        },
        "whoisreport": "The whois report would have to be a string for the current internal common data model"
    }
}
```
A mapping for this structure to the common data model may look like the following:
```javascript
{
    "mapping": {
        "harmful": "data.analysis.dangerous",
        "total_votes": {
            "malicious": "data.analysis.voteharmful"
        },
        "whois": "data.whoisreport"
    }
}
```
- Note that the common data model fields go on the left side, and the API fields go on the right.
- Note that API fields that are nested have their parent fields listed first, with periods in between.
- Note that for nested common data model fields, like `total_votes`, you do not have to define all of the subfields, only the ones you are using. In this case, malicious is defined and harmless is not.