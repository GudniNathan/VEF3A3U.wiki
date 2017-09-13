## Hvernig á ég að nota static skrár?

Static skrár eru allar skrár sem serverinn mun ekki breyta eins og til dæmis css og javascript skrár. Með þessari uppsetningu sér Nginx um að færa þér static skrár en fyrst þarftu að benda á hvar static skrárnar eiga að vera fyrir nginx. **ATH að þetta er ekki staðurinn sem þú lætur skrárnar, heldur aðeins hvar nginx getur fundið þær**. Þetta lýtur svona út hjá mér en þú getur valið hvaða skrá sem er (algengt er að gera það undir /www/ skránni). Svona er þetta í `/etc/nginx/sites-available/django`:

    # your Django project's static files - amend as required
    location /static {
	    alias /home/django/django_project/django_project/static;
    }

Næst þarftu að setja þessar línur allar inn í settings.py skránna. Láttu þær þar sem að það eru núþegar línur um static skrár. 

    PROJECT_DIR = os.path.dirname(os.path.abspath(__file__))
    STATIC_ROOT = os.path.join(PROJECT_DIR, 'static')
    
    # Herna geturu latid static skrar fyrir oll app.
    STATIC_PATH = os.path.join(BASE_DIR,'static')
    
    # Thessi lina bendir a thad sama og ngingx skrain
    STATIC_URL = '/static/' # You may find this is already defined as such.
    
    STATICFILES_DIRS = (
        STATIC_PATH,
        # Herna laeturu static foldera fyrir hvert app. I thessa foldera seturu skrarnar.
        os.path.join(BASE_DIR, 'routing/static'),
        os.path.join(BASE_DIR, 'MVC/static'),
    )

Síðan læturu static-skrárnar þínar inn og keyrir þessar skipanir (þarft að vera skráður inn sem root):

    $ cd /home/django/django_project
    $ python manage.py collectstatic



