# Local Development Set Up
1. Clone the [GitHub Repo](https://github.com/xHergz/TheMakeupApp)
    - Check out the Development Branch
2. Download [XAMPP with PHP 7.2](https://www.apachefriends.org/xampp-files/7.2.14/xampp-win32-7.2.14-0-VC15-installer.exe)
    - Install to C:\xampp
3. Download [MySQL Workbench 8](https://dev.mysql.com/downloads/file/?id=484920)
    - Choose the Developer Default install
    - It might say Python 3.7 is missing, that is fine
    - Configure MySQL Server
      - Group Replication - Default (Stand Alone Server)
      - Type and Networking - Default (Development Computer)
      - Authentication Method - Use Legacy Method
      - Accounts and Roles - Set root password
      - Windows Service - Default
    - Configure MySQL Router (Leave Defaults)
    - Configure Samples and Examples (Enter root password)
4. Add Virtual Host to Apache config
    - `C:\xampp\apache\conf\httpd.conf`
    - Add this to the bottom:
```
<VirtualHost *:80>
	DocumentRoot "C:/xampp/htdocs/TheMakeupApp/public/"
	ServerName themakeupapp.localhost
	<Directory "C:/xampp/htdocs/TheMakeupApp/public/">
		Options Indexes FollowSymLinks Includes ExecCGI
		AllowOverride All
		Require all granted
	</Directory>
</VirtualHost>
```
5. Add url to local hosts file (Optional. This makes development a little easier with multiple sites)
    - Edit hosts file
    - `C:\Windows\System32\drivers\etc\hosts`
    - Add a line `127.0.0.1 themakeupapp.localhost` to the bottom
    - This just allows you to use that url instead of localhost or your IP locally
4. Run Apache
    - Open the XAMPP Control Panel
      - `C:\xampp\xampp-control.exe`
    - Start Apache
      - There might be conflicts with IIS so you might have to stop it
5. Open MySQL Work Bench as 'root' and add the themakeupapp user
    - `CREATE USER 'themakeupapp'@'%' IDENTIFIED WITH mysql_native_password BY 'Password1!';`
    - `GRANT ALL PRIVILEGES ON *.* TO 'themakeupapp'@'%' WITH GRANT OPTION;`
6. Deploy the Database
    - `../TheMakeupApp/Database/DeployDatabase.bat`
7. Run the script to deploy the config files
    - `../TheMakeupApp/Config/DeployConfigsLocally.bat`
    - Run it from an administrator level command line (Not just right click, run as admin on the bat)
8. Edit the configs
    - `C:\Program Files\HerWal\TheMakeupApp\Config`

# Test VM Set Up

# Production Set Up