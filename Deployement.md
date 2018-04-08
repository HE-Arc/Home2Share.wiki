# Capistrano

We've used capistrano to deploy our website and we followed [this course](http://slides.com/osaris/deploiement-applis-web?token=h9B4QkBN#/).
We haven't automated all the operations so when you deploy the website on the server by using `cap production deploy` you'll have to connect to the server by ssh and do the following operations:
* Activate the python venv which is in the shared folder 
* Install the requirements.txt `pip install -r requirements.txt`
* Migrate the database `python manage.py migrate`
* Reload uwsgi `sudo sv reload uwsgi`

Normally this will do the job.

# Nginx

In our nginx configuration file we added two lines :

```
location /static {
   alias /home/poweruser/www/Home2Share/current/Home2ShareProject/main/static/;	
}

location /media {
   alias /home/poweruser/www/Home2Share/current/Home2ShareProject/media/;
}
```
 
To specify where are the static files (js and css) and where are the medias like images located.