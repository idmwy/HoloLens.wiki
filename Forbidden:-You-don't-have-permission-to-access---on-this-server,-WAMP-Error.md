WAMP Server 3 has a different method

In version 3 and > of WAMP Server there is a Virtual Hosts predefined for localhost so don't amend the httpd.conf file at all, leave it as you found it.

Using the menus, edit the httpd-vhosts.conf file.
![](https://github.com/idmwy/HoloLens/blob/master/Images/Capture.PNG)

It should look like this :

    # Virtual Hosts
    #
    <VirtualHost *:80>
      ServerName localhost
      ServerAlias localhost
      DocumentRoot "${INSTALL_DIR}/www"
      <Directory "${INSTALL_DIR}/www/">
        Options +Indexes +Includes +FollowSymLinks +MultiViews
        AllowOverride All
        Require **local**
      </Directory>
    </VirtualHost>

Amend it to

    # Virtual Hosts
    #
    <VirtualHost *:80>
      ServerName localhost
      ServerAlias localhost
      DocumentRoot "${INSTALL_DIR}/www"
      <Directory "${INSTALL_DIR}/www/">
        Options +Indexes +Includes +FollowSymLinks +MultiViews
        AllowOverride All
        Require **all granted**
      </Directory>
    </VirtualHost>

**Don't forget to restart All Services of Wamp or Apache after making this change**