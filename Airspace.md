The Airspace file defines all sector ownership structures for the sector pack. The data is formatted as a pipe (`|`) delimited file with a `.txt` extension.

Each entry contains several sectors, with a single order of ownership. This allows for one controller to own multiple sectors, even at the smallest split. This is to allow the vertical constraints of the airspace to vary, with the altitude constraints for a single sector being constant throughout.

The format is as follows:

`ID|Sectors|Owner 1|Owner 2|...|Final Owner|Name|Description;Comments`

1.) `ID` - Any string value. Must be unique, not required to be sorted or contiguous.

2.) `Sectors` - A comma-delimited section, containing a list of sector IDs. These may reference the current pack, or another pack, through the format `<Pack ID>/<Sector ID>`.

_The following is a valid entry:_

_`|351,352,353,ABC/47,ABC/48,XYZ/143|`, where:_

_* 351, 352, and 353 are sectors in the current pack._

_* ABC/47 and ABC/48 are sectors 47 and 48 in the ABC pack._

_* XYZ/143 is sector 143 in the XYZ pack._

3.) `Owners` - The Owners section is pipe-delimited, allowing an Airspace entry to have a variable length, above the minimum 5 sections. Each Owner entry is comma-delimited.

_The format is as follows:_

_`|ID,Approach Boolean,Minimum Altitude,Maximum Altitude|`_

_1.) `ID` - This may reference the current pack, or another pack, through the format `<Pack ID>/<Controller ID>`._

_2.) `Approach Boolean` - The Airspace will be displayed as an approach unit when owned by this Controller if this value is set to `1`. Any other value (`0` is preferred) will result in the Airspace being displayed as an en-route unit._

_3.) `Minimum Altitude` - To be used for modifying the sector altitudes on a position-specific basis only. May be left blank. This field allows for long-range FSS stations (Eurocontrol, ASIA_FSS, etc.) to have a minimum altitude._

_4.) `Maximum Altitude` - To be used for modifying the sector altitudes on a position-specific basis only. May be left blank. This field is reserved to allow for future stations to have a maximum altitude._

_The following is a valid entry:_

`|EUROCONTROL/4,0,24500,|`, where:

_* EUROCONTROL/4 is Controller 4 in the EUROCONTROL pack._

_* The position should not be shown as an approach unit._

_* The minimum altitude has been modified to FL245._

_* There is no maximum altitude._

4.) `Name` - The name to be displayed for the position. Should be short, for identification purposes only. Duplicates permitted.

_Examples:_

_* `London Information`._

_* `London Brecon`._

5.) `Description` - May be left blank. A more in-depth description of the position or special instructions to network users.

_Examples:_

_* `Information service for traffic outside of controlled airspace only`._

_* `Combination of real-world London sectors 5 and 8`._