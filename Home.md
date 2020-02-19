Welcome to the thingspeak wiki!

# 20200218

## Running the site locally

### Gem install

Issues running rails app on macOS after catalina upgrade...

Make sure to first do `rvm use`.

Then `bundle install`

### libv8 error

Had to first do:

```
brew tap homebrew/versions
brew install v8-315
gem install libv8 -v '3.16.14.7' -- --with-system-v8
```

### nokogiri error

```
An error occurred while installing nokogiri (1.6.3.1), and Bundler cannot continue.
Make sure that `gem install nokogiri -v '1.6.3.1' --source 'http://rubygems.org/'` succeeds before bundling.
```

### libiconv error

```
libiconv is missing.  please visit http://nokogiri.org/tutorials/installing_nokogiri.html for help with installing dependencies.
-----
*** extconf.rb failed ***
Could not create Makefile due to some reason, probably lack of necessary libraries and/or headers.
A temporary workaround to allow previous releases of Nokogiri to build is to install the extra headers package mentioned in the Xcode 10 release notes:


open /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg
You can also install the headers package from the command line (e.g. for a build script or a CI server):


sudo installer -pkg /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg -target /
```

To fix:

```
brew install libiconv # installs v1.16 not 1.14
gem install nokogiri -v 1.6.3.1 -- --with-iconv-dir=/usr/local/Cellar/libiconv/1.16
bundle install
```

### therubytracer error

```
An error occurred while installing therubyracer (0.12.1), and Bundler cannot continue.
Make sure that `gem install therubyracer -v '0.12.1' --source 'http://rubygems.org/'` succeeds before bundling.
```

To fix:

```
gem install therubyracer -- --with-v8-dir=/usr/local/opt/v8-315
bundle install
```

### tzinfo-data error

```
bundle update tzinfo-data

Bundler could not find compatible versions for gem "tzinfo":
  In snapshot (Gemfile.lock):
    tzinfo (= 0.3.41)

  In Gemfile:
    rspec-rails (~> 2.14.1) was resolved to 2.14.2, which depends on
      activesupport (>= 3.0) was resolved to 4.0.5, which depends on
        tzinfo (~> 0.3.37)

    tzinfo-data was resolved to 1.2019.3, which depends on
      tzinfo (>= 1.0.0)

Running `bundle update` will rebuild your snapshot from scratch, using only
the gems in your Gemfile, which may resolve the conflict.
```

Tried editing Gemfile to set tzinfo to 0.3.41 which was installed..still error.

Then tried installing `gem install tzinfo-data`

```
Fetching: concurrent-ruby-1.1.6.gem (100%)
Successfully installed concurrent-ruby-1.1.6
Fetching: tzinfo-2.0.1.gem (100%)
Successfully installed tzinfo-2.0.1
Fetching: tzinfo-data-1.2019.3.gem (100%)
Successfully installed tzinfo-data-1.2019.3
Parsing documentation for concurrent-ruby-1.1.6
Installing ri documentation for concurrent-ruby-1.1.6
Parsing documentation for tzinfo-2.0.1
Installing ri documentation for tzinfo-2.0.1
Parsing documentation for tzinfo-data-1.2019.3
Installing ri documentation for tzinfo-data-1.2019.3
Done installing documentation for concurrent-ruby, tzinfo, tzinfo-data after 12 seconds
3 gems installed
```

Still have error:

```
Fetching tzinfo-data 1.2013.8
Downloading tzinfo-data-1.2013.8 revealed dependencies not in the API or the lockfile (tzinfo (>= 1.0.0)).
Either installing with `--full-index` or running `bundle update tzinfo-data` should fix the problem.
```

To fix:

```
https://github.com/tzinfo/tzinfo-data/issues/15#issuecomment-385775654

The short answer is that you don't need tzinfo-data in your Gemfile.
```

Now bundle install is successful.

### Running production fails

```
/Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/mysql2-0.3.16/lib/mysql2/client.rb:12:in `<class:Client>': uninitialized constant Mysql2::Client::SECURE_CONNECTION (NameError)
```

Tried editing database.yml.local to use macos path for socket but didn't help.

```
  socket: /var/lib/mysql/mysql.sock
  #socket: /var/run/mysqld/mysqld.sock
