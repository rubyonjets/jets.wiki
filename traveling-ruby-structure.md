## TravelingRuby structure

TravelingRuby provides excellent tutorials with step by step instructions on how to bundle up ruby and gems.  Summary of TravelingRuby bundled structure used.

Say your app is a script called `hello.rb` and it lives in under a project folder called `demo`:

* demo/hello.rb

TravelingRuby creates a versioned folder of your app called `hello-1.0.0-linux-x86_64` and copies your `hello.rb`, a ruby installation, and gems into this package folder:

* demo/hello-1.0.0-linux-x86_64

I'm going to refer to `hello-1.0.0-linux-x86_64` as `bundled-arch` to make the structure clear.  The copying creates this structure:

* demo/bundled-arch/hello - wrapper bash script that calls bundled hello.rb
* demo/bundled-arch/lib/app/hello.rb - here's where your hello.rb gets copied to
* demo/bundled-arch/lib - bundled ruby.  ruby path: `lib/ruby/bin/ruby`
* demo/bundled-arch/lib/vendor - bundled gems.

Remember that bundled-arch is:

* demo/hello-1.0.0-linux-x86_64
* demo/bundled-arch

TravelingRuby has different folders because it supports different architectures:

* demo/hello-1.0.0-linux-x86
* demo/hello-1.0.0-linux-x86_64
* demo/hello-1.0.0-osx

Jets does not have to support for multiple architectures, so we can use a simpler structure, that I think is less confusing.

## Jets bundled structure

For some reason, the TravelingRuby structure confuses me. Jets bundled structure is a little different.  Say you have a jets app called `demo`.

* demo - jets code lives in here
* demo/bin/jets_wrapper - wrapper bash script that calls bundled jets gem
* demo/bundled/ruby - bundled ruby.  ruby path: `bundled/ruby/bin/ruby`
* demo/bundled/gems - bundled gems.  gems path: `bundled/gems/ruby/2.2.0/gems/`

## Summary of Jets bundled structure vs TravelingRuby

Important differences

| Thing  | Jets  | TravelingRuby |
|:------------- |:---------------|:-------------|
| gems install      | demo/bundled/gems | demo/bundled-arch/lib/vendor |
| ruby install      | demo/bundled/ruby        | demo/bundled-arch/lib/ruby |
| wrapper      | demo/bin/jets_wrapper | demo/bundled-arch/hello |
| ruby path | demo/bundled/ruby/bin/ruby | demo/bundled-arch/lib/ruby/bin/ruby |
| gems path | demo/bundled/gems/ruby/2.2.0/gems | demo/bundled-arch/lib/vendor/ruby/2.2.0/gems |

Paths with parent project folder or bundled-arch folder in another row to make it clear. Also adding rbenv for comparision:

| Thing  | Jets  | TravelingRuby | rbenv |
|:------------- |:---------------|:-------------|:-------------|
| parent folder      | demo | demo/bundled-arch | ~/.rbenv/versions/2.2.2
| gems install      | bundled/gems | lib/vendor | lib/ruby/gems
| ruby install      | bundled/ruby        | lib/ruby | .
| wrapper      | bin/jets_wrapper | hello | ~/.rbenv/shims/ruby
| ruby path | bundled/ruby/bin/ruby | lib/ruby/bin/ruby | bin/ruby
| gems path | bundled/gems/ruby/2.2.0/gems | lib/vendor/ruby/2.2.0/gems | lib/ruby/gems/2.2.0/gems

## Why Jets Uses the bundled folder

The TravelingRuby paths are shorter but it uses the `lib` directory up 😞  The `lib` folder contain the bundled ruby and gems.  This means you cannot put your app libs in `lib` without mixing it with the bundled ruby and gems.

Also, when you're working on an app, you usually put your app dependencies in `lib` and ruby and gems are on system paths outside your project folder.  The point is you do not see the bundled ruby and gems, it is an "outside component".  This is why I think I prefer having the bundled ruby and gems in a `bundled` folder, where it is very cleared that it is an "outside component".

