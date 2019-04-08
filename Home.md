# Welcome to the MeanSocialNetwork wiki!

Welcome to the wiki, a collection of information about the MeanSocialNetwork project. The MeanSocialNetwork is a simple web base social network.
This project was generated with Angular CLI version 7.3.8 , Node.js version 8.11.2 and  mysql.Frontend working with Mdb (Material Design for Bootstrap (Angular version)).

# How it works
The project has a backend with some api based on nodejs in app directory and a frontend based on angularjs with ajax request in client directory.
Local server's URL is localhost:3000 and local client's URL is localhost:4200.Clone the repository or download it and start.

# Setup
* Install NodeJS
* Install mysql
* npm install (run it in main root of project and client root)

# Running locally
* node index.js (run it in main root of project)
* ng serve (run it in client directory of project)
* open http://localhost:4200/

# Project structure
```$/
  app/                      ---->server directory 
    config/                 ---->database config files 
    controller/             ---->api controller file
    model/                  ---->database model file
    router/                 ---->api route file 
  client/                   ---->client directory
    src/                    ---->angular app directory
      assets/               ---->assets directory such as images,fonts, ...
      app/                  ---->app components directory
        dashboard/          ---->dashboard component
        login/              ---->login component
        navabar/            ---->navigation component
        profile/            ---->profile component
        app.component.html  ---->root component html file
        app.component.ts    ---->root component script controller file
        app.module.ts       ---->root component script module file
        app.component.scss  ---->root component styles file
        login.guard.ts      ---->login component guard file (for knowing user is logged in or not)
        login.service.ts    ---->login service file (for authentication user)
        search.service.ts   ---->search service file(for live search people)
  index.js                  ---->main app server index file
  package.json              ---->dependencies json file
```
 
# Api list

``` 
    app.post('/api/auth', controller.signin);                                  ---->authentication api
    app.post('/api/profile/update', [verifyToken], controller.updateProfile);  ---->update profile data api
    app.post('/api/user/poke',  controller.createPoke);                        ---->poking user if searched api
    app.get('/api/user', [verifyToken], controller.userContent);               ---->get user info api
    app.get('/api/user/list', controller.userList);                            ---->get users list for search people api
```

### NOTE! 
**For insert data in database use bcrypt hashed password in password(i.e. b0$GAr7E38xZ0.pIq8SgwoYpuqWKepsGA1HgejbZXmm0dOlHbPzOSB9q for 123456789 password)**

# poking module description
search people and click it poke user,and user can see poked number after login,now toast(not implemented notification after poke and see who poked user,count of poked must be reset after user open and see that)

# video address
* Desktop  https://www.youtube.com/watch?v=oR-yIDNHUkA&feature=youtu.be
* Mobile  https://www.youtube.com/watch?v=m7RsN2wLfyc&feature=youtu.be

# Total time spent
Total 22 hours time spend for the project : 
  * Learning 8h
  * coding 10h
  * debugging 4h
 



 
 
