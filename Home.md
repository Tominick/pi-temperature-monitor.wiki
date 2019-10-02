Welcome to the pi-temperature-monitor wiki!

This page is under construction.

### Hardware Wiring
Have a look [here](https://github.com/dotnet/iot/tree/master/src/devices/Dhtxx/samples)

### Running at Boot
* **WebMonitor** follow [this guide](https://thomaslevesque.com/2018/04/17/hosting-an-asp-net-core-2-application-on-a-raspberry-pi/) 
* **TempReader** easiest way is to use `crontab -e`

```
# Edit this file to introduce tasks to be run by cron.
#
# ....
#
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
#
# For more information see the manual pages of crontab(5) and cron(8)
#
# m h  dom mon dow   command
*/2 * * * * /home/pi/publishTempReader/TempReader Dht22 4
``` 
