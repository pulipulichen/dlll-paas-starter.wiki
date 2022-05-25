You can build a docker image for other members of the Gitlab.

1. Set **deploy.only_update_app** to **false** in `/config/project.yaml` :

````yaml
# /config/project.yaml
deploy:
  only_update_app: false
````

2. Ensure you backup application's data and databases' data in `/data/*.Zip. You can backup data in DATA gadget: [Data Application & Databases](Data---Application-&-Databases)

3. Set a name in **deploy.tag_prefix** in `/config/project.yaml`

````yaml
# /config/project.yaml
deploy:
  tag_prefix: starter
````

4. Change `/init-date.txt` to build whole project.