# Run project on the HDD or SSD disk

Please clone the project to HDD or SSD disk. Don't put it on memory card, RAM disk, network directory.

# autocrlf
Please execute following command in your terminal (CMD命令提示字元 or Power Shell):
````
git config --global core.autocrlf input
````

Read this article for further information: https://blog.opasschang.com/confusing-git-autocrlf/

# Skip SSL cert

````
git config --global http.sslverify false
````

# Port blocked

``ERROR: for data  Cannot start service data: Ports are not available: listen tcp 0.0.0.0:8002: bind: An attempt was made to access a socket in a way forbidden by its access permissions.``

Use **Administrator permission** to open **Power Shell** and execute following commands:

````dos
net stop winnat
net start winnat
````

Read this article for more information: 
- https://blog.darkthread.net/blog/clear-reserved-tcp-port-ranges/
- https://stackoverflow.com/a/66198584/6645399

# Disable Acrobat extension

![image](https://user-images.githubusercontent.com/2345913/173855073-9db34576-1882-42ee-ac15-ac509464af84.png)

If you got problem when using console, please disable the Acrobat Chrome extension.

# Error response from daemon: i/o timeout

Please exclude Docker related software in your anti-virus software exclusion setting:

- C:\Program Files\Docker\Docker\resources
> - com.docker.localhost-forwarder.exe
> - com.docker.wsl-distro-proxy.exe
> - vpnkit.exe
> - vpnkit-bridge.exe

Or to exclude Docker in Windows Security by following instruction:

1. Open "Window Security"
2. Open "App & Browser control"
3. Click "Exploit protection settings" at the bottom
4. Switch to "Program settings" tab
5. Locate "C:\WINDOWS\System32\vmcompute.exe" in the list and expand it
6. Click "Edit"
7. Scroll down to "Code flow guard (CFG)" and uncheck "Override system settings"
8. Delete all files from C:\Users<name>\AppData\Roaming\Docker
9. Start vmcompute from powershell "net start vmcompute"

![image](https://user-images.githubusercontent.com/2345913/173302946-88dc3843-9d25-4b31-aab2-34e2cfbeec91.png)

Read the answer for more information: https://stackoverflow.com/a/68483748