Það er heppilega ekki erfitt að láta gagnagrunninn virka. Það þarf bara að bæta við nokkrum línum í `settings.py`:

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2',
            'NAME': 'django',
            'USER': 'django',
            'PASSWORD': '1646a9e05e0de611508fc76a473d198f',
            'HOST': 'localhost',
            'PORT': '',
        }
    }
Lykilorðið sem þú notar er **ekki** það sama og lykilorðið hér. Það er hægt að finna annaðhvort í motd í ssh terminalinu eða undir `/root/.digitalocean_passwords`.

Til þess að læra meira um gagnagrunna og django mæli ég með vídeó tutorialinu sem er á forsíðunni [(og hér því þú ert latur/löt)](https://www.youtube.com/watch?v=IU3LbtbmXXI&index=6&list=PL6gx4Cwl9DGBlmzzFcLgDhKTTfNLfX1IK&pbjreload=10).