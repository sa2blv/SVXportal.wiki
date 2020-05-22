For uppgrade 2.3 you nead to run update.php from bronser or cli.
if you are doing a fresh instalation use install.php inetsad from bronser.

For all features to work you nead to add these lines to crontab using crontab -e

@reboot sleep 60 && screen  -d -m bash -c  'cd /var/www/svx/ ; watch -n 1  php logdeamon.php;'
@reboot sleep 60 && screen  -d -m bash -c  'cd /var/www/svx/ ; watch -n 20  php station_heartbeat.php;'

/var/www/svx/ is your installation folder 

check that all languge is installed on ubuntu / debian distros

* sudo apt-get install gettext
* sudo locale-gen uk_UA
* sudo locale-gen sv_SE
* sudo locale-gen nb_NO
* sudo locale-gen it_IT
* sudo locale-gen tr_TR.UTF-8


When your done with the installation 
login to admin.php with **username **svxportal and **password ** svxportal  change this!

your done!







