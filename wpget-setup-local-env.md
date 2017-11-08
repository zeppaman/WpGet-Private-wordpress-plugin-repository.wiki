##Repository folders
* logs: logs files (git ignored)
* src: php backend source
* src-ui: angular 2 based front end application
* web
   * catalog: rest api for plugin managment and publishing
   * api: rest api for frontend and integration
   * auth: api for authentication
   * ui: dist folder for front-end application (git ignored).
* vendor: composer vendor folder (git ignored)

WpGet is composed from two components:
* Backend
* Front-end

Backend is a slim framework based php application, while frontend is an angular2 application based on primeNG ui framework.
In order to run project locally, you have to follow these steps:

* clone solution
* Backend
    * open src folder with Visual Studio Code. 
    * restore composer dependencies with *composer install*
    * Run php from the root. This will run the php application.
* Frontend
    * open src-ui folder with Visual Studio Code. 
    * From integrated command line or a regular shell, run npm install
    * From integrated command line or a regular shell, run ng serve to startup application and watch changes
* Database
    * project is configured to startup over a MySQL database with username\name\password equal to WpGet. Just recreate this locally to startup as-is, or change configuration.



## Prerequisites

* composer installed
* node installed
* php 5.6+
* mysql or other db
* php.ini:
    * extension=php_mbstring.dll
    * extension=php_pdo_mysql.dll (or other PDO if you preferr othet db than mysql)
    * set timezone, i.e. date.timezone ="Europe/Rome"


#Visual Studio Code Packages
* bmewburn.vscode-intelephense-client
* brapifra.phpserver

