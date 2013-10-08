For example, `~/.ssh/config` should have an entry like:

```
Host sftp.example.com
    User tvaughan # This is the username on the **remote host**.
    IdentityFile ~/.ssh/example.pem
```

and `config.rb` should have a deploy block like:

```ruby
activate :deploy do |deploy|
  deploy.method = :sftp
  deploy.host = "sftp.example.com"
  deploy.path = "/srv/www/site"
end
```