# Build publish application package

## Push docker image to Docker Hub

1. Register an account on Docker Hub. https://hub.docker.com/signup 
2. Login docker hub in console. `docker login` .
3. Setup docker registry's repository and tag name in **deploy.publish_dockerhub** in `/config/project.yml` .

````yaml
deploy:  
  publish_dockerhub: "username/repository-name:tag-name"
````
4. Execute the publish command: `npm run publish_push_image`

## Build package 

1. Execute the publish command: `npm run publish_package`

![image](https://user-images.githubusercontent.com/2345913/173190664-25ed8319-ac28-47d2-bf2f-78e0924c0ad8.png)

2. Get the publish result: `/publish/<tag>-<date>.7z`

----

# How to use the publish application package

1. Extract the publish application package `<tag>-<date>.7z` . If you cannot extract 7z format, please install PeaZip: https://peazip.github.io/index.html 
2. Move to the folder.
3. Execute the **start** script in your platform.
4. Open URL in browser:
> * APP: http://localhost:8080/
> * ADMIN: http://localhost:8000/
