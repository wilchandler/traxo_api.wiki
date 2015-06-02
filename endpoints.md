### \#get_trips(args={})
Retrieves a collection of the user's trips matching the given parameters.  

Optional argument keys:  
- _:segments_  
- _:start_  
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

### \#get_trip(id, args={})
Retrieves the user's trip with the given id.  

Optional argument keys:  
_:segments_ (boolean, include travel segments or not)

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


### \#get_past_trips(args={})
Retrieves past trips.

_Optional argument keys same as \#get_current_trip_

### \#get_trip_oembed(id)
Retrieves the user's trip with the given id in the oEmbed format.

### \#create_trip(args)
Creates a trip for the user from the given "args" Hash.

Required argument keys:  
- _:destination_ (String, i.e. 'Little Rock, AR, US')  
- _:start_datetime_    
- _:end_datetime_  

Optional argument keys:  
- _:personal_  
- _:business_  
- _:privacy_  
- _:headline_  
- _:first_name_  
- _:last_name_  


### \#update_trip(id, args)
Updates the user's trip that has the given id to have the properties from the given "args" Hash.

_Optional argument keys include all of the required and optional keys of \#create_trip._

### \#delete_trip(id)
Deletes the user's trip with the given ID.
