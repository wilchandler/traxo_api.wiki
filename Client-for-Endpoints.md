# Client
To access the CRUD (create, read, update, delete) endpoints of Traxo's API, you will need to initialize a Traxo::Client object. This object provides the wrapper methods for interacting with the API.  The available methods are documented elsewhere in this wiki.  

Some customization of this client is available, including formatting of responses (by default, json responses are returned as Hashes and Arrays of Hashes) and handling of http errors (by default, exceptions are raised via the Net::HTTP module in Ruby's standard library).

* [Client initialization](#client-initialization)
* [Formatting output](#client-formatting)
* [Handling HTTP errors](#client-errors)

***

<a name="client-initialization"></a>
## Client initialization

### ::new(access_token, client_id, client_secret, options={}) => Traxo::Client
Returns a Traxo::Client object which provides the methods for interacting with the API.

```ruby
t = Traxo::Client.new('ACCESS_TOKEN', 'CLIENT_ID', 'CLIENT_SECRET')
t.get_member # => Traxo::Member object
```

Available options:
* _:response_format_ =>
  * _:body_ (__default__, Hash with symbol keys)  
  * _:body_string_ (JSON string)  
  * _:headers_ (Hash with symbol keys) 
  * _:headers_string_  (JSON string)  
  * _:code_ (Fixnum)  
  * _:http_  (Net::HTTPResponse or subclass)  

* _:errors_ =>
  * _:raise_ (__default__, raises exception if http error occurs)
  * _:ignore_ (returns false if http error occurs)

<a name="client-formatting"></a>
## Formatting Output

<a name="client-errors"></a>
## Handling HTTP errors