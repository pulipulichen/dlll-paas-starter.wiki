In the administration page, you can do following actions:

* Open console to application.
* Backup data: [Data Application & Databases](Data---Application-&-Databases)
* Manage databases.
* Open GitLab repository page.
* Open Quay repository page.
* Open ArgoCD to monitor application deployment details.
* Open dashboards in Grafana.

# How to access administration page

* Public URL: `http://admin.<your-app-url>`
* Local URL: `http://localhost:8000`

# How to make administration page private

1. Change *deploy.admin_only_vpn* to true in `/config/project.yml`

````yaml
# /config/project.yml
deploy:
  admin_only_vpn: false
````

2. Push to Gitlab.

3. Connect PASS VPN to open the administration page.