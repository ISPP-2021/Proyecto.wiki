# Indice

0. [Contexto](#Contexto)
1. [Travis](#Travis)
2. [Heroku](#Heroku)
   1. [Línea de comandos](#Línea-de-comandos)
   2. [Información general](#Información-general)
   3. [Variables de entorno](#Variables-de-entorno)
   4. [Add-ons](#Add-ons)

# Contexto

Para la gestión del Application Life Manager se utilizarán las herramientas de **travis** para la integración continua y **Heroku** para el despliegue de la aplicación en la nube

# Travis
Para la integración de Travis en el repositorio se ha seguido la [documentación oficial](https://docs.travis-ci.com/user/tutorial/) de la aplicación web. Aun así se desarrollará un pequeño desglose de los mismos:

1. Crear un archivo travis.yml para poder lanzar las builds en Travis
2. Otorgar permisos a Travis para poder acceder al repositorio **(NECESARIO PERMISOS DE OWNER EN EL REPOSITORIO)**
3. Cada vez que se realize un commit, se lanzará una build en Travis

# Heroku

## Línea de comandos
La línea de comandos de `heroku`(_CLI_) constituye una parte fundamental a la hora de interactuar y trabajar con esta tecnología. Usada para llevar a cabo prácticamente cualquier tarea respectiva a Heroku desde la terminal.

Su instalación depende en función del **sistema operativo** de destino en el cual se vayan a realizar las tareas correspondientes.

**NOTA** : _La línea de comandos de Heroku requiere **Git**. Es por tanto obligada la presencia de este programa para poder si quiera realizar la posterior instalación de Heroku_

- **macOS** : 
```bash
$ brew tap heroku/brew && brew install heroku
```

- **Windows** : Se proporciona un instalador atendiendo a si Windows dispone de una arquitectura de **32** o **64** bits.

- **Ubuntu 16+**
```bash
$ sudo snap install --classic heroku
```

**Verificación de la instalación**

En una **terminal** del sistema, usar el comando `heroku --version` : 
```bash
$ heroku --version
heroku/7.50.0 darwin-x64 node-v12.16.2
```

En la salida producida por el comando anterior debería mostrarse `heroku/x.y.z. De no mostrarse esta salida, pero si haber realizado la instalación correspondiente de la línea de comando de Heroku(_Heroku CLI_), es posible que en el sistema ya existiese previamente una instalación antigua de este programa. En dicho escenario realizar una instalación de la antigua versión que esta generando el bloqueo de su nueva predecesora.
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
```bash
jdbc:mysql://lyn7gfxo996yjjco.cbetxkdyhwsb.us-east-1.rds.amazonaws.com:3306/ozznpwiwbvp2oq2m?password=wn8d8tmj9ljfe6eg&user=f7po49y8o36yxxy4
```
- **$SPRING_DATASOURCE_URL** : 
```bash
jdbc:mysql://lyn7gfxo996yjjco.cbetxkdyhwsb.us-east-1.rds.amazonaws.com:3306/ozznpwiwbvp2oq2m?password=wn8d8tmj9ljfe6eg&user=f7po49y8o36yxxy4
```
- **$SPRING_DATASOURCE_USERNAME** : 
```bash 
f7po49y8o36yxxy4 
```
- **$SPRING_DATASOURCE_PASSWORD** : 
```bash
wn8d8tmj9ljfe6eg
```

## Add-ons

[JawsDB MySQL](https://dashboard.jawsdb.com/mysql/dashboard)

Para conocer a fondo el funcionamiento de esta herramienta tecnológica, consultar con su [documentación](https://elements.heroku.com/addons/jawsdb) oficial.