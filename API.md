The data model is specified in [urlz.model](https://github.com/cameronmarlow/urlz/blob/master/api/urlz/model.py) and the API methods are specified in [urlz.sites.api](https://github.com/cameronmarlow/urlz/blob/master/api/urlz/sites/api.py).

The package used, Flask-Restless handles translating the model into an API. Here are a few queries to show how to use the API.

## Create a user

```shell
HOST=urler.herokuapp.com
curl -X POST -H "Content-type: application/json" http://$HOST/api/user \
-d '{"username": "meandmybadself",
     "name": "Jeffery",
     "email": "meandmybadself@gmail.com",
     "password": "yoyoyoyo"}'
```

## Authenticate
```shell
curl -X POST -H "Content-type: application/json" http://$HOST/api/login \
-d '{"username": "meandmybadself", "password":"yoyoyoyo"}'
```

## Get a specific user

```shell
curl -H "Content-type: application/json" http://$HOST/api/user/meandmybadself
```

## Add a tag to a user

```shell
curl -X PATCH -H "Content-type: application/json" http://$HOST/api/user/meandmybadself \
-d '{"tags": {"add": {"name": "stuff", "type": "user", "description": "Love this stuff"}}}'
```

## Search for a URL
```shell
curl -X GET http://$HOST/api/url?q=
{"filters":
  [
    {"name": "url",
     "op": "eq",
     "val": "http://io9.com/read-roald-dahls-heart-rending-endorsement-of-measles-v-1682995322"
    }
  ]
}
```