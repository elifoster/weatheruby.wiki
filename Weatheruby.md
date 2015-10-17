Weatheruby is the main entry point class for the gem. It `include`s the methods from [[Weather::Actions]].

## Constructor
To work with any Weatheruby methods, you must first have an instance of it. 

### Arguments
* `api_key`: (`String`) Your personal API key obtained on sign up for Weather Underground.
* `language`: (`String`) The language code you would like to use.
* `use_pws`: (`Boolean`) Whether to use the Personal Weather Station feature.
* `use_bestfct`: (`Boolean`) Whether to use BestForecast.

### Example
``` ruby
client = Weatheruby.new('abcdefghijklmop', 'ES', false, true)
```

## Methods
### get
Performs a generic HTTP GET request. This method should generally not be used by a standard user, unless there is not a method for a particular action/feature.

#### Arguments
* `feature`: (`String`) The "feature" parameter, defined by the Wunderground API.
* `location`: (`String`) The location of the query.
* `autoparse`: (`Boolean`) Whether to automatically parse the response.

#### Return
Returns a parsed full response JSON, or the raw HTTPMessage if `autoparse` is true. The format of the JSON is dependent on the `feature` and `location`.

#### Example
This method shouldn't be used by normal users.