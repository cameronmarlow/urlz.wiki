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

After you get the auth token, you'll need to send it up as the header _Authentication-Token_ as seen in the next few examples.

```shell
curl \
  -X POST \
  -H "Content-type: application/json" \
  -d '{"username": "meandmybadself", "password":"yoyoyoyo"}' \
  http://$HOST/api/login

AUTH_TOKEN={response}
```

## Get a specific user

```shell
curl \
  -H "Content-type: application/json" \
  -H "Authentication-Token: $AUTH_TOKEN" \
  http://$HOST/api/user/meandmybadself
```

## Add a tag to a user

```shell
curl \
  -X PATCH \
  -H "Content-type: application/json" \
  -H "Authentication-Token: $AUTH_TOKEN" \
  -d '{"tags": {"add": {"name": "stuff", "type": "user", "description": "Love this stuff"}}}' \
  http://$HOST/api/user/meandmybadself
```

## Add a URL
If you try to post the URL and it is already there, you'll get the message "IntegrityError". I will work on making this clearer.

```shell
curl \
  -X POST \
  -H "Content-type: application/json" \
  -H "Authentication-Token: $AUTH_TOKEN" \
  -d '{"url": "http://boingboing.net/2015/01/20/why-animals-eat-psychoactive-p.html"}' \
  http://$HOST/api/url
```

## Search for a URL
```shell
curl \
  -G \
  -H "Content-type: application/json" \
  -H "Authentication-Token: $AUTH_TOKEN" \
  -d "q={\"filters\":[{\"name\":\"url\",\"op\":\"eq\",\"val\":\"http://boingboing.net/2015/01/20/why-animals-eat-psychoactive-p.html\"}]}" \
  http://$HOST/api/url
```

## Add a Post
```shell
curl \
  -X POST \
  -H "Content-type: application/json" \
  -H "Authentication-Token: $AUTH_TOKEN" \
  -d '{
    "canonical_url": "dbd82a53-556b-4f12-a8b3-2ba25ddaed8f",
    "note": "So much style",
    "tags": [{"id": "943f5608-f23d-4c79-9359-8b28872247ca"}]
    }' \
  http://$HOST/api/post
```