```

Has to do with version of ruby gems...

https://github.com/brianmario/mysql2/issues/603

Not sure this will work without screwing up rest of system.. How did this work previously locally before moving to AWS????

```
[psicom@DARTHOMIR rails_thingspeak (production u= origin/production)]$ gem install mysql -- --with-mysql-dir=/usr/local/mysql
Fetching: mysql-2.9.1.gem (100%)
Building native extensions with: '--with-mysql-dir=/usr/local/mysql'
This could take a while...
Successfully installed mysql-2.9.1
Parsing documentation for mysql-2.9.1
Installing ri documentation for mysql-2.9.1
Done installing documentation for mysql after 0 seconds
1 gem installed
[psicom@DARTHOMIR rails_thingspeak (production u= origin/production)]$ rails server
/Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/mysql2-0.3.16/lib/mysql2/client.rb:12:in `<class:Client>': uninitialized constant Mysql2::Client::SECURE_CONNECTION (NameError)
        from /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/mysql2-0.3.16/lib/mysql2/client.rb:2:in `<module:Mysql2>'
        from /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/mysql2-0.3.16/lib/mysql2/client.rb:1:in `<top (required)>'
        from /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/mysql2-0.3.16/lib/mysql2.rb:10:in `require'
        from /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/mysql2-0.3.16/lib/mysql2.rb:10:in `<top (required)>'
        from /Users/psicom/.rvm/rubies/ruby-2.1.0/lib/ruby/site_ruby/2.1.0/bundler/runtime.rb:81:in `require'
        from /Users/psicom/.rvm/rubies/ruby-2.1.0/lib/ruby/site_ruby/2.1.0/bundler/runtime.rb:81:in `block (2 levels) in require'
        from /Users/psicom/.rvm/rubies/ruby-2.1.0/lib/ruby/site_ruby/2.1.0/bundler/runtime.rb:76:in `each'
        from /Users/psicom/.rvm/rubies/ruby-2.1.0/lib/ruby/site_ruby/2.1.0/bundler/runtime.rb:76:in `block in require'
        from /Users/psicom/.rvm/rubies/ruby-2.1.0/lib/ruby/site_ruby/2.1.0/bundler/runtime.rb:65:in `each'
        from /Users/psicom/.rvm/rubies/ruby-2.1.0/lib/ruby/site_ruby/2.1.0/bundler/runtime.rb:65:in `require'
        from /Users/psicom/.rvm/rubies/ruby-2.1.0/lib/ruby/site_ruby/2.1.0/bundler.rb:114:in `require'
        from /Users/psicom/Source/_rails/thingspeak/config/application.rb:5:in `<top (required)>'
        from /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/railties-4.0.5/lib/rails/commands.rb:74:in `require'
        from /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/railties-4.0.5/lib/rails/commands.rb:74:in `block in <top (required)>'
        from /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/railties-4.0.5/lib/rails/commands.rb:71:in `tap'
        from /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/railties-4.0.5/lib/rails/commands.rb:71:in `<top (required)>'
        from bin/rails:4:in `require'
        from bin/rails:4:in `<main>'
```

Edited Gemfile to set mysql2 to 0.3.17 then did bundle install and now `rails console` works.

```
@tomfuertes mysql2 gem 0.3.17 and 0.2.24 and above support MySQL 5.7. Directing people to downgrade to MySQL 5.6 is not necessary.
 👍 12
 
```

### mysql lock file

./start_production.sh

http://localhost:8080

```
Mysql2::Error (Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock' (2)):
```

Even though database.yml.local is using /tmp/mysql.sock

Need to update database.yml file.

SUCCESS!@@@@@@@@@@@@@@@@@@@@

## Database Recovery

To backup:
mysqldump --all-databases --single-transaction --quick --lock-tables=false > full-backup-$(date +%F).sql -u root -p

To restore:
mysql -u root -p < backup_file.sql

## TODO

Need to figure out best way to cull feeds in certain cases where we don't care about older values.

