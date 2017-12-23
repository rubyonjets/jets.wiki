# CRUD Curl Jets Tutorial

Here's a CRUD demo for Jets with curl.  Note, I'm using [jq](https://stedolan.github.io/jq/) to pretty print the json responses.

### toys#index

```sh
$ curl -s http://localhost:8888/toys | jq .
{
  "action": "index",
  "toys": [
    {
      "created_at": "2017-11-04T01:46:03Z",
      "id": "myid",
      "title": "test title",
      "updated_at": "2017-11-04T01:46:03Z",
      "desc": "test desc"
    }
  ]
}
```

### toys#new

```sh
$ curl -s http://localhost:8888/toys/new | jq .
{
  "action": "new"
}
```

### toys#create

```sh
$ curl -s -X POST http://localhost:8888/toys -d '{
  "id": "myid",
  "title": "test title",
  "desc": "test desc"
}' | jq .
{
  "action": "create",
  "post": {
    "id": "myid",
    "title": "test title",
    "desc": "test desc",
    "created_at": "2017-11-04T01:46:03Z",
    "updated_at": "2017-11-04T01:46:03Z"
  }
}
```

### toys#show

```sh
$ curl -s http://localhost:8888/toys/myid | jq .
{
  "action": "show",
  "post": {
    "created_at": "2017-11-04T01:46:03Z",
    "id": "myid",
    "title": "test title",
    "updated_at": "2017-11-04T01:46:03Z",
    "desc": "test desc"
  }
}
```

### post#edit

```sh
$ curl -s http://localhost:8888/toys/myid/edit | jq .
{
  "action": "edit",
  "post": {
    "created_at": "2017-11-04T01:46:03Z",
    "id": "myid",
    "title": "test title",
    "updated_at": "2017-11-04T01:46:03Z",
    "desc": "test desc"
  }
}
```

### post#update

```sh
$ curl -s -X PUT \
  http://localhost:8888/toys/myid \
  -d '{
  "title": "updated test title",
  "desc": "updated test desc"
}' | jq .
{
  "action": "update",
  "post": {
    "id": "43fe25329f857dc9917160f2e0aac6cdb932c8b8",
    "title": "updated test title",
    "desc": "updated test desc",
    "created_at": "2017-11-04T01:56:22Z",
    "updated_at": "2017-11-04T01:56:22Z"
  }
}
```

### post#delete

```sh
$ curl -s -X DELETE http://localhost:8888/toys/myid | jq .
{
  "action": "delete"
}
```
