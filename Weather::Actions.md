The module for pretty much all Wunderground actions.

## Methods
### alerts
Gets alert information for a location.

#### Arguments
* `location`: (`String`) The place to get the alert data for.

#### Return
Returns a hash of hashes containing the relevant information, or nil. It has multiple sub-hashes because sometimes a place can have multiple alerts. Fancy.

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
A hash of two integers for the moon phase information. The age key in the has contains the moon's age in days, and the illumination key contains the percentage of how illuminated it is.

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
Returns a hash containing relevant weather information.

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