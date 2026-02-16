![example-rdsexpert-classicfm-rsz](https://github.com/user-attachments/assets/1417c316-6f09-4b6c-b0a2-2bb2abbb3eba)
## RDS indicators
| Indicator | Description |
| --- | --- |
| `TP` | `Traffic Program` <br> <br> When this flag is enabled, it generally means that the station may broadcast traffic information. <br> In reality, this flag is often enabled by default and primarily prevent car tuners to skip the station on automatic scan search. <br> <br> Therefore, it is frequently used by stations whose primary purpose is not to broadcast traffic information. Some receivers tend to ignore stations that do not transmit this flag. |
| `TA` | `Traffic Announcement` <br> <br> This flag is used when a radio station is currently broadcasting traffic information. <br> It should not be confused with `TP`. <br> <br> When this flag is enabled along with `TP`, car tuners configured for "Traffic Announcement" will automatically switch to that station. The `TA` flag has no specific effect when `TP` is not active. |
| `Music` | This flag indicates that the station is likely to broadcast music programs. <br> If this flag is not active, it means that the M/S flag is configurated in "Speech" mode. |
| `PI` | `Program Identification` <br> <br> Essential 4-character code for the receivers to identify the station and distinguish it from the others. <br> It is usually assigned by radio authorities to prevent multiple stations from using the same code, which would cause many problems for the listeners. <br> <br> By placing the mouse cursor over this field, the user can bring up a PI Code to Callsign converter (Designed exclusively for USA), if the PI is valid for such a conversion. <br> <br> When the PI field turns red, it means the decoded code is part of the factory PI codes database. Place your mouse over the value for details. |
| `PS` | `Program Service` <br> <br> Displays the station name, with a 8 characters limit. It can be dynamic (Multiple text sequences transmitted gradually). |
| `BER` | `Bit Error Rate` <br> <br> Calculates the error rate of the station's RDS decoding. <br> The closer this level is to 0%, the better the decoding is. <br> <br> The indicator is green when decoding is excellent or relatively good. <br> Orange when decoding becomes average or difficult. <br> Red when decoding becomes poor or very poor. |
| `RT A` <br> `RT B` | This function shows the two lines used by the `Radiotext` function, which is generally used to display the radio station's slogan, the title of the song which is currently aired, or other information about the station that may be useful to the listeners. <br> It is limited to 64 characters per line. <br> <br> In addition to displaying text, RDSExpert is able to show the "invisible" codes that allow the Radiotext decoding to be interrupted before it reaches 64 characters (Example: <0D>). |
| `PTY` | `Program Type` <br> <br> Indicates the type of program broadcast by the station. (For example: Pop Music / Rock Music / Easy Listening / Oldies Music / News / …) <br> <br> Both RDS and RBDS values are displayed, separated by a vertical line. <br> The value on the left is in RDS format, and the value on the right is in RBDS format. |
| `PTYN` | Has the same function as `PTY`, with the sole difference that it is fully customizable. <br> This means that an engineer can specify the text/value of his choice (limited to 8 characters) via group 10A. |
| `Long PS` | Has the same function as `PS`, but in a much extended range. This allows to display the name of a station which is longer than 8 characters (maximum 32 characters), via group 15A. <br> <br> This function is generally very rarely used. |
| `ECC` | `Extended Country Code` <br> <br> A two-character code identifying the country from which the station broadcasts (Example: E1 for France). <br> Place your mouse cursor over the `ECC` box to find out which country the code is assigned to. <br> <br> This function is rarely used. |
| `LIC` | `Language Identification Code` <br> <br> A two-character code identifying the language in which the station broadcasts its programs (Example: 0F for French). <br> Place your mouse cursor over the `LIC` box to find out which language the code is assigned to. <br> <br> This function is rarely used. |
| `Local CT (Clock Time)` | Displays the date and time according to the time zone of the country from which the station is broadcasting. <br> <br> This function, transmitted via band 4A (generally every 60 seconds, at the beginning of each minute), automatically updates the clocks on listeners' car tuners. |
| `UTC CT (Clock Time)` | Serves the same purpose as Local CT, with the only difference being that the values ​​transmitted are in UTC (Coordinated Universal Time) format. |
| `EWS` | `Emergency Warning System` <br> <br> This function provides alerts in the case of emergencies or disasters to special receivers. <br> The decoder is only able to recognize if EWS is carried by the station through an indicator sent on group 1A. Alerts cannot be displayed. <br> <br> If EWS is sent through 1A, this box lights up and the 2-character ID is displayed. |
| `PIN` | `Program Identification Number` <br> <br> This function provides an easy and automatic identification of a program currently being broadcast. <br> The decoder display shows the date and time the program began broadcasting, which some receivers can use for alarm clock functions or automatic recording scheduling. <br> <br> This function is very rarely used today, compared to more than 20 years ago. |

## RDS flags

| Flag | Description |
| --- | --- |
| `Stereo` | Indicates whether the radio is in Stereo or Mono via the RDS. <br> Note: A radio that does not have this flag enabled is not necessarily in Mono. |
| `Artificial Head` | This flag is considered as obsolete by the RDS Forum nowadays. |
| `Compressed` | Indicates that the sound is compressed during processing. <br> This flag is considered as obsolete by the RDS Forum nowadays. |
| `Dynamic PTY` | Indicates that the PTY value is subject to change depending on the aired program. |

## Service indicators

| Indicator | Description |
| --- | --- |
| `ODA` | `Open Data Application` <br> <br> When the indicator is on, it means that an Open Data Application has been detected on Group 3A. <br> Place your mouse cursor over the indicator to find out the application type and the group used for transmission. |
| `RT+` | `Radiotext+` <br> <br> When the indicator is on, it means that the station sends Radiotext+ tags. <br> These tags allow Radiotext elements to be displayed separately under a specific label on compatible receivers. <br> Most stations use this feature to clearly separate the artist name from the song title. <br> <br> Go to the Radiotext+ section further down in the interface to see which tags are being sent and their content. |
| `EON` | `Enhanced Other Networks` <br> <br> When the indicator is on, it means an EON list is being sent. <br> EON lists typically contain the PI codes, PS codes, and frequencies of other stations operated by a same broadcast group. <br> <br> Go to the EON section further down in the interface for details about this list. |
| `TMC` | `Traffic Message Channel` <br> <br> When the indicator is on, it means that the station sends traffic information on Group 8A. <br> This data is used to indicate nearby traffic events and their locations on GPS-compatible car tuners. <br> <br> Go to the TMC section further down in the interface to analyze the content being sent. |

## Clickable buttons

| Button | Function |
| --- | --- |
| `Reset Data` | Allows you to manually force a reset of the RDS data being displayed on the screen. |
| `Underscores OFF` | The state of this button changes when clicked: <br> <br> `Progressive underscores on RT`: The Radiotext is displayed progressively with a base of underscores. <br> This makes it easy to identify the position of the real-time RT decoding. <br> <br> `Underscores on PS & RT`: Allows spaces to be clearly displayed as underscores, both on the PS and Radiotext. <br> <br> `Underscores on PS only`: Allows spaces to be clearly displayed as underscores on the PS only. <br> This makes it easier to identify the PS disposal. <br> <br> `Underscores on RT only`: Allows spaces to be clearly displayed as underscores on the Radiotext only.