# DynamoDB Local Setup Walkthrough

There are several reasons to set up DynamoDB local.  Just like you might want to develop off a local MySQL install, you can develop off of a local DynamoDB install. This process is quick easy thanks to others.  It takes about 5 minutes.

## Related Links

* [Running rspec over dynomite model with local dynamodb instance results in MissingCredentialsError](https://community.rubyonjets.com/t/running-rspec-over-dynomite-model-with-local-dynamodb-instance-results-in-missingcredentialserror/31/3)

## Install

On macosx, its dirt simple:

```sh
brew cask install dynamodb-local
dynamodb-local
```

dynamodb-local is now running on port 8000.

## Configure config/dynamodb.yml

To tell jets to use dynamodb local.

`config/dynamodb.yml`:

```yaml
development:
  endpoint: http://localhost:8000 # uncomment, if you want to use a live AWS DynamoDB database
test:
  endpoint: http://localhost:8000 # uncomment, if you want to use a live AWS DynamoDB database
```

You should test with dynamodb-local so you are not paying for DynamoDB.

## Create Tables

```sh
jets dynamodb:generate create_posts
jets dynamodb:migrate path/to/migration/file
# Example:
jets dynamodb:migrate dynamodb/migrate/20171112171340-create_posts_migration.rb
```

For more help:

```sh
jets dynamodb:generate help
jets dynamodb:migrate help
```

## A DynamoDB Web GUI

For MySQL, [Sequel Pro](https://www.sequelpro.com/) is super helpful: `brew cask install sequel-pro`

For PostgreSQL, [Postico](https://eggerapps.at/postico/) is great: `brew cask install postico`

For DynamoDB the closest thing I could find is: [dynamodb-admin](https://github.com/aaronshaf/dynamodb-admin), thanks to [Aaron](https://github.com/aaronshaf). If anyone has client recommendations please let me know. To start the admin:

```sh
dynamodb-admin
```

You can now use [http://localhost:8001/](http://localhost:8001/) as a GUI to quickly navigate through the tables. 😄

### Slight Caveat You Might Run Into

You might run into a slight issue using dynamodb-admin and dynamodb-local together. Dynamodb-local uses AWS_ACCESS_KEY_ID to namespace the local database that gets created.  Dynamodb-admin sets this to ['key'](https://github.com/aaronshaf/dynamodb-admin/blob/master/index.js#L32) by default.

So if you do have your AWS_ACCESS_KEY_ID set and are using AWS_PROFILE like I'm doing, then the local dynamodb database won't match with dynamodb-admin and your other tools.  Found this out by poking around in `/usr/local/Caskroom/dynamodb-local/latest/`:

```sh
$ ls /usr/local/Caskroom/dynamodb-local/latest/*.db
/usr/local/Caskroom/dynamodb-local/latest/[reacted]_us-east-1.db /usr/local/Caskroom/dynamodb-local/latest/key_us-east-1.db
```

You can actually set this key to a key that has zero permissions.  It just matters that it matches.

TLDR; set AWS_ACCESS_KEY_ID.
