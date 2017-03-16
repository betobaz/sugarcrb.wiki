## Usage

Login

```ruby
sugarcrb = Sugarcrb.new(<host>,<username>,<password>,<platform>,<client id>,<client secret>)

sugarcrb = Sugarcrb.new("https://instance.sugarondemand.com","admin","xxxxxx","test","sugar","")
```

Call endpoint

```ruby
response = sugarcrb.call "<method>", "<url endpoint>", <data>
```

Create a bean

```ruby
response = sugarcrb.call "post", "<module>", <data>
response = sugarcrb.call "post", "Accounts", {
    "name" => "My Account"
}
account_data = JSON.load(response)
```

List beans

```ruby
response = sugarcrb.call "get", "<module>"

response = sugarcrb.call "get", "Accounts"
accounts_data = JSON.load(response)
accounts_data['records']
```

Get a bean

```ruby
response = sugarcrb.call "get", "<module>/<id>"

response = sugarcrb.call "get", "Accounts/dffe626e-08d2-11e7-9113-06b20b8677ed"
account_data = JSON.load(response)
```

Update a bean

```ruby
response = sugarcrb.call "put", "<module>/<id>", <data>

response = sugarcrb.call "put", "Accounts/dffe626e-08d2-11e7-9113-06b20b8677ed", {
    "name" => "My Favorite Account"
}
account_data = JSON.load(response)
```

Delete a bean

```ruby
response = sugarcrb.call "delete", "<module>/<id>"

response = sugarcrb.call "delete", "Accounts/dffe626e-08d2-11e7-9113-06b20b8677ed"
if response.code == 200 then
    puts "deleted"
end
```