Welcome to the thingspeak wiki!

# 20200218

## Running the site locally

### Gem install

Issues running rails app on macOS after catalina upgrade...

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

New error:

```
An error occurred while installing therubyracer (0.12.1), and Bundler cannot continue.
Make sure that `gem install therubyracer -v '0.12.1' --source 'http://rubygems.org/'` succeeds before bundling.
```

To fix:

```
gem install therubyracer -- --with-v8-dir=/usr/local/opt/v8-315
bundle install
```

## Database Recovery

To backup:
mysqldump --all-databases --single-transaction --quick --lock-tables=false > full-backup-$(date +%F).sql -u root -p

To restore:
mysql -u root -p < backup_file.sql