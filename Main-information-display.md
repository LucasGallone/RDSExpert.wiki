| Function | Description |
| --- | --- |
| `TP` | `Traffic Program` <br> <br> When this flag is enabled, it generally means that the station may broadcast traffic information. <br> In reality, this flag is often enabled by default and primarily prevent car tuners to skip the station on automatic scan search. <br> <br> Therefore, it is frequently used by stations whose primary purpose is not to broadcast traffic information. Some receivers tend to ignore stations that do not transmit this flag. |
| `TA` | `Traffic Announcement` <br> <br> This flag is used when a radio station is currently broadcasting traffic information. <br> It should not be confused with `TP`. <br> <br> When this flag is enabled along with `TP`, car tuners configured for "Traffic Announcement" will automatically switch to that station. The `TA` flag has no specific effect when `TP` is not active. |
| `Music` | This flag indicates that the station is likely to broadcast music programs. <br> If this flag is not active, it means that the M/S flag is configurated in "Speech" mode. |
| `PI` | `Program Identification` <br> <br> Essential 4-character code for the receivers to identify the station and distinguish it from the others. <br> It is usually assigned by radio authorities to prevent multiple stations from using the same code, which would cause many problems for the listeners. |
| `PS` | `Program Service` <br> <br> Displays the station name, with a 8 characters limit. It can be dynamic (Multiple text sequences transmitted gradually). |
| `BER` | `Bit Error Rate` <br> <br> Calculates the error rate of the station's RDS decoding. <br> The closer this level is to 0%, the better the decoding is. <br> <br> The indicator is green when decoding is excellent or relatively good. <br> Orange when decoding becomes average or difficult. <br> Red when decoding becomes poor or very poor. |
| `RT A` <br> `RT B` | This function shows the two lines used by the `Radiotext` function, which is generally used to display the radio station's slogan, the title of the song which is currently aired, or other information about the station that may be useful to the listeners. <br> It is limited to 64 characters per line. <br> <br> In addition to displaying text, RDSExpert is able to show the "invisible" codes that allow the Radiotext decoding to be interrupted before it reaches 64 characters (Example: <0D>). |
| `PTY` | `Program Type` <br> <br> Indicates the type of program broadcast by the station. (For example: Pop Music / Rock Music / Easy Listening / Oldies Music / News / …) <br> <br> Both RDS and RBDS values are displayed, separated by a vertical line. <br> The value on the left is in RDS format, and the value on the right is in RBDS format. |
| `PTYN` | Has the same function as `PTY`, with the sole difference that it is fully customizable. <br> This means that an engineer can specify the text/value of his choice (limited to 8 characters) via group 10A. |
| `Long PS` | Has the same function as `PS`, but in a much extended range. This allows to display the name of a station which is longer than 8 characters (maximum 32 characters), via group 15A. <br> <br> This function is generally very rarely used. |
| `ECC` | `Extended Country Code` <br> <br> A two-character code identifying the country from which the station broadcasts (Example: E1 for France). <br> Place your mouse cursor over the `ECC` box to find out which country the code is assigned to. <br> <br> This function is rarely used. |
| `LIC` | `Language Identification Code` <br> <br> A two-character code identifying the language in which the station broadcasts its programs (Example: 0F for French). <br> Place your mouse cursor over the `LIC` box to find out which language the code is assigned to. <br> <br> This function is rarely used. |
| `Local CT (Clock Time)` | Displays the date and time according to the time zone of the country from which the station is broadcasting. <br> This function, transmitted via band 4A (generally every 60 seconds, at the beginning of each minute), automatically updates the clocks on listeners' car tuners. |
| `UTC CT (Clock Time)` | Serves the same purpose as Local CT, with the only difference being that the values ​​transmitted are in UTC (Coordinated Universal Time) format. |
| `PIN` | `Program Identification Number` <br> <br> This function provides an easy and automatic identification of a program currently being broadcast. <br> The decoder display shows the date and time the program began broadcasting, which some receivers can use for alarm clock functions or automatic recording scheduling. <br> <br> This function is very rarely used today, compared to more than 20 years ago. |

In addition to this, there are four flags at the bottom of the main box: `Stereo`, `Artificial Head`, `Compressed`, and `Dynamic PTY`.
<br>
<br>
The first indicates whether the broadcast program is in stereo, and the last indicates whether the PTY is likely to vary depending on the station's programming.
<br>
The other two have questionable usefulness nowadays and are even tending to disappear from some recent RDS encoders.
<br>
<br>
There are also four flags above the `ECC` and `LIC` fields: `ODA` / `RT+` / `EON` / `TMC`.
<br>
<br>
If the `ODA` flag (Open Data Applications) is active, it means that a secondary application is being used. To learn more, place your mouse cursor over the flag, and information about the service will appear along with the group on which it is transmitted. The integrated `ODA` database of RDSExpert allows the identification of about 70 different codes.
<br>
<br>
The `RT+` flag indicates that the station is using the Radiotext+ function. You can view the transmitted information using the dedicated decoder located below.
<br>
The same applies to the `EON` (Enhanced Other Networks) and `TMC` (Traffic Message Channel) flags, which allow for the transmission of precise traffic informtion, including event locations, to compatible car tuners.
<br>
<br>
Finally, the `Reset Data` button allows you to reset all the data displayed by the decoder, and the `Underscores` button allows you to replace spaces with underscores for easier viewing. You can choose to display them on the PS (Programmable Speaker) or Radiotext only, or on both simultaneously.