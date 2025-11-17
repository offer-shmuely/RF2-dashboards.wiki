### Rotorflight Dashboards LUA scripts for EdgeTx 2.11

Note: The work is still work in progress, and probably will always be 😉, 
<br>
I still hope others will find it as useful as I do

![image](https://github.com/user-attachments/assets/7a98c153-4e23-4344-b4e4-c2acba6d116c)
---
# [rf2_dashboard](https://github.com/offer-shmuely/rf2-touch-suite-edgeTx/wiki/widget-%E2%80%90-rf2_dashboard)
widget present to the pilot:
* most needed info in big fonts & graphics
* important RF2 telemetry (with automatic warning color if needed) 
* important elrs telemetry (with automatic warning color if needed)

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

## Widget rf2_name
A widget to display the name arriving from the rotorflight controller

usually used in a single-TX-model that control many Heli's

* display the name of the heli that currently connected (not the name of the TX model)
* the name come from the ```<craft-name>``` that defined in the configurator
* when another heli connected the name automatically change 

## Widget rf2_image
A widget to display the image of the connected Heli

usually used in a single-TX-model that control many Heli's

* display the image of the heli based on it's name
* the image should exist on ```/IMAGES/<craft-name>.png```
* when another heli connected the image automatically change
* it is NOT the image of the model as selected in the model-settings

## Widget rf2_capacity
A widget to display the battery capacity left for flying

It based on the information received from the rotorflight controller

## Installation
1. Download the latest release from this repository
1. Copy the SCRIPTS folder to the root of your radio's SD card
1. Copy the WIDGETS folder to the root of your radio's SD card
1. Restart your radio or reload the scripts
1. Add the widgets to your screen layout through the EdgeTX/OpenTX widget configuration

## Requirements
* Rotorflight 2.2.x and above
* edgeTx 2.11.x
* color touch screen 480x272 resolution (RadioMaster TX16s, Frsky X10s or similar)
* ELRS protocol (preffered)
* ACCST (D16)
* 

## License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## Credits

- Developed for the Rotorflight community
- Compatible with EdgeTX operating systems
- ELRS custom telemetry integration

## Support

For issues, questions, or contributions, please visit the [GitHub repository](https://github.com/offer-shmuely/RF2-dashboards).

## Disclaimer

This software is provided "as is" without warranty of any kind. Always ensure your aircraft is safe to fly and follow all local regulations.

