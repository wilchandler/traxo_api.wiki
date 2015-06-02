##Member Endpoints
### \#get_member => Traxo::Member
Returns a Traxo::Member object with the authorizing user's Traxo information.

### \#get_stream(args = {}) => Array (from parsed JSON)
Returns the 'travel stream' for the authorizing user's Traxo account.  

Optional argument keys:  
* _:offset_  
* _:limit_  