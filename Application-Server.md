You can setup your application server via modifing the Dockerfile in `config/Dockerfile`.

# Template

There is the simplest template for Node.js.

````
FROM node:18-alpine3.14

COPY app/ /app/
WORKDIR /app/
RUN npm i

CMD ["node", "/app/index.js"]
````

Read [Best practices for writing Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/) for more information.

# FROM

* You can search the suitable environment in dockerhub: https://hub.docker.com/search?q=
* You also can use the private docker image in GitLab.

* Only debian and ubuntu releases are accepted.
* Please don't use "alpine" release.

# CMD

* Please setup CMD in `/config/project.yml` .