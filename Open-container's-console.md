* You can open container's console via Rancher.
* However, **any changes will be reset in sometime** due to the controller mechanism for Kubernetes. Your changes are temporary and just for debug. 
* To change your applications permanently, please revise your code in `/app` and `/config/Dockerfile`.

Let's open container's console.

# 1. Get the namespace and name of repository.

![image](https://user-images.githubusercontent.com/2345913/170337422-18873004-628c-4982-8df4-d6a2cc1e9821.png)

Give dlll-paas-starter repository as an example:
- namespace: pudding
- name: dlll-paas-starter

Your project's namespace in Kubernetes will be `<name>-<namespace>` (dlll-paas-starter-pudding).

## Error

![image](https://user-images.githubusercontent.com/2345913/173854710-aa5b2350-2c89-41d2-a548-4144a0786dda.png)

If you got error message, like:
* '_xsrf' argument missing from POST

![image](https://user-images.githubusercontent.com/2345913/173855073-9db34576-1882-42ee-ac15-ac509464af84.png)

Please disable the Acrobat chrome extension.

----

# 2. Search deployments in Rancher

https://rancher.nccu.syntixi.dev/dashboard/c/local/explorer/apps.deployment

![image](https://user-images.githubusercontent.com/2345913/170338028-be4ac461-62d1-42eb-a8e9-495a49cbc894.png)

1. Open the **Deployments** in Rancher. 
2. Type "<name>-<namespace>" in filter input field.
3. You can find out all the deployments in your project.

# 3. Open the console of a container

![image](https://user-images.githubusercontent.com/2345913/170338782-9c02d7c2-603a-49e2-b656-b6c125abfbf5.png)

In most case, you may want to open the console of the app container. The app **container** is part of **pod**, and **pod** is controlled by **app-deployment-dlll-paas-starter-pudding** deployment. Please enter the deployment.

![image](https://user-images.githubusercontent.com/2345913/170338884-53eb4560-d02e-42dc-a808-778226646d5f.png)

There are a pod in the deployment. Deployment will create replicas of the pod to handle high loading usage. Sometimes you may see there are more then one pod.

![image](https://user-images.githubusercontent.com/2345913/170340853-eed2f66f-eb59-420c-9873-3a9e3c97ba6e.png)

Please select a pod and click the menu right of the pod. Enter **Execute Shell**.

![image](https://user-images.githubusercontent.com/2345913/170341155-5cddc054-6308-46d6-9c7c-0fbb06d68ad3.png)

The first container's console is opened. You can use the dropdown input to select other containers in the pod.

You can debug the server now.

Caution again: **Any changes will be reset in sometime!!**
