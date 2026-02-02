## Alternative Frequencies (AF)
This function allows receivers (mainly car tuners) to automatically switch to other frequencies of the same station, ensuring optimal reception for the listeners.
<br>
<br>
When the signal becomes weak and difficult to hear, the car tuner can switch to another frequency on the network, provided that it is in the list.
<br>
This is particularly useful when driving, allowing for seamless switching between the different transmitters used by the station.
<br>
<br>
RDSExpert is able to display these frequency lists, indicating the type of method used (A or B).
<br>
The head of list ("Master" frequency) appears in a blue box as soon as it is decoded.
<br>
<br>
By default, the list is displayed as configured by the engineer. This means it may not always be in the correct order.
<br>
To automatically sort the frequencies and thus ignore the order configured by the engineer on the RDS encoder, you can click the `Frequency Sorting` button.
<br>
<br>
Method A is technically limited to 25 frequencies. Method B allows to transmit much more, in the form of multiple lists with different "master" frequencies.
<br>
The display in the decoder varies depending on the method used, for these reasons.

## Radiotext+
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

## Enhanced Other Networks (EON)
The `EON` function allows car tuners to monitor other stations, usually part of the same network as the one being listened to, in order to switch more efficiently to one of them when a traffic announcement is aired.
<br>
<br>
RDSExpert has the ability to display a list of stations present in the `EON` configuration of the station being listened to, along with their `PI` codes.
<br>
By clicking on one of the lines, you can see the `mapped frequencies` and the Method A `AF` (If this function is used).
<br>
<br>
The tool also allows you to view `Linkage` and `PTY` information, whether the `TP` and `TA` flags are enabled, and whether a `PIN` value is being transmitted.