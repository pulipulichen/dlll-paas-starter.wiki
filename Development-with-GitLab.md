# Start a new project

## Import Project
1. Login Gitlab

2. Menu > Create new project

![image](https://user-images.githubusercontent.com/2345913/169870927-14849a97-6ace-49c3-af0c-f791e90595ca.png)

3. Import project

![image](https://user-images.githubusercontent.com/2345913/169871022-34c6f453-586d-41e6-93d7-a8fcadb71316.png)

4. Repo by URL

![image](https://user-images.githubusercontent.com/2345913/169871062-e901737d-2315-48bb-a1f5-2b8576532459.png)

5. Setup import configuration:
 * **Git repository URL**: `https://gitlab.nccu.syntixi.dev/pudding/dlll-paas-starter.git`
 * **Username**: Your GitLab username.
 * **Password**: Your GitLab password.
 * **Project name**: Only accept English letter, number and hyper "-" .
 * **Visibility Level**: Internal
 * Click **Create project**

6. Wait for import progress and get the Git URL of the new project:

![image](https://user-images.githubusercontent.com/2345913/169871761-34fc7c96-a45c-4a1c-a4a1-638f5dccca62.png)

## Initialization

1. Disable Email Notification: 
> 1. Settings 
> 2. Visibility, project features, permissions
> 3. Expand
> 4. Disable email notifications **check**
> 5. Save changes

![image](https://user-images.githubusercontent.com/2345913/170488164-767ffe29-da8f-4512-a16d-e115a1f41a08.png)

2. Enter the `/config/status.yaml`.

![image](https://user-images.githubusercontent.com/2345913/173179913-2498a5a2-dc2f-41fa-af42-9dc561b2ca54.png)

3. Click **Edit** button.

![image](https://user-images.githubusercontent.com/2345913/173179924-4f3a9f3d-2e2f-4b9e-9019-44f414a77955.png)

4. Change the **init_date** to current time.

![image](https://user-images.githubusercontent.com/2345913/173180063-d98c3796-a7fc-4a0f-8acc-096ad53128f5.png)

5. Click **Commit changes** button.

![image](https://user-images.githubusercontent.com/2345913/169872227-bf91e20f-0858-4702-85bc-f544ec785469.png)

6. Left navigation sidebar > CI/CD > Jobs

![image](https://user-images.githubusercontent.com/2345913/169872326-990ab47d-c596-4b03-9c36-c450a9af15b1.png)

7. The CI jobs are running. The time required for initialization is about 15 minutes.

![image](https://user-images.githubusercontent.com/2345913/169872488-ff737852-4af4-441e-a264-84d652e84049.png)

8. If the **test_cypress** is passed, The initialization is finish.

![image](https://user-images.githubusercontent.com/2345913/169873112-ce674070-29c0-4db2-8b1a-a5fb68fb686f.png)

9. Enter the **test_cypress** job, you can find out the application and administration pages' URL.

![image](https://user-images.githubusercontent.com/2345913/169894092-d82eefbe-0f61-4c72-972a-2f851e14ec66.png)

----

# Next

* Adjust public server performance: [Public server setup](Public-server-setup)
* Setup your local development environment: [Local Development](Local-Development)