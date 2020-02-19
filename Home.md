Welcome to the thingspeak wiki!

# 20200218

## Gem install

Make sure to first do `rvm use`.

Then `bundle install`, but I had a failure here.

Had to first do:

```
brew tap homebrew/versions
brew install v8-315
gem install libv8 -v '3.16.14.7' -- --with-system-v8
```

Then I had another error:

```
An error occurred while installing nokogiri (1.6.3.1), and Bundler cannot continue.
Make sure that `gem install nokogiri -v '1.6.3.1' --source 'http://rubygems.org/'` succeeds before bundling.
```

New error:

```
libiconv is missing.  please visit http://nokogiri.org/tutorials/installing_nokogiri.html for help with installing dependencies.
```

## Database Recovery

To backup:
mysqldump --all-databases --single-transaction --quick --lock-tables=false > full-backup-$(date +%F).sql -u root -p

To restore:
mysql -u root -p < backup_file.sql