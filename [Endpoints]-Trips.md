_Note: Example return values assume that the client is configured to use the default response format (body parsed into Hash or Array)_

### \#get_trips(args={})
Retrieves a collection of the user's trips matching the given parameters.  

Optional argument keys:  
- _:segments_  
- _:start_, Date or yyyy-mm-dd String (**default**: today) 
- _:end_
- _:since_  
- _:until_  
- _:status_  
- _:privacy_  
- _:purpose_  
- _:count_  
- _:offset_  
- _:limit_  
- _:recursive_  

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')
args = {
  start: '2014-06-02',
  end: '2015-06-02',
  limit: 3,
  privacy: 'Public',
  purpose: 'Personal'
}
t.get_trips(args) # => [{...}, {...}, {...}]
```

### \#get_trip(id, args={})
Retrieves the user's trip with the given id.  

Optional argument keys:  
_:segments_ (boolean, include travel segments or not)

```ruby
t.get_trip(123456, segments: false) # => {...}
```

### \#get_current_trip(args={})
Retrieves the trip that the user is currently taking.
 
_Optional argument keys same as \#get_trip_

### \#get_upcoming_trips(args={})
Retrieves upcoming trips.

Optional argument keys:  
- _:segments_  
- _:privacy_  
- _:purpose_  
- _:limit_  
- _:offset_

```ruby
args = { segments: true, privacy: 'Buddies Only', purpose: 'Business' }
t.get_upcoming_trips(args) # => [ {...}, ... ]
```


### \#get_past_trips(args={})
Retrieves past trips.

_Optional argument keys same as \#get_current_trip_

### \#get_trip_oembed(id)
Retrieves the user's trip with the given id in the oEmbed format.

```ruby
t.get_trip_oembed(123456) # => {...} 
```

### \#create_trip(args)
Creates a trip for the user from the given "args" Hash.

Required argument keys:  
- _:destination_, String, i.e. 'Little Rock, AR, US')  
- _:begin_datetime_, Date, Time, or ISO8601 String (yyyy-mm-dd(...))  
- _:end_datetime_  

Optional argument keys:  
- _:personal_  
- _:business_  
- _:privacy_  
- _:headline_  
- _:first_name_  
- _:last_name_  

```ruby
args = {
  destination: 'Little Rock, AR',
  begin_datetime: '2015-06-10',
  end_datetime: Date.today,
  headline: 'Fun times in the Rock!',
  personal: true,
  business: false
}
t.create_trip(args) # => { ... }
```

### \#update_trip(id, args)
Updates the user's trip that has the given id to have the properties from the given "args" Hash.

_Optional argument keys include all of the required and optional keys of \#create_trip._

```ruby
args = { end_datetime: '2015-12-25', headline: 'Bad times in the Rock. :(' }
t.update_trip(123456, args) # => { ... }
```

### \#delete_trip(id)
Deletes the user's trip with the given ID.

```ruby
t.delete_trip(123456) # => {}
```