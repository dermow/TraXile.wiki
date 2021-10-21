There are a few different settings which allows you to customize Traxile:

## General
_General Application Settings_

![](https://i.imgur.com/yW5cMKO.png)

| setting| description
| ----------- | ----------- |
| PoE logfile | Path to Client.txt, read only field - can be changed via Advanced -> Change logfile and reload |

## UI
_UI Customization_

![](https://i.imgur.com/W3V7ETA.png)

| setting | description
| ----------- | ----------- |
| Show grid lines in activity list | Enable or disable grid lines in the activity list |
| Show grid lines in statistics list | Enable or disable grid lines in the statistics list |

## Advanced
_Advanced actions - use with caution_

![](https://i.imgur.com/ov5yblF.png)
| setting | description
| ----------- | ----------- |
| Reset statistics DB | Set all stats to 0 | 
| Reload logfile | Reload the logfile and re-calculate statistics |
| Change logfile and reaload | Reload with a new logfile path |
| Full reset - start fresh | 'New league mode' - reset all statistics, clear history log and start a new database. Highly recommendet to do a backup before |
| Roll client.txt | Simply rename and flush the Client.txt if it gets too big, all stats are preserved |

## Calculation Options
_Modify runtime calculation. This does not affect how your logfile is parsed. It also does not affect the activity history. It affects the numbers in dashboards like average times, total times and so on._

![](https://i.imgur.com/5gqDonp.png)
| setting | description
| ----------- | ----------- |
| Time cap for Maps | maximum time for maps to use in calculations. Used to filter out idle times. |
| Time cap for Labs| maximum time for labyrinth runs to use in calculations. Used to filter out idle times. |
| Time cap for Heists| maximum time for heists to use in calculations. Used to filter out idle times. |

## Backup / Restore

![](https://i.imgur.com/HnN9H3I.png)

You can create and restore backups in this section. Use it before rolling your logfile to a new league for example.
