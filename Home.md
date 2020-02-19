Welcome to the thingspeak wiki!

# 20200218

## Gem install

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
```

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
brew install libiconv
gem install nokogiri -v 1.9.1 -- --with-iconv-dir=/usr/local/Cellar/libiconv/1.14
```

bundle install still fails... it wants to install nokogiri 1.6.3.1...but

```
[psicom@DARTHOMIR rails_thingspeak (production u= origin/production)]$ gem install nokogiri -v 1.6.3.1 -- --with-iconv-dir=/usr/local/Cellar/libiconv/1.14
Building native extensions with: '--with-iconv-dir=/usr/local/Cellar/libiconv/1.14'
This could take a while...
Building nokogiri using packaged libraries.
ERROR:  Error installing nokogiri:
        ERROR: Failed to build gem native extension.

    current directory: /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/nokogiri-1.6.3.1/ext/nokogiri
/Users/psicom/.rvm/rubies/ruby-2.1.0/bin/ruby -r ./siteconf20200218-20171-sactwa.rb extconf.rb --with-iconv-dir=/usr/local/Cellar/libiconv/1.14
Building nokogiri using packaged libraries.
-----
libiconv is missing.  please visit http://nokogiri.org/tutorials/installing_nokogiri.html for help with installing dependencies.
-----
*** extconf.rb failed ***
Could not create Makefile due to some reason, probably lack of necessary
libraries and/or headers.  Check the mkmf.log file for more details.  You may
need configuration options.

Provided configuration options:
        --with-opt-dir
        --with-opt-include
        --without-opt-include=${opt-dir}/include
        --with-opt-lib
        --without-opt-lib=${opt-dir}/lib
        --with-make-prog
        --without-make-prog
        --srcdir=.
        --curdir
        --ruby=/Users/psicom/.rvm/rubies/ruby-2.1.0/bin/ruby
        --help
        --clean
        --use-system-libraries
        --enable-static
        --disable-static
        --with-zlib-dir
        --without-zlib-dir
        --with-zlib-include
        --without-zlib-include=${zlib-dir}/include
        --with-zlib-lib
        --without-zlib-lib=${zlib-dir}/lib
        --enable-cross-build
        --disable-cross-build

To see why this extension failed to compile, please check the mkmf.log which can be found here:

  /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/extensions/x86_64-darwin-18/2.1.0/nokogiri-1.6.3.1/mkmf.log

extconf failed, exit code 1

Gem files will remain installed in /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/gems/nokogiri-1.6.3.1 for inspection.
Results logged to /Users/psicom/.rvm/gems/ruby-2.1.0@thingspeak/extensions/x86_64-darwin-18/2.1.0/nokogiri-1.6.3.1/gem_make.out
```


## Database Recovery

To backup:
mysqldump --all-databases --single-transaction --quick --lock-tables=false > full-backup-$(date +%F).sql -u root -p

To restore:
mysql -u root -p < backup_file.sql