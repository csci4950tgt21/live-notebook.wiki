The configuration of the extension is located as part of the VSCode Workspace settings in (`File`-`Preferences`-)`Settings`-`Extensions`-`Live Notebook`. Create the records for `live-notebook.*` if they do not exist, even though default configs should be usually loaded the first time you try to edit this.

## Regular Expressions
All regular expressions for types of string that you wish to match will be under `live-notebook.regexes` of the configuration. It is a list of specifications of types and regular expressions, each of which contains the following fields,

| field | type | value |
|-------|------|-------|
|  type |string| a name for the type of strings that the following regex matches, to be referenced in the API Section (`live-notebook.apis`) of the configuration |
| regex |string| a regular expression to specify the type of strings |


For example, one entry in this section for URL could look like
```javascript
// "live-notebook.regexes" : [
// ...
	{
		"type": "URL",
		"regex": "(?<=\\s|^)(https?://)?(www\\.)?[a-z0-9]+([\\-\\.]{1}[a-z0-9]+)*\\.[a-z]{2,5}(:[0-9]{1,5})?(/.*)?(?=\\s|$)"
	}
// ...
// ]
```

## APIs
APIs are defined in the `live-notebook.apis` section of the configuration. An API can have several different combinations of fields depending on how it works, so it is important that you understand your API's request and response formats before attempting to enter it into the configuration. Helpful examples may be found [here](https://github.com/csci4950tgt21/live-notebook/wiki/Explained-API-Examples).

| field | type | value |
|-------|------|-------|
|  name |string| The name of the API. The name will be used for display only. Internally, each API is given a unique ID when loaded. |
| url |string| The url of the API. The url may contain necessary url search parameters at the end, such as ?apikey=42, if so these values can be left there, or defined in the query field. Behavior is undefined when putting parameters in both the url and the query field, so please choose one or the other. Also note that parameters may need to instead be present in the headers or the body field depending on the type of API. |
| method |string| The Method by which to make a request to the API. Supported methods are POST, GET, and VirusTotal. VirusTotal is specific to the VirusTotal v3 API, and does not apply for all VirusTotal APIs. |
| type |list of strings| The field type corresponds to a user defined type in `live-notebook.regexes`. An API can have multiple types defined, and will be called on all matching tokens of those types. |
| mapping |JSON| The mapping field helps the extension map values from an API response to an internal common data model. This helps us display results from diverse APIs in a similar manner, but is somewhat limiting in the names of fields. For an in depth explanation look [here](https://github.com/csci4950tgt21/live-notebook/wiki/Mapping-(API-to-Hover)). |
| headers |JSON| If your API requires headers they should be defined here, as a set (not a list) of JSON fields. Check [API Examples](https://github.com/csci4950tgt21/live-notebook/wiki/Explained-API-Examples) for a case study. |
| body |JSON| If your API request is done via a POST request it may require a body. The body can be added as a set of JSON fields in the body field. Check [API Examples](https://github.com/csci4950tgt21/live-notebook/wiki/Explained-API-Examples) for a case study. |
| query |LIST OF JSON| The query field is meant for search parameters that would normally be in the url, such as ?apikey=42. Each list entry in the query field should have a `"name"` field such as `"name":"apikey"` and a `"value"` field, such as `"value":"42"`. Check [API Examples](https://github.com/csci4950tgt21/live-notebook/wiki/Explained-API-Examples) for a case study. |
| vturl2 |string| The vturl2 field is specific to the VirusTotal v3 API, for the analysis request. It should likely be `https://www.virustotal.com/api/v3/analyses/` |


###### How to add the token to your search?
You may see `{live-notebook.stringOfInterest}` in examples, or you may be wondering how to add the URL, IP, or EMAIL address found by the extension into your API request. This is done with `{live-notebook.stringOfInterest}`. For any instance in the configuration where this value is found it will be identified and replaced with the token being search by the URL. Examples of places where you could use this string would be in the fields url, query, headers and body. Helpful examples may, again, may be found [here](https://github.com/csci4950tgt21/live-notebook/wiki/Explained-API-Examples).

###### How does the API used in the sidebar work with the configuration?
The sidebar API is designated with the boolean value `isSidePanelAPI` set to true in an APIs JSON. Only one API with that flag is selected to be used internally, and other APIs with the flag are discarded on load. Currently, the extension is hard coded to use the [whoisxmlapi](https://www.whoisxmlapi.com/). This may be a good place to start, if users wish to continue development of the extension.