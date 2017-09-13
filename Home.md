# Velkominn á wikisíðu VEF3A3U!
Hér er hægt að finna flestar þær upplýsingar sem ég nýtti mér við django vefþjóninn í þessum áfanga.

Ég notaði í grunninn "Django 1.8.7 on 16.04" one-click-app frá DigitalOcean. Mikilvægustu hlutirnir sem það kom með er Django, gunicorn og nginx.

Ég notaði þetta fullt frá DigitalOcean community:  
https://www.digitalocean.com/community/tutorials/how-to-use-the-django-one-click-install-image-for-ubuntu-16-04 

Frábært django video tutorial:  
https://www.youtube.com/playlist?list=PL6gx4Cwl9DGBlmzzFcLgDhKTTfNLfX1IK  
  **ATH að þetta er gert á local vél án þess að hafa nginx on gunicorn.**

## Mitt auka-tutorial
Það er fullt af aukahlutum sem er ekki hægt að finna í þessu sem ég hef fundið hér og þar um netið. Það er tildæmis ekkert um static skrár, hvernig á að setja upp nginx, og https. Ég ætla að útskýra hvernig ég gerði þetta allt.

### Hvað er gunicorn?
Gunicorn er í raun það sem keyrir Django. Ef þú horfir á vídeóin þá sérðu að venjulega þegar kóði breytist þá breytist vefsíðan líka dynamically. Þegar gunicorn er notað þarftu að keyra þessa skipun í hvert skipti sem þú vilt breyta einhverju:

    service gunicorn restart

Gunicorn er öruggara og betra en innbyggði vefþjónnninn í django. Gunicorn virkar sem milliliðurinn hjá Django og Nginx.

### Hvað er nginx
Nginx er vefþjónnin sem Django keyrir á. Undir

     /etc/nginx/sites-available
er hægt að finna skrá sem heitir einungis django. Þessi skrá er aðlal-nginx stillingaskráin og hún er rosalega mikilvæg. Mína útgáfu er hægt að finna hér: [django](https://github.com/GudniNatan/VEF3A3U/blob/master/django_project/django_project/django)

Í efstu línunum er hægt að sjá tenginguna við gunicorn. 

Inni í server blokkinni er hægt að sjá eina mikilvægustu línuna.

    # your Django project's static files - amend as required
    location /static {
	    alias /home/django/django_project/django_project/static;
    }

Þetta er fyrir static skrár eins og til dæmis allt css, javascript og jafnvel myndir og myndbönd. Það gæti þó verið betra að nota /media fyrir eitthvað af þessu. Ég fer meira í þessar static skrár eftir smá.

**ATH að seinasti hlutinn á skránni sem byrjar á `ssl_certificate` er aðeins nauðsynlegur ef þú ætlar að nota https**