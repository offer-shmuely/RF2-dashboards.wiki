### Rotorflight Dashboards LUA scripts for EdgeTx 2.11

Note: The work is still work in progress, and probably will always be 😉, 
<br>
I still hope others will find it as useful as I do

![image](https://github.com/user-attachments/assets/7a98c153-4e23-4344-b4e4-c2acba6d116c)

# [rf2_dashboard](https://github.com/offer-shmuely/rf2-touch-suite-edgeTx/wiki/widget-%E2%80%90-rf2_dashboard)
widget present to the pilot:
* most needed info in big fonts & graphics
* important RF2 telemetry (with automatic warning color if needed) 
* important elrs telemetry (with automatic warning color if needed)
* name arriving from the rotorflight controller (usually used in a single-TX-model that control many Heli's)
* display the name of the heli that currently connected (not the name of the TX model)
* the name come from the ```<craft-name>``` that defined in the configurator
* when another heli connected the name automatically change 
* image based on the craft_name arriving from flight controller 


# Features 
I am continuing to update my rotorflight dashboard
it now have reserved capacity & post flight summary page 



* post-flight summary dashboard with flight statistics (automatically switch to summary after landing)
* reserve capacity setting (0-40%) for touse of you who prefer to tfly to 0%
* track min/max for telemetry sensors, to display on post flight dashbord 

[>>installation<<](https://github.com/offer-shmuely/RF2-dashboards/wiki/Installation)
---


### Style 1

<img width="488" height="283" alt="image" src="https://github.com/user-attachments/assets/e64ba49f-81d0-454a-ad93-c7a7bf33ffdf" />
<br>

### Style 2

<img width="490" height="285" alt="image" src="https://github.com/user-attachments/assets/db48e464-5c2c-479f-8128-add91d624189" />


# [rf2_server](https://github.com/offer-shmuely/rf2-touch-suite-edgeTx/wiki/widget-rf2_server)

### background communication widget

![image](https://github.com/user-attachments/assets/89f7057b-8385-4e39-acff-27de3c8cd1c5)

* a must have background widget (that serve all other widget)
* it do all the communication to the FC
* it should be installed on the topbar
* it replace the original rf2bkg script
* it replace the (old) original rf2tlm script 
* new technology that detect elrs custom telemetry at correct order is already built-in (so no special procedure is needed for sensor discovery)

---


## Requirements
* Rotorflight 2.2.x and above
* edgeTx 2.11.x
* RadioMaster TX16s, TX15s, Frsky X10s (color touch screen) 
* ELRS protocol (preferred)
* ACCST (D16) (will need some manual adjustments)
* 


## Support

For issues, questions, or contributions, please visit the [GitHub repository](https://github.com/offer-shmuely/RF2-dashboards).

## Disclaimer

This software is provided "as is" without warranty of any kind. Always ensure your aircraft is safe to fly and follow all local regulations.

