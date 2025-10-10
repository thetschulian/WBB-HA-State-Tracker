# WBB-HA-State-Tracker
Tracks down your HomeAssistant States of your Heatpump

The CSV exported from your HomeAssistant should look like this

```bash
entity_id,state,last_changed
sensor.betriebsanzeige,unavailable,2024-10-30T03:45:46.993Z
sensor.betriebsanzeige,undefiniert,2024-10-30T05:00:58.611Z
sensor.betriebsanzeige,Heizbetrieb,2024-10-30T03:48:58.038Z
sensor.betriebsanzeige,Standzeit,2024-10-30T04:12:58.519Z
sensor.betriebsanzeige,Warmwasserbetrieb,2024-10-30T05:03:58.597Z
sensor.betriebsanzeige,Oelrueckfuehrung,2024-10-30T05:21:59.553Z
```
The Integration on HomeAssistant I used for the weishaupt wbb :
> https://github.com/OStrama/weishaupt_modbus

You can easy test the WBB-Tracker 

> [Test it here](https://wbb-ha-state-tracker.pages.dev/)

*Changes made in this Repo will be autopushed to the Cloudflare Page above.

