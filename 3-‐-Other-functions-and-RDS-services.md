## Alternative Frequencies (AF)
<b>This section allows you to view the AF list(s) sent by the station you are listening to.</b>
<br>
<br>
The AF function allows receivers (mainly car tuners) to automatically switch to other frequencies of the same station, ensuring optimal reception for the listeners.
<br>
<br>
When the signal becomes weak and difficult to hear, the car tuner can switch to another frequency on the network, provided that it is in the list.
<br>
This is particularly useful when driving, allowing for seamless switching between the different transmitters used by the station.
<br>
<br>
RDSExpert is able to display these frequency lists, indicating the type of method used (A or B), but also the number of expected frequencies (the number sent at the beginning of the list), and the number of decoded frequencies. This allows the user to know if all the frequencies in the AF list have been decoded.
<br>
<br>
The head of list ("Master" frequency) appears in a blue box as soon as it is decoded.
<br>
<br>
By default, the list is displayed as configured by the broadcaster. This means it may not always be in the correct order.
<br>
To automatically sort the frequencies and thus ignore the order configured by the engineer on the RDS encoder, you can click the `Frequency Sorting` button.
<br>
<br>
Method A is technically limited to 25 frequencies. Method B allows to transmit much more, in the form of multiple lists with different "master" frequencies.
<br>
The display in the decoder varies depending on the method used, for these reasons.
<br>
<br>
RDSExpert can display LW and MW frequencies, if they are present in the Method A list of the decoded RDS.
<br>
In this case, these frequencies are displayed in purple boxes.
<br>
<br>
For Method B lists, frequencies with a regional program indicator are displayed with the mention "[REG]".

---

In the following example, showing a Method A list, all expected frequencies were successfully decoded:
<br>
<br>
<img width="1386" alt="af1" src="https://github.com/user-attachments/assets/a3dd6d43-a3d2-4fbc-ac74-c54f169a17f1" />
<br>
<br>
Here, we have a Method B list with the "regional program" indicator on all frequencies:
<br>
<br>
<img width="1387" alt="af2" src="https://github.com/user-attachments/assets/f3c58748-b417-42f5-a849-4049ad5e0c72" />

## Enhanced Other Networks (EON)
<b>This section allows you to view the EON list sent by the station you are listening to, if this function is enabled, with its complete content.</b>
<br>
<br>
The `EON` function allows car tuners to monitor other stations, usually part of the same network as the one being listened to, in order to switch more efficiently to one of them when a traffic announcement is aired.
<br>
<br>
RDSExpert has the ability to display a list of stations present in the `EON` configuration of the station being listened to, along with their `PI` codes.
<br>
By clicking on one of the lines, you can see the `mapped frequencies` and the Method A `AF` (If this function is used).
<br>
<br>
The tool also allows you to view `Linkage` and `PTY` information, whether the `TP` and `TA` flags are enabled, and whether a `PIN` value is being transmitted.
<br>
<br>
The number of stations found in the EON list is indicated at the top of the section. Underscores on the PS fields represent spaces.
<br>
<br>
<img width="1377" alt="eon-list" src="https://github.com/user-attachments/assets/251af81b-425a-47c1-b126-267d56c350d2" />

## Groups Monitor
<b>The `Groups Monitor` section allows you to view the live transmission activity of the different RDS groups.</b>
<br>
<br>
Click `Start` to begin scrolling through the different groups, along with percentage statistics that show whether a group is transmitted more frequently than others.
<br>
The percentage is accompanied by the number of packets per group, which can be easily compared to the total number of decoded packets.
<br>
<br>
You can easily find out what a group is for by placing your mouse cursor over it. A tooltip will appear with a description.
<br>
<br>
If an `ODA` application is detected on group 3A, a message appears at the top of the `Groups Monitor` window with the service ID, its 4-character code, and the group to which this data is being sent.
<br>
RDSExpert has an official database of approximatively 70 different codes, allowing it to recognize different `ODA` applications based on the code sent by group 3A. The tool can also display the code of an application that is not recognized (If it is not present in the database).
<br>
<br>
Slow Labelling Codes (SLC) are also displayed if sent on group 1A.
<br>
<br>
<img width="1377" alt="group-analyzer-1" src="https://github.com/user-attachments/assets/33e97655-625e-4b73-9524-e76f3696c514" />

---

