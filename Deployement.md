# Capistrano

we've used capistrano to deploy our website and we followed [this course](http://slides.com/osaris/deploiement-applis-web?token=h9B4QkBN#/).
we haven't automated all the operations so when you deploy the website on the server by using `cap production deploy` you'll have to connect to the server by ssh and do the following operations:
* activate the python venv which is in the shared folder 
* install the requirements.txt `pip install -r requirements.txt`
* migrate the database `python manage.py migrate`
* reload uwsgi `sudo sv reload uwsgi`

normally this will do the job.

# Nginx

In our nginx configuration file we added two lines :

`   location /static {
	alias /home/poweruser/www/Home2Share/current/Home2ShareProject/main/static/;	
    }`

`   location /media {
	alias /home/poweruser/www/Home2Share/current/Home2ShareProject/media/;
    }`
 
to specify where are the static files (js and css) and where are the medias like images located.