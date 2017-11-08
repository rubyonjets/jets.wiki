## Native Gems on Lambda Plan

* Detect if a native ruby gem was installed and automatically download from TravelingRuby. This will provides a foundation for later when we can auto-detect from multi pre-bundled gem locations. https://traveling-ruby.s3-us-west-2.amazonaws.com/list.html


## Options for Native Gems

1. Build jets on an a Lambda AMI based EC2 instance. Doing this means that `jets build` runs within a [targeted Lambda environment](http://docs.aws.amazon.com/lambda/latest/dg/current-supported-versions.html), so the compiled gems will work automatically. Here are the [instructions]().
2. On a macosx system, `jets build` automatically detect if your project requires native gems, download the precompiled gems and bundles them for you.  The community support s3 bucket that contains a list of commonly used precompiled gems are here: http://gems.serverlessruby.com/releases.  If you required a gem that is not listed, it is easy to add support for it. Instructions in the "Add a Native Gem" section.

It checks:

1. Jets official gems
2. Public community repo (large set of gems)
3. Your custom repo

## Add a Native Gem

If you required a precompiled gem is not yet available, here's how you add it.  Fork the https://github.com/boltopslabs/lambda-gems repo, and submit a pull request to add your gem to the `config/gems.yml` file.  Here's an example:

`config/gems.yml`:

---
nokogiri:
  - 1.8.1
  - 1.6.6.2
mysql
  - 2.9.1
  - 2-0.3.18

Once the pull request is merged in, it kicks off a build process that builds your gem and stores it to S3. You will be able to see and use your gem at http://gems.serverlessruby.com/releases.

To use the gem, you simply run `jets build` again.  The build should not see the gem and automatically package it for your. If it does not do this successfully, then it is likely that the version number does not match.  Make sure that the precompiled version and then version you have in your Gemfile.lock matches.

### Notes about lambda-gems build process

For all gems in `config/gems.yml` the build process builds the versions specified as well as latest version of the gem that is available. Because it is a long process to build every gem in the list, it does nightly.  Specified versions are built immediately once it is merged in.

Also, if the gem does not result in any binary artifacts.  It will not be built.  This tool is designed to build binary gems, and the non-binary gems can be downloaded normally from RubyGems so there's no point in building the non-binary gems.

Currently, lambda-gems supports ruby 2.4. If you need to use other versions of ruby you build jets on a Lambda AMI based EC2 instance.



## Building gems with Lambda Itself

Would like to do this like this project https://github.com/newsdev/lambda-gem-builder/blob/master/README.md
 but there are some issues:

* Using lambda to build gems is tricky because the environment might not have the all the require development headers.
* The build process much run within 5 mintutes - the Lambda timeout limit.


## Preface

The language does not matter - even if it’s natively supported by Lambda. With Lambda, any library you use that requires a C extensions or some binary artifact will require you to build the library on an Lambda based environment and package it up as part of your Lambda deployment code.  Examples:

* https://aws.amazon.com/blogs/compute/nodejs-packages-in-lambda/
* https://markn.ca/2015/10/python-extension-modules-in-aws-lambda/


MISC:

* TravelingRuby instructions for building ruby on a linux machine https://github.com/phusion/traveling-ruby/tree/master/linux - seems overcomplex with chruby and docker, etc. Will be mainly doing this on the Lambda AMI instance so I dont have to deal with the extra complexity.
