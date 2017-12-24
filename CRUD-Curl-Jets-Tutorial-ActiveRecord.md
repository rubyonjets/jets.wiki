# CRUD Curl Jets Tutorial

Here's a CRUD demo for Jets with curl.  Note, I'm using [jq](https://stedolan.github.io/jq/) to pretty print the json responses.

## Commands Summarized

### New Jets Project

```sh
jets new store
cd store
jets server # do this in another terminal
open http://localhost:8888 # should see Jets welcome page
```

### Scaffold with ActiveRecord

```sh
jets generate scaffold Toy name --api
jets db:create db:migrate
```

### toys#index

```sh
$ curl -s http://localhost:8888/toys | jq .
[]
```

### toys#create

```sh
$ curl -s -X POST http://localhost:8888/toys -d '{
>   "toy": {
>     "name": "train"
>   }
> }' | jq '.'
{
  "id": 1,
  "name": "train",
  "created_at": "2017-12-24T02:47:20.164Z",
  "updated_at": "2017-12-24T02:47:20.164Z"
}
```

### toys#show

```sh
$ curl -s http://localhost:8888/toys/1 | jq '.'
{
  "id": 1,
  "name": "train",
  "created_at": "2017-12-24T02:47:20.164Z",
  "updated_at": "2017-12-24T02:47:20.164Z"
}
```

### toys#update

```sh
$ curl -s -X PUT \
>   http://localhost:8888/toys/1 \
>   -d '{
>   "toy": {
>     "name": "train set"
>   }
> }' | jq .
{
  "id": 1,
  "name": "train set",
  "created_at": "2017-12-24T02:47:20.164Z",
  "updated_at": "2017-12-24T02:49:00.860Z"
}
```

### toys#delete

```sh
$ curl -s -X DELETE http://localhost:8888/toys/1 | jq .
{
  "deleted": true
}
```
