The module for pretty much all Wunderground actions.

## Methods
### alerts
Gets alert information for a location.

#### Arguments
* `location`: (`String`) The place to get the alert data for.

#### Return
Returns a of hashes containing the relevant information, or nil. It has multiple sub-hashes because sometimes a place can have multiple alerts. Fancy.

``` ruby
{ 
  0 => {
    :type => 'WIN',
    :description => 'This weather sure is shitty.',
    :date => 'It started this time',
    :expires => 'But it will end at this time',
    :message => 'Here is a message for you'
  },
}
```

### moon_phase
Gets the current moon phase of the location.

#### Arguments
* `location`: (`String`) The place to get the phase for.

#### Return
A `Hash` of two integers for the moon phase information. The age key in the has contains the moon's age in days, and the illumination key contains the percentage of how illuminated it is.

``` ruby
{
  :age => 10,
  :illuminated => 69
}
```

### conditions
Gets weather conditions for the location.

#### Arguments
* `location`: (`String`) The location to get the weather report for.

#### Return
Returns a `Hash` containing relevant weather information.

``` ruby
{
  :full_name => "Portland, OR",
  :city_name => "Portland",
  :state_abbreviation => "OR",
  :state_name => "Oregon",
  :country => "US",
  :zip_code => 97200,
  :updated => "Last Updated on October 1, 11:56 PM PDT",
  :weather => "Overcast",
  :formatted_temperature => "61.3 F (16.3 C)",
  :temperature_f => 61.3,
  :temperature_c => 16.3,
  :humidity => 69,
  :formatted_wind => "Calm",
  :wind_direction => "SSW",
  :wind_degrees => 192,
  :wind_speed => 0.0,
  :wind_gust_speed => 4,
  :formatted_feelslike => "61.3 F (16.3 C)",
  :feelslike_f => 6,
  :feelslike_c => 16
}
```

### record_low
Gets the record low temperature for the location.

#### Arguments
* `location`: (`String`) The place to get the record low for.

#### Return
A `Hash` containing a few integers of data.

``` ruby
{
  :average_low_f=>46,
  :average_low_c=>8,
  :record_year=>1971,
  :record_low_f=>33,
  :record_low_c=>0}
}
```

### record_high
Gets the record high temperature for the location.

#### Arguments
* `location`: (`String`) The place to get the record high for.

#### Return
Returns a `Hash` containing a few integers of data.

``` ruby
{
  :average_high_f=>63,
  :average_high_c=>17,
  :record_year=>1952,
  :record_high_f=>79,
  :record_high_c=>26
}
```

### hurricane_data
Gets data for currently-happening hurricanes around the world.

#### Arguments
This method takes no arguments.

#### Return
Returns a `Hash` containing sub-hashes of hurricane data.

``` ruby
{
  "Invest 92L" => {
    :name => "92L",
    :number => "at201592",
    :category => "Invest",
    :time => "8:00 AM EDT on October 17, 2015",
    :wind_speed_mph => 30,
    :wind_speed_kts => 25,
    :wind_speed_kph => 45,
    :gust_speed_mph => nil,
    :gust_speed_kts => nil,
    :gust_speed_kph => nil
  },
  "Super Typhoon Koppu" => {
    :name => "Koppu",
    :number => "wp201524",
    :category => "Super Typhoon",
    :time => "8:00 AM EDT on October 17, 2015",
    :wind_speed_mph => 150,
    :wind_speed_kts => 130,
    :wind_speed_kph => 240,
    :gust_speed_mph => 185,
    :gust_speed_kts => 160,
    :gust_speed_kph => 295
  },
  "Typhoon Champi" => {
    :name => "Champi",
    :number => "wp201525",
    :category => "Typhoon",
    :time => "8:00 AM EDT on October 17, 2015",
    :wind_speed_mph => 105,
    :wind_speed_kts => 90,
    :wind_speed_kph => 165,
    :gust_speed_mph => 125,
    :gust_speed_kts => 110,
    :gust_speed_kph => 205
  },
  "Tropical Storm Olaf" => {
    :name => "Olaf",
    :number => "ep201519",
    :category => "Tropical Storm",
    :time => "11:00 AM EDT on October 17, 2015",
    :wind_speed_mph => 60,
    :wind_speed_kts => 50,
    :wind_speed_kph => 95,
    :gust_speed_mph => 70,
    :gust_speed_kts => 60,
    :gust_speed_kph => 95
  },
  "Tropical Cyclone Two" => {
    :name => "Two",
    :number => "sp201502",
    :category => "Tropical Cyclone",
    :time => "2:00 AM EDT on October 17, 2015",
    :wind_speed_mph => 40,
    :wind_speed_kts => 35,
    :wind_speed_kph => 65,
    :gust_speed_mph => 50,
    :gust_speed_kts => 45,
    :gust_speed_kph => 85
  }
}
```