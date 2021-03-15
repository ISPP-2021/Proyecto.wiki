# Indice

0. [Contexto](#Contexto)
1. [Travis](#Travis)
2. [Heroku](#Heroku)
   1. [Línea de comandos](#Línea-de-comandos)
   2. [Información general](#Información-general)
   3. [Despliegue de aplicaciones web construidas en Java por medio del plugin Maven de Heroku](#Despliegue-de-aplicaciones-web-construidas-en-Java-por-medio-del-plugin-Maven-de-Heroku)
   4. [Variables de entorno](#Variables-de-entorno)
   5. [Add-ons](#Add-ons)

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

## Despliegue de aplicaciones web construidas en Java por medio del plugin Maven de Heroku

**Añadiendo el plugin**

Para añadir el plugin necesario en un proyecto determinado, añadir lo siguiente al fichero de construcción del proyecto, es decir, el archivo **pom.xml**

```xml
<project>
  ...
  <build>
    ...
    <plugins>
      <plugin>
        <groupId>com.heroku.sdk</groupId>
        <artifactId>heroku-maven-plugin</artifactId>
        <version>3.0.3</version>
      </plugin>
    </plugins>
  </build>
</project>
```

Luego **crear** una nueva _aplicación Heroku_ ejecutando lo siguiente : 

```bash
$ heroku create
```

**NOTA** : _La creación de una `aplicación Heroku` genera por defecto un **nombre aleatorio**, el cual se asigna a la aplicación que esta apunto de crearse si a esta se le pasa una **cadena vacía** como nombre. Si se busca establecer un nombre especifico, pasar una cadena de caracteres para conformar el nombre deseado_

```bash
$ heroku create stalion73
```

_Aún así si el proyecto en cuestión esta bajo el control de versiones proporcionado por **Git**, este detectará el nombre de aplicación que tiene el proyecto accediendo al contenido del **pom.xml**_

```xml
<configuration>
  <appName>stalion73</appName>
</configuration>
```

**Despliegue a través del plugin de Maven**

La aplicación web debe ser **empaquetada** bajo extensión **.war**, luego se **reservará** el espacio correspondiente en Heroku y finalmente se conformará su despliegue : 

```bash
$ mvn clean heroku:deploy-war
...
[INFO] -----> Packaging application...
[INFO]        - app: obscure-sierra-7788
[INFO]        - including: ./target/dependency/webapp-runner.jar
[INFO]        - including: ./target/my-app.war
[INFO] -----> Creating build...
[INFO]        - file: target/heroku/slug.tgz
[INFO]        - size: 1MB
[INFO] -----> Uploading build...
[INFO]        - success
[INFO] -----> Deploying...
[INFO] remote:
[INFO] remote: -----> Fetching custom tar buildpack... done
[INFO] remote: -----> JVM Common app detected
[INFO] remote: -----> Installing OpenJDK 1.8... done
[INFO] remote: -----> Discovering process types
[INFO] remote:        Procfile declares types -> web
[INFO] remote:
[INFO] remote: -----> Compressing... done, 49.5MB
[INFO] remote: -----> Launching... done, v157
[INFO] remote:        https://obscure-sierra-7788.herokuapp.com/ deployed to Heroku
[INFO] remote:
[INFO] -----> Done
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 01:04 min
[INFO] Finished at: 2014-11-11T16:07:11-06:00
[INFO] Final Memory: 20M/304M
[INFO] ------------------------------------------------------------------------
```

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