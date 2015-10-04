_Note: Example return values assume that the client is configured to use the default response format (body parsed into Hash or Array)_

### \#get_air_segments(args={})
Retrieves a collection of the user's air segments (flights).

Optional argument keys:
* _:status_ 'Past Date', 'Active', 'All', or 'Deleted'
* _:start_ Date or yyyy-mm-dd String or 'today' (**default:** 'today')
* _:end_ Date or yyyy-mm-dd String or 'today' (**default:** 'today')

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')

args = { status: 'Active', start: '2015-06-07', end: '2015-07-07' }
t.get_air_segments(args) # => [{...}, {...}, ...]
```

### \#get_air_segment(id)
Retrieves the user's air segment (flight) with the corresponding ID

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')

t.get_air_segment(123456) # => { id: "123456", ... }
```

### \#create_air_segment(args)
Creates an air segment on Traxo for the authorized user

Required argument keys:
* _:trip_id_
* _:origin_ String (3-character airport code)
* _:destination_ String (3-character airport code)
* _:departure_datetime_ Time or String (iso8601 time format)
* _:arrival_datetime_ Time or String (iso8601 time format)
* _:airline_ String (ICAO or IATA code or airline name)
* _:flight_num_

Optional argument keys:
* _:seat_assignment_
* _:confirmation_no_
* _:number_of_pax_
* _:price_
* _:currency_
* _:phone_
* _:first_name_
* _:last_name_

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')

args = {
  trip_id: 12345,
  origin: 'ORD',
  destination: 'LIT',
  departure_datetime: Time.new(2015, 07, 04, 11, 0, 0, '-05:00'),
  arrival_datetime: '2015-07-04T13:00:00-05:00',
  airline: 'AA',
  flight_num: 321,
  seat_assignment: '3A',
  confirmation_no: '123456789',
  number_of_pax: 1,
  price: 300,
  currency: 'USD',
  phone: '555-555-5555',
  first_name: 'Wil',
  last_name: 'Chandler'
}
t.create_air_segment(args) # => { id: "123456", ... }
```

### \#update_air_segment(id, args)
Updates the authorized user's air segment with the given ID to have the provided arguments

_Optional argument keys include the required and optional argument keys of #create_air_segment_
```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')

args = { airline: 'Southwest Airlines' }
t.update_air_segment(12346, args) # => { id: "123456", ... }
```


###delete_air_segment(id, args)
Deletes the authorized user's air segment with the given ID

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')

t.delete_air_segment(123456) # => {}
```