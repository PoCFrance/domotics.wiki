# Tips

## 3D printing maintenance

**Ultimaker²**  
- If ABS does not come out of the extruder, look at the insert stepper of the filament if it has not "dug" the filament, which blocks it

**The Printing temperature of Ultimaker² / ABS**  
- extruder : 200°c Bed : 60°c

## Server maintenance

Sometimes the server crashes: in this case restart the server.
IMPORTANT: the server remains with an incorrect time to fix. Launch manually this command at every reboot

```
date ; sudo hwclock --hctosys ; date
```

This displays the date, sets the UTC date to the hardware date, reaffirms
the date. The prometheus service will then probably have crashed (due to
time inconsistency). To fix it:

```
systemctl stop prometheus1 ; systemctl stop prometheus2; systemctl stop prometheus3
```
or type `disable_printer`

delete the different folders \"data\" located in the octoprint clients
(/home/pi/printers/\.....) and relaunch the services:

```
systemctl start prometheus1; systemctl start prometheus2; systemctl start prometheus3
```
or type `enable_printer`