# Client
To access the CRUD (create, read, update, delete) endpoints of Traxo's API, you will need to initialize a Traxo::Client object. This object provides the wrapper methods for interacting with the API.  The available methods are documented elsewhere in this wiki.  

Some customization of this client is available, including formatting of responses (by default, json responses are returned as Hashes and Arrays of Hashes) and handling of http errors (by default, exceptions are raised via the Net::HTTP module in Ruby's standard library).

* [Client initialization](#client-initialization)
* [Formatting output](#client-formatting)
* [Handling HTTP errors](#client-errors)

***

<a name="client-initialization"></a>
## Client Initialization

### ::new(access_token, client_id, client_secret, options={}) => Traxo::Client
Returns a Traxo::Client object which provides the methods for interacting with the API.

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')
t.get_member # => Traxo::Member object
```

Available options:
* _:response_format_ =>
(see Formatting Output for details)
  * _:body_ (__default__) 
  * _:body_string_  
  * _:headers_ 
  * _:headers_string_  
  * _:code_  
  * _:http_  

* _:errors_ =>
(see Handling Errors for details)
  * _:ignore_ (__default__)  
  * _:raise_  
  * _:bool_  

<a name="client-formatting"></a>
## Formatting Output
The output format can be changed after initialization with any of these methods:

#### \#return_body!
Result of endpoint methods will be the JSON body as a Hash with symbolized keys or an Array (of Hashes).  Note that an empty Hash (which is a _truthy_ value) will be returned for successful delete methods.

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')

# This is the default behavior
t.get_trip(123456) # => { id: "123456", ... }
```

#### \#return_body_string!
Result of endpoint methods will be the JSON body as a String. Note that an empty String (which is a _truthy_ value) will be returned for successful delete methods.

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')
t.return_body_string!

t.get_trip(123456) # => "{\"id\":\"643082\", ..."
```

#### \#return_headers!
Result of endpoint methods will be the response's headers as a Hash with symbolized keys.

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')
t.return_headers!

t.get_trip(123456) # => { content_type: "application/json; charset=UTF-8", ... }
```

#### \#return_headers_string!
Result of endpoint methods will be the response's headers as a String (of JSON)

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')
t.return_headers!

t.get_trip(123456) # => { content_type: "application/json; charset=UTF-8", ... }
```

#### \#return_code!
Result of endpoint methods will be the response's status code as a Fixnum (integer)

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')
t.return_code!

t.get_trip(123456) # => 200
```

#### \#return_http_object!
This gem uses the Net::HTTP module in Ruby's standard library, so the result of (most) endpoint methods will be the raw Net::HTTPResponse (or a subclass like Net::HTTPOK).

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')
t.return_http_object!

t.get_trip(123456) # => #<Net::HTTPOK 200 OK readbody=true>
```

<a name="client-errors"></a>
## Handling HTTP Errors

#### \#ignore_http_errors!
CRUD methods will ignore HTTP errors, but these errors will still be accessible via the response (whether that be the JSON body or some other format).  

_This is the default behavior._  
```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')

# Client ignores errors by default

# receive error response from API
# (assuming client configured to receive parsed body)
t.get_trip(-1) # => {"code"=>404, "error"=>"not_found", "error_description"=>"...", ...} 
```

#### \#raise_http_errors!
CRUD methods will raise an exception (from Ruby's Net::HTTP library) in the event of an HTTP error.

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')
t.raise_http_errors!

# receive error response from API
t.get_trip(-1) # EXCEPTION RAISED!
```

#### \#return_false_if_http_errors!
CRUD methods will return false in the event of an HTTP error.

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')
t.return_false_if_http_errors!

# receive error response from API
t.get_trip(-1) # => false
```