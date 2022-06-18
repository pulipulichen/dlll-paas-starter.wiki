You can setup your application server via modifing the Dockerfile in `config/Dockerfile`.

# Template

There is the simplest template for Node.js.

````
FROM node:18.2.0-buster

# ------------------
# Install packages

WORKDIR /app/
COPY app/package.json /app/
RUN npm i
RUN npm install -g nodemon

# ------------------
# Following configuration will be used within CI/CD for Kubernetes. Please keep them at the bottom of file.
# More information: https://github.com/pulipulichen/dlll-paas-starter/wiki/Application-Server

COPY app/ /app/
USER root
EXPOSE 80
ENV env1=a
ENV env2=node
WORKDIR /app/
CMD ["nodemon", "/app/index.js"]
````

Read [Best practices for writing Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/) for more information.

# FROM

* You can search the suitable environment in dockerhub: https://hub.docker.com/search?q=
* You also can use the private docker image in GitLab.

* Only debian and ubuntu releases are accepted.
* Please don't use "alpine" release.

# Key parameters in Docker file

Gitlab CI will use the setting in `/config/Dockerfile` to build docker image and deploy to Kubernetes.
- **WORKDIR**: It should be the `/app/` codes in the application server. Default is `/app/`.
- **COPY**: copy `/app/` codes to the application server.
- **ENV**: Setup any environment variables for your docker image. (optional)
- **EXPOSE**: The main port to connect application server. Default is `80`.
- **USER**: The main user to run in the application server. Default is `root`.
- **CMD**: It should be the main command to execute.

## How to find out the configuration of existing Docker image

The Docker image's Dockerfile can be find in the detail of tag.

For example, you can find the `php:7.4.30-apache-buster` in following URL:
https://hub.docker.com/_/php?tab=tags&page=1&name=7.4.30-apache-buster

![image](https://user-images.githubusercontent.com/2345913/174425275-09784257-25ab-407e-8e14-464f27d76570.png)

Click the tag name and you can read the Dockerfile of the Docker image. 
https://hub.docker.com/layers/php/library/php/7.4.30-apache-buster/images/sha256-2f92bc4a8ad4e44503e714198d7b2e6da48fae8eb54ab85dd1da07fad3aa4a7c?context=explore

![image](https://user-images.githubusercontent.com/2345913/174425303-a8bd6974-b20e-4cec-9f4d-ce6ed2fb92b3.png)

You can find out key parameters in the Dockerfile:

* IMAGE LAYER 28: **WORKDIR** /var/www/html (only the **latest** WORKDIR will take effect)
* IMAGE LAYER 29: **EXPOSE** 80
* IMAGE LAYER 30: **CMD** ["apache2-foreground"] (only the **latest** CMD will take effect)

If the **USER** does not set it, **root** is used by default.
If the **WORKDIR** does not set it, **/** is used by default.

----

# Session

- Default session path is `/tmp/session`. You can change the configuration *app.share_data_path* in `/config/project.yaml`.
- The data in session path is shared between the deployment replicas.