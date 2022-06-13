# autocrlf
Please execute following command in your terminal (CMD命令提示字元 or Power Shell):
````
git config --global core.autocrlf input
````

Read this article for further information: https://blog.opasschang.com/confusing-git-autocrlf/

# winnat 

Use **Administrator permission** to open **Power Shell** and execute following commands:

````dos
net stop winnat
net start winnat
````

Read this article for more information: 
- https://blog.darkthread.net/blog/clear-reserved-tcp-port-ranges/
- https://stackoverflow.com/a/66198584/6645399

# Error response from daemon: i/o timeout

Please exclude Docker related software in your anti-virus software exclusion setting:

- C:\Program Files\Docker\Docker\resources
> - com.docker.localhost-forwarder.exe
> - com.docker.wsl-distro-proxy.exe
> - vpnkit.exe
> - vpnkit-bridge.exe