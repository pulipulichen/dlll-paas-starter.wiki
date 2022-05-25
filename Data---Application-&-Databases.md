# How to save current data status

1. Open **DATA** gadget from admin page.

![image](https://user-images.githubusercontent.com/2345913/169853481-aff71dca-e111-4b41-ad8f-ea6c6a696c49.png)

2. Login DATA. You can check username and password in `/config/project.yml`.
3. Select a folder and click download icon.

![image](https://user-images.githubusercontent.com/2345913/169853898-3af58ac2-6b16-45b7-b155-e095ef1f94c2.png)

4. Download **zip** to `/data/`

![image](https://user-images.githubusercontent.com/2345913/169854028-d6541c3d-5924-41e9-839a-6c29e70675f3.png)

----

# Automatic backup

* For the server in Paas (not for local), data will be automatically backed up every week. 
* Up to **4 weeks** of data will be saved. 
* You can find out the backups in the **[archive** folder of DATA gadget.

![image](https://user-images.githubusercontent.com/2345913/170202175-a6681863-b1e0-44ec-905d-06f3a3523d64.png)

----

# Reset application's data status to `/data/*.zip`

1. When you initialize the project at first time. Application's data status is based on the `/data/*.zip`. After initialization, the files in application's data folder and database changes will not be reset.
2. If you want to reset data status to `/data/*.zip`, please modify the data's persist_data to `false` in `/config/project.yml`:

````yaml
data: 
  persist_data: false
````

Caution: **your data will be reset!!** Please save all your data before you do it.

3. After you restart `npm run init` or run deploy in GitLab, the data status will be reset.

----

# Application's data_path

* If you want to keep data in application without reset, please modify the app's data_path.

````yaml
app:
  data_path: /var/www/html/data/
````