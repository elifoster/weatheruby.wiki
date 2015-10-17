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
# etc
}
```

### simple_forecast
Gets the basic forecast information for the location. Only gets the forecast for the next week.

#### Arguments
* `location`: (`String`) The place to get the forecast for.

#### Return
A hash containing hashes of information. Sub-hashes are named as their "period", or the day in relation to the current day. For example: 0 is today, 1 is tomorrow, etc. It does not organize itself by weekday. That is what the weekday_name key is for.

``` ruby
{
  0 => {
    :weekday_name => "Saturday",
    :text => "Overcast. High 67F. Winds light and variable.",
    :text_metric => "Showers early, then cloudy in the afternoon. High 19C. Winds light and variable. Chance of rain 40%."
  },
  1 => {
    :weekday_name => "Saturday Night",
    :text => "Cloudy. Low 56F. Winds light and variable.",
    :text_metric => "Rain showers this evening with overcast skies overnight. Low 13C. Winds light and variable. Chance of rain 40%."
  },
  2 => {
    :weekday_name => "Sunday",
    :text => "Cloudy with showers. High 61F. Winds light and variable. Chance of rain 50%.",
    :text_metric => "Cloudy with occasional rain showers. High 16C. Winds light and variable. Chance of rain 60%."
  },
# etc
}
```

### complex_forecast
Gets more complicated forecast information for the location. Only gets the forecast for the next three days.

#### Arguments
* `location`: (`String`) The place to get the forecast for.

#### Return
A hash containing hashes of information. Sub-hashes are named as their "period", or the day in relation to the current day. For example: 0 is today, 1 is tomorrow, etc. It does not organize itself by weekday. Unlike simple_forecast, you do not get very many strings in this method.

``` ruby
{
  0=>{
    :high_f=>67,
    :high_c=>19,
    :low_f=>56,
    :low_c=>13,
    :conditions=>0,
    :snow=>{
      :snow_total_in=>0.0,
      :snow_total_cm=>0.0,
      :snow_night_in=>0.0,
      :snow_night_cm=>0.0,
      :snow_day_in=>0.0,
      :snow_day_cm=>0.0
    },
    :quantative_precipitation=>{
      :qpf_total_in=>0.0,
      :qpf_total_cm=>nil,
      :qpf_night_in=>0.0,
      :qpf_night_cm=>nil,
      :qpf_day_in=>0.0,
      :qpf_day_cm=>nil
    },
    :wind=>{
      :average_mph=>4,
      :average_kph=>6,
      :average_dir=>"SSW",
      :average_temp=>201,
      :max_mph=>5,
      :max_kph=>8,
      :max_dir=>"SSW",
      :max_temp=>201
    }
  },
  1=>{
    :high_f=>61,
    :high_c=>16,
    :low_f=>53,
    :low_c=>12,
    :conditions=>0,
    :snow=>{
      :snow_total_in=>0.0,
      :snow_total_cm=>0.0,
      :snow_night_in=>0.0,
      :snow_night_cm=>0.0,
      :snow_day_in=>0.0,
      :snow_day_cm=>0.0
    },
    :quantative_precipitation=>{
      :qpf_total_in=>0.11,
      :qpf_total_cm=>nil,
      :qpf_night_in=>0.02,
      :qpf_night_cm=>nil,
      :qpf_day_in=>0.09,
      :qpf_day_cm=>nil
    },
    :wind=>{
      :average_mph=>3,
      :average_kph=>5,
      :average_dir=>"WSW",
      :average_temp=>241,
      :max_mph=>5,
      :max_kph=>8,
      :max_dir=>"WSW",
      :max_temp=>241
    }
  },
# etc.
```

### simple_forecast_20day
Everything is exactly the same as `simple_forecast`, except that it gets the data for the next twenty days.

### complex_forecast_10day
Everything is exactly the same as `complex_forecast`, except that it gets the data for the next ten days.