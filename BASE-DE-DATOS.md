## User (AbstractUser):

Aquest model estén el model d'usuari predeterminat de Django, AbstractUser, amb camps addicionals per a un joc de navegador, com ara nivell, vida actual, mana actual i experiència.
També afegeix camps de relació molts a molts per a grups i permisos d'usuari.
## GlobalOption (models.Model):

Aquest model emmagatzema opcions globals per al joc de navegador, com ara la data d'inici, data de finalització i última data d'actualització cron.
## Action (models.Model):

Aquest model defineix les accions que els usuaris poden realitzar en el joc de navegador, com ara agressiva, defensiva o neutra.
També especifica els costos de mana, la taxa d'èxit i els punts que s'obtenen.
## Event (models.Model):

Aquest model registra esdeveniments específics del joc de navegador, com ara accions realitzades per usuaris i el seu èxit o fracàs.
Està relacionat amb els models Action i User.
## Log (models.Model):

Aquest model registra els registres d'activitat del joc de navegador, com ara informació, advertències, errors i errors fatals.
Està relacionat amb el model User.
En resum, aquests models defineixen les estructures de dades per a un joc de navegador senzill, incloent-hi usuaris, opcions globals, accions, esdeveniments i registres d'activitat.