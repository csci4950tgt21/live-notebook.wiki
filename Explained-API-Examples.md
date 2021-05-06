### EXAMPLE APIS
###### URL SEARCH PARAM API
This is an example of an api that makes use of url search parameters. Originally you might have the url field be:

`https://w;.livenotebookfakenotrealapi.com?apiKey=fakeapikey2&domainName={live-notebook.stringOfInterest}&outputFormat=JSON`

This is messy, and makes your configuration unreadable, so instead you can choose to put your API parameters into the query field. You do this by removing everything after the ? in the url. You then must define a query field of nested JSON, and, for each separate search parameter you must add a key and value. Then, internally we can rebuild the above url from the query field of the configuration when it is necessary to make an API call.

```javascript
{
    "name": "My Example API One",
    "url": "https://w;.livenotebookfakenotrealapi.com",
    "method": "GET",
    "query": {
        "apikey","fakeapikey2",
        "domainName","{live-notebook.stringOfInterest}",
        "outputFormat","JSON"
    },
    "type": [
        "URL",
        "IP",
        "EMAIL"
    ],
    "mapping": {
	"last_analysis_stats": {
		"malicious": "data.attributes.last_analysis_stats.malicious",
	},
    }
}
```

###### HEADERS API
If your API uses headers in some manner to convey data about a search, they should be added to the API JSON in the ```"headers"``` field. The name of the header goes on the left, and the value goes on the right.
```javascript
{
    ....REQUIRED API FIELDS HERE....
    "headers": {
        "x-apikey": "42fakeapikey765",
        "fieldname": "value",
        "fieldname2": "value2"
    }
}
```

###### POST API WITH BODY
***We do not support or internally use bodies with GET requests, if you add a body for a GET request it will be discarded.***
If your API requires a body to be passed with a call, then it should be added to the API JSON in the ```"body"``` field. Any JSON formatted data may be nested inside of the ```"body"``` field.
```javascript
{
    ....REQUIRED API FIELDS HERE....
    "body": {
        "threatInfo": {
	    "threatTypes": [
		"UNWANTED_SOFTWARE",
		"MALWARE",
		"THREAT_TYPE_UNSPECIFIED",
		"SOCIAL_ENGINEERING",
		"POTENTIALLY_HARMFUL_APPLICATION"
	    ],
	    "platformTypes": [
	        "ANY_PLATFORM"
	    ],
	    "threatEntryTypes": [
	        "URL"
	    ],
	    "threatEntries": [
	        {
	        "url": "{live-notebook.stringOfInterest}"
	        }
	    ]
        }
    }
}
```