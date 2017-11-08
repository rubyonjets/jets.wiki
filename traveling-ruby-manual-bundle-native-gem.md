## Extract a precompiled binary gem

### Traveling Ruby

Let's take a look at a gem download from TravelingRuby.

```
$ cd tmp # work in a temporary directory so you dont polute your current dir
$ wget "http://d6r77u77i8pq3.cloudfront.net/releases/
$ ls
nokogiri-1.6.6.2.tar.gz
$ tar zxvf nokogiri-1.6.6.2.tar.gz
x 2.2.0/extensions/x86_64-linux/2.2.0-static/nokogiri-1.6.6.2/
x 2.2.0/extensions/x86_64-linux/2.2.0-static/nokogiri-1.6.6.2/nokogiri/
x 2.2.0/extensions/x86_64-linux/2.2.0-static/nokogiri-1.6.6.2/nokogiri/nokogiri.so
x 2.2.0/extensions/x86_64-linux/2.2.0-static/nokogiri-1.6.6.2/gem_make.out
x 2.2.0/extensions/x86_64-linux/2.2.0-static/nokogiri-1.6.6.2/gem.build_complete
x 2.2.0/extensions/x86_64-linux/2.2.0-static/nokogiri-1.6.6.2/mkmf.log
$ ls
2.2.0                   nokogiri-1.6.6.2.tar.gz
$ find . -name '*.so'
./2.2.0/extensions/x86_64-linux/2.2.0-static/nokogiri-1.6.6.2/nokogiri/nokogiri.so
$
```

So the packed tarball already includes the a bunch of parent folders: `2.2.0/extensions/x86_64-linux/2.2.0-static`. I see why TravelingRuby does this, because the folder itself contains the version number `2.2.0` which would be a PITA to recreate.  So it is better to bundler the folder structure up and then extract the whole thing into the right folder.

What's the right folder?

Gems seem to normally be under  `RUBY_INSTALL_PATH/lib/ruby/gems`.  Here's an example from how rbenv does it:

```
$ pwd
/Users/tung/.rbenv/versions/2.2.2
$ ls bin/ruby
bin/ruby
$ find . -name '*.so' | head -1
./lib/ruby/gems/2.2.0/gems/selenium-webdriver-3.6.0/lib/selenium/webdriver/firefox/native/linux/amd64/x_ignore_nofocus.so
$
```

However, since jets bundles the gems in `bundled/gems` we need to put this tarball at that folder. So we need to extract the downloaded tarball into `bundled/gems`. Example:

```
$ find bundled/gems -name '*.so'
bundled/gems/ruby/2.2.0/extensions/x86_64-linux/2.2.0-static/nokogiri-1.6.6.2/nokogiri/nokogiri.so
$ find bundled/ruby -name ruby -type f
bundled/ruby/bin/ruby
```

## Manually Bundling a Native Gem

In this example, we'll bundle up nokogiri.  Here's summary of the steps:

After the gems have been bundled on macosx. We have to

1. remove the native gems (that were compiled on macosx)
2. replace them with the linux ones

Here's are the detailed steps:

## Move into the bundled/gems folder

```sh
cd bundled # at bundled now
git init ; time git add . ; git commit -m 'init'
```

## Remove macosx native gems

```sh
rm -rf gems/ruby/*/extensions
find gems/ruby/*/gems -name '*.so' | xargs rm -f
find gems/ruby/*/gems -name '*.bundle' | xargs rm -f
find gems/ruby/*/gems -name '*.o' | xargs rm -f
git add . ; git ci -m 'remove native gems'
```

## Download linux gem

```sh
# still in bundled
wget "http://d6r77u77i8pq3.cloudfront.net/releases/traveling-ruby-gems-20150715-2.2.2-linux-x86_64/nokogiri-1.6.6.2.tar.gz"
tar -xzf nokogiri-1.6.6.2.tar.gz -C gems/ruby
rm -f nokogiri-1.6.6.2.tar.gz
```

Seeing what was changed and comparing it to the macosx version that was removed:

```
git add .
git status
git wc -1 | grep extensions | grep nokogiri
```

## Commands Altogether

Here are the commands altogether without the git repo so it doesn't double the size of the code upload.

```
cd bundled # at bundled now
rm -rf gems/ruby/*/extensions
find gems/ruby/*/gems -name '*.so' | xargs rm -f
find gems/ruby/*/gems -name '*.bundle' | xargs rm -f
find gems/ruby/*/gems -name '*.o' | xargs rm -f
wget "http://d6r77u77i8pq3.cloudfront.net/releases/traveling-ruby-gems-20150715-2.2.2-linux-x86_64/nokogiri-1.6.6.2.tar.gz"
tar -xzf nokogiri-1.6.6.2.tar.gz -C gems/ruby
rm -f nokogiri-1.6.6.2.tar.gz
cd -
```



TODO: **consider moving the gems into `bundled/ruby/lib/ruby/gems`. The advantage of this is that it matches with rbenv's structure and also I think we wont need to use bundle exec within the Lambda environment.**
