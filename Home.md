Welcome to the django-rest-skeleton wiki!

TEMPORARY NOTES
New django REST project setup
# Note: If you use TokenAuthentication in production you must ensure that your API is only available over https.

# USE THIS TO CREATE THE ACTUAL USER FROM THE API: https://docs.djangoproject.com/en/1.8/topics/auth/default/

$ mkvirtualenv <project-name>
$ pip install -r requirements.txt
$ python manage.py migrate

To start new apps inside djangorest
$django-admin.py startapp users


# Curl CALLS:
* curl -X POST -d "username=admin&password=admin" http://localhost:8000/v1/auth/login/

* curl -X POST http://localhost:8000/v1/auth/logout/ -H 'Authorization: Token 6da751e37e07b33f6d9fb4e002940d9235027346'

* curl -X GET http://localhost:8000/v1/accounts/profile/1/ -H 'Authorization: Token bbb248801689a0ba1e2e60c6f8ab20cf84224596'

* curl -X GET http://localhost:8000/v1/accounts/ -H 'Authorization: Token bbb248801689a0ba1e2e60c6f8ab20cf84224596'