Clicking the `Show Groups Content` button allows you to view the content transmitted on a particular group in binary and ASCII formats.
<br>
Select the group you wish to monitor from the list, you should see the rows scroll by. Only one group can be monitored at a time.
<br>
<br>
If you wish to save time, you can also directly click on a group in the "Group Distribution Statistics" section to be redirected to the monitoring panel for that group.
<br>
<br>
![grp-monitor-content-viewer](https://github.com/user-attachments/assets/d07c8b4a-87cf-4243-9051-1192ca9c1e13)
<br>
<br>
Clicking the `Show Hex Values` button displays the values ​​transmitted for up to four groups simultaneously, in hexadecimal format. To change the monitored group in each column, simply click on the header group and replace it with the desired group.
<br>
You can pause, reset, or stop the display at any time.
<br>
<br>
![groups-monitor-3](https://github.com/user-attachments/assets/4a411edf-5349-4b0a-a25c-2c5a4be3a9a6)

---

By clicking the button next to "Group Distribution Statistics", you can access a representation of the group distribution in the form of graphs (Pie chart and bar charts).
<br>
This allows you to clearly visualize how the groups are sent, which ones are favored, and which ones are not.
<br>
<br>
<img width="1271" alt="grp-distrib-1" src="https://github.com/user-attachments/assets/58dc53ad-01d2-4364-9ddb-2bdda33a49e8" />
<br>
<br>
By placing your mouse cursor over one of the decoded groups, you will be able to see its distribution percentage.
<br>
<br>
<img width="1265" alt="grp-distrib-2" src="https://github.com/user-attachments/assets/1ebc64d8-9230-4443-8449-970c8d59be30" />
<br>
<br>
<img width="1262" alt="grp-distrib-3" src="https://github.com/user-attachments/assets/2f5b4803-4978-48cd-ae03-c4909b73eafb" />

---

Here are some examples of groups commonly sent over RDS:
| Group | Utility / Function |
| --- | --- |
| 0A | This is the most common group: It transmits the `PI` code, `PS`, `PTY`, `TP`/`TA`/`MS` flags and the `AF` list. |
| 1A | Sends `ECC` (Extended Country Code) and `LIC` (Language Indication Code) information, which allows identification of the country from which the station broadcasts as well as the language in which its programs are broadcast. <br> It is also used to send `PIN` values. |
| 2A | Transmits `Radiotext`: Often used to display a slogan or the title of the song being aired by the station, as well as useful information for the listeners. |
| 3A | Sends the list of the `ODA` applications being used: Allows the receiver to identify which ODA applications are used by the station (The most common examples are `Radiotext+` and `TMC`), if the station uses any. |
| 4A | Clock Time (`CT`) : Transmits the date and time in order to synchronize the receivers clock, most often car tuners. This group is generally transmitted every 60 seconds, at the beginning of each minute. |
| 10A | `PTYN`: Equivalent to `PTY`, but in a completely customized way as previously indicated in this documentation. |
| 14A | `EON (Enhanced Other Networks)`: See the indications mentioned above in this documentation. |
| 15A | `Long PS`: Allows a longer PS to be displayed, up to 32 characters, than the standard sent on group 0A which only permits 8 characters. |

Groups 5A, 6A, 7A, 8A, 9A, 11A, 12A and 13A are free and generally used to transmit information related to Open Data Applications (`ODA`).
<br>
<br>
Less frequently, and depending on the station, these same groups may have a "B" variant (0B and 2B, for example).

## Radiotext+
<b>This section displays Radiotext+ tags detected on an RDS station and their contents</b>
<br>
<br>
The `Radiotext+` function enhances interactivity by displaying information sent on the Radiotext (`RT A` and `RT B`) separately.
<br>
<br>
For example, if a station displays the name of song it currently airs, Radiotext+ can retrieve the artist and song titles and display them separately.
<br>
This improves the display of this information on certain compatible car tuners.
<br>
<br>
This function is not limited to this type of information: 63 different tags exist (For example, "Website/URL" or "SMS: Studio").
<br>
All of these tags can be recognized by RDSExpert thanks to an integrated database, which displays the tag type, its content, and its identification number (From 1 to 63).
<br>
<br>
RDSExpert has a cache function for Radiotext+, meaning that the decoder memorizes all tags and their content and can display them even when they are not currently transmitted.
<br>
This is a handy way to ensure you don't miss a single one. In this case, the tag type is accompanied by the `CACHED` indicator, which disappears again as soon as the tag is transmitted again.
<br>
<br>
The `Radiotext+` section also includes a real-time display of the `Item Running` and `Item Toggle` bits usage.
<br>
If these bits are being sent, the display lights up green.
<br>
<br>
![rtplus](https://github.com/user-attachments/assets/73080fcd-a064-4897-af50-fb07f1f4373a)

## Traffic Message Channel (TMC)
<b>This section allows you to decode and analyze the TMC data sent, if the station you are listening to offers this service.</b>
<br>
<br>
Note: This decoder was implemented on a purely experimental basis.
<br>
<br>
If the `TMC` service is available on the radio station being listened to, the `SERVICE DETECTED` indicator will light up. You can begin decoding the data by clicking the `START` button.
<br>
<br>
Although this technology is becoming increasingly deprecated and is being phased out in Europe, some countries still use it.
<br>
For example, as of December 10, 2025: The United Kingdom still sends this type of data through the Classic FM network, and Germany also sends this information on the ARD network stations.
<br>
<br>
The information displayed on the screen consists of the various traffic information events sent through the `TMC` service, with details if available (e.g. Road closures, congestion, accident, etc.). About 1500 types of events can be recognized and decoded.
<br>
To preserve the web browsers performance, the display limit of unique messages/events is set to 500.
<br>
<br>
The decoder includes an update counter that increases each time a message is sent for the same event.
<br>
<br>
A raw location code is also displayed. It is not possible to know precisely where the event is located, as this would require access to a `TMC` database maintained by important companies, which is generally not freely available to the public.
<br>
<br>
The `TMC` decoder displays details about each event, such as `CC` and `LTN` codes, the type of `emergency`, the `nature` of the alert, its `duration`, etc.
<br>
<br>
![tmc](https://github.com/user-attachments/assets/3d4b1217-18fa-4316-a097-6d36d9f2702f)