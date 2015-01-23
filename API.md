# Create a user

```shell
HOST=urler.herokuapp.com
curl -X POST -H "Content-type: application/json" http://$HOST/api/person \
-d '{"username": "meandmybadself", "name": "Jeffery", "email": "meandmybadself@gmail.com", "password": "yoyoyoyo"}'
```
# Get a specific user

```shell
curl -H "Content-type: application/json" http://$HOST/api/person/meandmybadself
```