# Requirement

Please setup following environment:

* Docker: https://docs.docker.com/engine/install/
* Docker compose: https://docs.docker.com/compose/install/
* Node.js (recommend version: 16.15 LTS): https://nodejs.org/en/download/
* Git: https://github.com/git-guides/install-git

IDE
* Visual Studio Code: https://code.visualstudio.com/
* Install **npm** extension: https://marketplace.visualstudio.com/items?itemName=eg2.vscode-npm-script

## For Windows user

### autocrlf
Please execute following command in your terminal (CMD命令提示字元 or Power Shell):
````
git config --global core.autocrlf input
````

Read this article for further information: https://blog.opasschang.com/confusing-git-autocrlf/

### winnat 

Use Administrator permission to open Power Shell and execute following commands:

````dos
net stop winnat
net start winnat
````

Read this article for more information: 
- https://blog.darkthread.net/blog/clear-reserved-tcp-port-ranges/
- https://stackoverflow.com/a/66198584/6645399
 
----

# Initialize

1. Start Docker daemon.
> * For Windows and Mac OS user: Start Docker Desktop
> * For Linux user: https://docs.docker.com/config/daemon/systemd/
2. Move to the place you want put the project.
3. Get the GIT URL of project which is based on DLLL PAAS Starter. For example: https://gitlab.nccu.syntixi.dev/pudding/dlll-paas-starter.git

![image](https://user-images.githubusercontent.com/2345913/169841947-4cd8cc30-8d40-4c2b-b2e9-99cabddaa480.png)

4. Clone git: `git clone [GIT-URL]`
5. Move in the project.
6. Install Node.js's package: `npm i` or run command `npm run init_install`

![image](https://user-images.githubusercontent.com/2345913/173240051-39e5682b-af83-4bc6-b693-3b8938525779.png)

7. Test initialization by run command: `npm run init`

![2022-05-23_22-30_1](https://user-images.githubusercontent.com/2345913/169842691-9968792b-7858-4948-8f35-29fafbc81b12.png)

9. Your initialization of project is completed when "FINISH" appear.
10. You can check the application and administration page in following URL:
  * APP: `http://localhost:8080/`
  * ADMIN: `http://localhost:8000/`

----

# Start development 

You should run `npm run init` after doing following setup:
- Setup application server in Dockerfile: `/config/Dockerfile`: [Application Server](Application-Server)
- Setup configuration files: `/config/project.yml`: [Config: Configuration](Config---Configuration)
- Setup application and database's initialized status with `/data/*.zip`: [Data: Application & Databases](Data---Application-&-Databases)

The following changes will take effect immediately:
- Modify the Application code: [Application Code](Application-Code)
- Build test specs in `/test/cypress/integration/app/*.spec.js` and run `npm run test`: [Test](Test)

----

# Push to Gitlab

1. Write message in `/config/git_commit_message.txt`. Message will be used in each **commit** and **docker image tag name**.
2. Run `npm run git_push` to add, commit and push to Gitlab.
3. After you push to Gitlab, the CI runner will deploy your application to Kubernetes. 

## Quick update

If you only modify the files in `/app` and you want to update server quickly, change the configuration `deploy.only_update_app` to **true** in `/config/project.yml`.

````yaml
# /config/project.yml
deploy:
  only_update_app: true
````

Quick update mode use `git pull` to update the files in app. Other changes include configuration will not take effect.

## Build update

If you update configuration in `/config/`, ZIP backups in `/data/`, YAML files in `/deploy/template/`, or tests in `/test/cypress/integration/app`, please change the configuration `deploy.only_update_app` to **false** in `/config/project.yml`.

````yaml
# /config/project.yml
deploy:
  only_update_app: false
````

## Prevent update

If you only want to push files to Gitlab without update the application server, please change the configuration `deploy.enable` to **false** in `/config/project.yml`.

````yaml
# /config/project.yml
deploy:
  enable: false
````
# Release disk space from docker

For more information: https://stackoverflow.com/a/34616890/6645399

````
docker system prune -af
````

----

# Next: Publish

Publish application docker image: [Publish Docker image](Publish-Docker-image)
