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

# Keywords in Docker file

Gitlab CI will use the setting in `/config/Dockerfile` to build docker image and deploy to Kubernetes.
- **WORKDIR**: It should be the `/app/` codes in the application server. Default is `/app/`.
- **COPY**: copy `/app/` codes to the application server.
- **ENV**: Setup any environment variables for your docker image. (optional)
- **EXPOSE**: The main port to connect application server. Default is `80`.
- **USER**: The main user to run in the application server. Default is `root`.
- **CMD**: It should be the main command to execute.

# Session

- Default session path is `/tmp/session`. You can change the configuration *app.share_data_path* in `/config/project.yaml`.
- The data in session path is shared between the deployment replicas.