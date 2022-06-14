You can adjust the performance of public application server in `/config/project.yaml` .

## Custom domain name

**deploy.custom_domain** (default is disable by commented). CI runner will prevent different servers from setting the same custom domain name.

````yaml
# /config/project.yaml
deploy:
  custom_domain: your-speical-domain
````

## Resource requests and limits: CPU, memory, storage.

The configuration of application is in `/config/project.yaml`.
````yaml
# /config/project.yaml
app:
  requests_cpu: 50m
  requests_memory: 512Mi
  limits_cpu: 500m
  limits_memory: 2048Mi
````
Others are in `/config/environment.yaml`. Following is the configuration of MySQL:
````yaml
#/config/environment.yaml
environment:
  database:
    mysql: 
      limits_storage: 450Mi 
      requests_cpu: 100m
      requests_memory: 512Mi
      limits_cpu: 500m
      limits_memory: 2Gi
````

## Application replicas

**app.max_replicas** (default: 3) in `/config/project.yaml`.

````yaml
# /config/project.yaml
app:
  max_replicas: 3
````

## Hibernate

- **app.hibernate** in `/config/project.yaml`. 
- If hibernate feature is enabled, deployments will shutdown when no more Ingress connection after **app.hibernate.wait_for_minutes**. 
- When any connection comes, the deployment will start from hibernation.
- Deployment will stay awake while continuing to connect.

````yaml
app:
  hibernate:
    enable: true
    wait_for_minutes: 180
````

## Cronjob

You can set cronjob in **app.cronjob** in `/config/project.yaml`:

````yaml
app:
  cronjob:
  - url: /cronjob
    schedule: "*/2 * * * *"
  - url: https://blog.pulipuli.info
    schedule: "*/5 * * * *"
````

* **url**: The URL you want to connect. Default host is the app.
* **schedule**: 
> * `* * * * *`: run every minutes.
> * `*/5 * * * *`: run every 5 minutes.
> * `0 2 * * *`: run everyday AM 2:00.
> * `0 2 * * sun`: run every AM 2:00 on Sunday.

````
# ┌───────────── minute (0 - 59)
# │ ┌───────────── hour (0 - 23)
# │ │ ┌───────────── day of the month (1 - 31)
# │ │ │ ┌───────────── month (1 - 12)
# │ │ │ │ ┌───────────── day of the week (0 - 6) (Sunday to Saturday;
# │ │ │ │ │                                   7 is also Sunday on some systems)
# │ │ │ │ │                                   OR sun, mon, tue, wed, thu, fri, sat
# │ │ │ │ │
# * * * * *
````

More information: https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/#cron-schedule-syntax

