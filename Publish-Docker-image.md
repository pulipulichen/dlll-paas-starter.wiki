
1. Register an account on Docker Hub. https://hub.docker.com/signup 
2. Login docker hub in console. `docker login` .
3. Setup docker registry's repository and tag name in **deploy.publish_dockerhub** in `/config/project.yml` .

````yaml
deploy:  
  publish_dockerhub: "username/repository-name:tag-name"
````

4. Execute the publish command: `npm run publish`
5. You can use ...