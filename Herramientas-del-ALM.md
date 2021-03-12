Para la gestión del Application Life Manager se utilizarán las herramientas de **travis** para la integración continua y **Heroku** para el despliegue de la aplicación en la nube

# Travis
Para la integración de Travis en el repositorio se ha seguido la [documentación oficial](https://docs.travis-ci.com/user/tutorial/) de la aplicación web. Aun así se desarrollará un pequeño desglose de los mismos:

1. Crear un archivo travis.yml para poder lanzar las builds en Travis
2. Otorgar permisos a Travis para poder acceder al repositorio **(NECESARIO PERMISOS DE OWNER EN EL REPOSITORIO)**
3. Cada vez que se realize un commit, se lanzará una build en Travis

# Heroku

## Información general
```bash
=== stalion73
Addons:         jawsdb:kitefin
Auto Cert Mgmt: false
Dynos:          web: 1
Git URL:        https://git.heroku.com/stalion73.git
Owner:          antferdom@alum.us.es
Region:         us
Repo Size:      0 B
Slug Size:      204 MB
Stack:          heroku-20
Web URL:        https://stalion73.herokuapp.com/
```
**Aplicación desplegada** : [stalion73](https://stalion73.herokuapp.com/)
 
## Variables de entorno

- **$JDBC_DATABASE_URL** : 

jdbc:mysql://lyn7gfxo996yjjco.cbetxkdyhwsb.us-east-1.rds.amazonaws.com:3306/ozznpwiwbvp2oq2m?password=wn8d8tmj9ljfe6eg&user=f7po49y8o36yxxy4

- **$SPRING_DATASOURCE_URL** : 

jdbc:mysql://lyn7gfxo996yjjco.cbetxkdyhwsb.us-east-1.rds.amazonaws.com:3306/ozznpwiwbvp2oq2m?password=wn8d8tmj9ljfe6eg&user=f7po49y8o36yxxy4

- **$SPRING_DATASOURCE_USERNAME** : f7po49y8o36yxxy4
- **$SPRING_DATASOURCE_PASSWORD** : wn8d8tmj9ljfe6eg

## Add-ons

[JawsDB MySQL](https://dashboard.jawsdb.com/mysql/dashboard)

Para conocer a fondo el funcionamiento de esta herramienta tecnológica, consultar con su [documentación](https://elements.heroku.com/addons/jawsdb) oficial.