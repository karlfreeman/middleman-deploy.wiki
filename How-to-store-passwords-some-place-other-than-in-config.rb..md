MacOS X users, also see https://github.com/tvaughan/middleman-deploy/issues/22#issuecomment-18701276

Add one of these methods to `config.rb`:

Method 1:
```ruby
file = File.open("password", "r")
password = file.read
file.close
```

Method 2:
```ruby
password = ENV["PASSWORD"]
```

plus this:
```ruby
activate :deploy do |deploy|
  deploy.method = :ftp
  deploy.host = "ftp.example.mil"
  deploy.user = "tvaughan"
  deploy.password = password
  deploy.path = "/var/www"
end
```

For Method 1 run:
```sh
echo -n gr8passwd > password
middleman deploy
```

For Method 2 run:
```sh
PASSWORD=gr8passwd middleman deploy
```