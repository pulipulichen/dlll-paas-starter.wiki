# Requirement

Please setup following environment:

* Docker: https://docs.docker.com/engine/install/
* Docker compose: https://docs.docker.com/compose/install/
* Node.js (recommend version: 16.15 LTS): https://nodejs.org/en/download/
* Git: https://github.com/git-guides/install-git

## Recommend IDE

* Visual Studio Code: https://code.visualstudio.com/

----

# Initialize

1. Move to the place you want put the project.
2. Get the GIT URL of project which is based on DLLL PAAS Starter. For example: https://gitlab.nccu.syntixi.dev/pudding/dlll-paas-starter.git

![image](https://user-images.githubusercontent.com/2345913/169841947-4cd8cc30-8d40-4c2b-b2e9-99cabddaa480.png)

3. Clone git: `git clone [GIT-URL]`
4. Move in the project.
5. Install Node.js's package: `npm i`
6. Test initialization by run command: `npm run init`

![2022-05-23_22-30](https://user-images.githubusercontent.com/2345913/169842681-838792df-7434-4dea-9fbe-80c401b4bc22.png)

![2022-05-23_22-30_1](https://user-images.githubusercontent.com/2345913/169842691-9968792b-7858-4948-8f35-29fafbc81b12.png)

7. Your initialization of project is completed when "FINISH" appear.
8. You can check the application and administration page in following URL:
  * APP: `http://localhost:8080/`
  * ADMIN: `http://localhost:8000/`

----

# Development start 

You should run `npm run init` after doing following setup:
- Setup application server in Dockerfile: `/config/Dockerfile`: [Application Server](Application-Server)
- Setup configuration files: `/config/project.yml`: [Config: Configuration](Config---Configuration)
- Setup application and database's initialized status with `/data/*.zip`: [Data: Application & Databases](Data---Application-&-Databases)

The following changes will take effect immediately:
- Modify the Application code: [Application Code](Application-Code)
- Build test specs in `/test/cypress/integration/app/*.spec.js` and run `npm run test`: [Test](Test)

----

# Publish application docker image

1. Register an account on Docker Hub. https://hub.docker.com/signup 
2. Login docker hub in console. `docker login` .
3. Setup docker registry's repository and tag name in **deploy.publish_dockerhub** in `/config/project.yml` .

````yaml
deploy:  
  publish_dockerhub: "username/repository-name:tag-name"
````

4. Execute the publish command: `npm run publish`
5. You can use ...