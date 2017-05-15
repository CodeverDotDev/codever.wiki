Codingmarks.org is secured via [Keycloak](http://www.keycloak.org/about.html), which is an open source Identity und Access Management solution, which makes it easy to enable Single-Sign On and add social logins. 
 
## Setup Keycloak
This wiki page guides us in the way to setup Keycloak. We learn how to:
* install the Keycloak Server
* create realms and clients
* to enable Keycloak in our front-end and back-end parts of the application

## Installing and Booting
The first part walks us through booting up the server in standalone mode, setting up the initial admin user, and logging into the Keycloak admin console.

### Installing Distribution Files

Go to [Keycloak Downloads Page](http://www.keycloak.org/downloads.html). The latest **Server** version is listed there. We will be using version _3.1.0.Final_, which can be found also under [Downloads Archive](http://www.keycloak.org/downloads-archive.html). The Keycloak Server is contained in one distribution file 

* 'keycloak-3.1.0.Final.[zip|tar.gz]'

The 'keycloak-3.1.0.Final.[zip|tar.gz]' file is the server only distribution.  It contains nothing other than the scripts and binaries to run the Keycloak server.

Download the `.zip` version to the `/opt` directory, `unzip` it and create a symbolic link. Creating a symbolic link makes our life easier when we update to a newer version:

```
$ cd /opt
$ sudo wget https://downloads.jboss.org/keycloak/3.1.0.Final/keycloak-3.1.0.Final.zip
$ sudo unzip keycloak-3.1.0.Final.zip
$ sudo ln -s keycloak-3.1.0.Final/ keycloak
``` 
> With the right permissions, we don't need to use [`sudo`](https://en.wikipedia.org/wiki/Sudo)

> On macOS we can use [homebrew](https://brew.sh/) to install `wget`: `$ brew install wget` 

### Booting the Server

To boot the Keycloak server, we go to the _bin/_ directory of the server distribution.

Standalone Boot Scripts

![Standalone Boot Files](https://github.com/keycloak/keycloak-documentation/blob/master/getting_started/keycloak-images/standalone-boot-files.png)

To boot the server:

#### Linux/Unix

```
$ .../bin/standalone.sh
```

#### Windows

```
> ...\bin\standalone.bat
```

### Creating the Admin Account

After the server boots, open the browser and go to the [http://localhost:8080/auth](http://localhost:8080/auth) URL. The page should look like this:

![Initial welcome page](https://github.com/keycloak/keycloak-documentation/blob/master/getting_started/keycloak-images/initial-welcome-page.png)

Keycloak does not have a configured **admin** account by default. We must create one on the Welcome page.
This account will allow us to create an admin that can log into the _master_ realm's administration console so that we can start creating realms and users and registering applications to be secured by Keycloak.

>  We can only create an initial admin user on the Welcome Page, if we connect using `localhost`. This is a security precaution. We could also create the initial admin user at the command line with the `add-user-keycloak.sh` script. For more details see [Server Installation and Configuration](https://keycloak.gitbooks.io/documentation/content/server_installation/index.html) and [Server Administration](https://keycloak.gitbooks.io/documentation/content/server_admin/index.html).

### Logging in to the Admin Console

After we create the initial admin account, we can log in to the **Admin Console** by completing the following steps:

At the bottom of the Welcome page click the _Administration Console_ link.
Alternatively we can go to the console URL directly at [http://localhost:8080/auth/admin/](http://localhost:8080/auth/admin/)

> Keycloak is installed by default on port **8080**

Login Page
![Initial login page](https://github.com/keycloak/keycloak-documentation/blob/master/getting_started/keycloak-images/login-page.png)

Type the username and password we created on the Welcome page. The Keycloak Admin Console page opens.

Admin Console
![Admin Console](https://github.com/keycloak/keycloak-documentation/blob/master/getting_started/keycloak-images/admin-console.png)

> If you are curious about a certain feature, button, or field within the Admin Console, hover your mouse over the question mark `?` icon.  This will pop up tooltip text to describe the area of the console you are interested in.

## Create the codingpedia realm and a test user

### Create the codingpedia realm

Realm is the core concept in Keycloak. It secures and manages metadata for a set of users, applications and registered [OpenID Connect](http://openid.net/connect/) or [SAML](https://wiki.oasis-open.org/security/FrontPage) clients. 

> Within #codingmarks project we are only working with OpenId Connect clients.

To create a new realm, we complete the following steps:

1. Log in to the Keycloak Admin Console using the **admin** account.

Admin Console Link::
  [http://localhost:8080/auth/admin/](http://localhost:8080/auth/admin/)

2. In the top left corner dropdown menu that is titled `Master`, click *Add Realm*.  This dropdown menu lists all the realms created. The Add Realm page opens. We will be creating a brand new realm from scratch so
type `codingpedia` for the realm name and click `Create`.

Create Realm
![Create realm](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/create-realm.png)

After creating the realm, the main Admin Console page opens. The current realm is now set to `codingpedia`. We can switch between managing the `master` realm and the realm we've just created by clicking the top left corner dropdown menu.

### Create the test user
We also need a test user. To create one in the `codingpedia` realm, as well as a temporary password for that account, we need to complete the following steps:

1. In the left menu bar click *Users*. The user list page opens.

![Users](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/users.png)

2. On the right side of the empty user list, click *Add User*.

Add User
![Add User](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/add-user.png)

3. The only required field is `Username`.  When we are finished, we click *Save*.  The management page for our new user opens.

4. The next step is to define a temporary password for our new user. Click the *Credentials* tab.

Set Temporary Password
![Credentials](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/credentials.png)

5. Type a new password and confirm it. A red *Reset Password* button is displayed.
6. Click *Reset Password*, to reset the user password to the new one we specified.  

> This password is temporary and the user will be required to change it after first login. We can make it permanent by flipping the *Temporary* switch from *On* to *Off* before clicking *Reset Password*.

## Create bookmarks clients in the codingpedia realm
The applications, that are "Keycloak secured" within a realm are categorised as **clients**. We our purposes we need to define two clients:
* one for our front-end web application ([bookmarks](https://github.com/Codingpedia/bookmarks))
* one for our REST back-end api([bookmarks-api](https://github.com/Codingpedia/bookmarks-api))

### Front-end client
Keycloak comes with a client-side [https://keycloak.gitbooks.io/documentation/securing_apps/topics/oidc/javascript-adapter.html](JavaScript Library) that can be used to secure HTML5/JavaScript applications. To use the JavaScript adapter we must first create a client for our web application in the Keycloak Administration Console. 

All right, so let's create the client. In the Keycloak Console Admin menu, select **Clients**:
![Clients](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/clients.png)

Then on the top right corner we click the **Create** button and we name our web application client **bookmarks**:
![Add client](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/add-client.png)

After clicking **Save**, a more detailed view of the client opens up:
![Bookmarks Client](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/bookmarks-client.png)

You can see there are a couple of things we set, like:
* **Client Protocol** - openid-connect
* **Access Type** - we need to make sure `public` is selected for `Access Type`.
* ** Valid Redirect URIs** - Valid URI pattern a browser can redirect to after a successful login or logout
* **Web Origins** - allowed CORS origins; '*' means all origins are allowed

#### How we use it
Once the client is created, we can click on the `Installation` tab select `Keycloak OIDC JSON` for `Format Option` then click `Download`. We could place the downloaded `keycloak.json` file to be hosted on web server at the same location as your HTML pages. But we take a different approach and pass a JavaScript object with the required configuration instead. In our [Angular-CLI app](https://github.com/Codingpedia/bookmarks) the configuration comes from [`environment.ts`](https://github.com/Codingpedia/bookmarks/blob/develop/src/environments/environment.ts) file:
```
export const environment = {
  production: false,
  API_URL: 'http://localhost:3000/api',
  HOST: 'http://localhost:4200/',
  keycloak:  {
      'realm': 'codingpedia',
      'url': 'http://localhost:8380/auth',
      'clientId': 'bookmarks'
    }
}
```

To initialise Keycloak we use the [`KeycloakService`](https://github.com/Codingpedia/bookmarks/blob/develop/src/app/core/keycloak/keycloak.service.ts), which is called when we bootstrap the Angular application:
```
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

import { AppModule } from './app/app.module';
import { environment } from './environments/environment';
import {KeycloakService} from './app/core/keycloak/keycloak.service';

if (environment.production) {
  enableProdMode();
}

KeycloakService.initKeycloak()
  .then(() => platformBrowserDynamic().bootstrapModule(AppModule))
  .catch(e => window.location.reload());
```
> See my [post about Angular CLI](http://www.codingpedia.org/ama/fast-faster-angular-cli-how-i-converted-my-angular-project-to-use-angular-cli), to understand more about the front-end project's structure. 

### Back-end client
To secure our back-end we use the [Node-js Adapter](https://keycloak.gitbooks.io/documentation/securing_apps/topics/oidc/nodejs-adapter.html) which is built on top of [https://github.com/senchalabs/connect](Connect) to protect server-side JavaScript apps. It integrates well with [https://expressjs.com/](Express.js), the framework we are using.

To use Node.js adapter, first we must create a client in the Keycloak Administration Console. We follow the same approach as for the front-end client and define a **bookmarks-api** client. After the detailed view opens up, we make sure we set **Access Type** to **bearer-only**:
![Bookmarsk-API client](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/bookmarks-api-client.png)

> **Bearer only** clients are web services that never initiate a login 

#### How we use it
We need to have `keycloak-connect` in our [package.json](https://github.com/Codingpedia/bookmarks-api/blob/develop/package.json) file:
```
    "dependencies": {
        "keycloak-connect": "3.1.0"
    }
```

In the [[`users.js`](https://github.com/Codingpedia/bookmarks-api/blob/develop/routes/users.js) route is there is everything to be found regarding securing a resource with Keycloak. Here is a code snippet with that:
```
var Keycloak = require('keycloak-connect');
//add keycloak middleware
var keycloak = new Keycloak({ scope: 'openid' }, config.keycloak);
router.use( keycloak.middleware() );
.....
router.post('/:id/bookmarks', keycloak.protect(), function(req, res, next){
   ...
}
```
**Note** the following
* the `Keycloak` class provides a central point for configuration and integration with your application;
* the `keycloak` variable is configured with a scope of `openid`, and gets its configuration from an environment specific configuration object; (be default this will locate the file named 'keycloak.json' alongside the main executable of your application)
* to install the keycloak middlware we call the `keycloak.middlware()` method
* to enforce that an user must be authenticated before accessing a resource, we simply se a no-argument version of `keycloak.protect()`

This is everything we need to do, to start developing... I need to say it's a little bit long, but you get lot's of things, Single-Sign On, like OpenId-Connect Support,  social logins, user admin console, that otherwise would take lots of effort to implement by ourselves. Keycloak is a great tool, not to mention the team behind it - thank you guys!!!
 
> For a production system you should consider setting up a relational database instead of the embedded H2 database. See the "sister" wiki page - [Keycloak MySQL Setup](https://github.com/Codingpedia/bookmarks-api/wiki/Keycloak-MySQL-Setup)