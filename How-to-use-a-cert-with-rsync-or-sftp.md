# SFTP

Configure your SSH certificate in ``~/.ssh/config``:

    Host target-hostname.com
      User ssh-username
      IdentityFile ~/.ssh/certificate-file

In your ``config.rb`` add the following configuration:
    activate :deploy do |deploy|
      deploy.method   = :sftp
      deploy.host     = "target-hostname.com"
      deploy.user     = "ssh-username"
      deploy.path     = "/var/www/project-name/"

      deploy.build_before = true
    end

``bundle exec middleman deploy`` should now build and upload your website.