# Build publish application package

1. Register an account on Docker Hub. https://hub.docker.com/signup 
2. Login docker hub in console. `docker login` .
3. Setup docker registry's repository and tag name in **deploy.publish_dockerhub** in `/config/project.yml` .

````yaml
deploy:  
  publish_dockerhub: "username/repository-name:tag-name"
````

4. Execute the publish command: `npm run publish`
5. Get the publish result: `/publish/<tag>-<date>.zip`

----

# How to use the publish application package

1. Unzip the publish application package `<tag>-<date>.zip` .
2. Move to the folder.
3. Execute the **start** script in your platform.
4. Open URL in browser:
> * APP: http://localhost:8080/
> * ADMIN: http://localhost:8000/
