For uppgrade 2.3 you nead to run update.php from browser or cli.

For all features to work you nead to add these lines to crontab using crontab -e

@reboot sleep 60 && screen  -d -m bash -c  'cd /var/www/svx/ ; watch -n 1  php logdeamon.php;'
@reboot sleep 60 && screen  -d -m bash -c  'cd /var/www/svx/ ; watch -n 20  php station_heartbeat.php;'

/var/www/svx/ is your installation folder 




