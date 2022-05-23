# Build publish application package

1. Register an account on Docker Hub. https://hub.docker.com/signup 
2. Login docker hub in console. `docker login` .
3. Setup docker registry's repository and tag name in **deploy.publish_dockerhub** in `/config/project.yml` .

````yaml
deploy:  
  publish_dockerhub: "username/repository-name:tag-name"
````

4. Execute the publish command: `npm run publish`
5. Get the publish result: `/tmp/publish/app-publish-<tag>.zip`

----

# How to use publish application package

1. Unzip the publish application package `app-publish-<tag>.zip` .
2. Move to the folder.
3. Execute the command: `docker-compose up`
4. Open URL in browser: http://localhost:8080/
