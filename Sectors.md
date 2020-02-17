The Sectors file defines Sectors (the lowest level of airspace division) for the sector pack. The data is formatted as a pipe (`|`) delimited file with a `.txt` extension. The format is as follows:

`ID|Minimum Altitude|Maximum Altitude|Runways|Type|Type-Specific Values;Comments`

1.) `ID` - Any string value. Must be unique, not required to be sorted or contiguous.

2.) `Minimum Altitude` - The lower boundary of the sector, in integer feet. May be left blank if the sector floor is the surface.

3.) `Maximum Altitude` - The upper boundary of the sector, in integer feet. May be left blank if the sector has no ceiling.

4.) `Runways` - A comma-delimited section, containing a list of Runway IDs. These may reference the current pack, or another pack, through the format `<Pack ID>/<Runway ID>`. In order for the sector to be displayed, at least one of the referenced runways must be set as active by the user.

5.) `Type` - Sets the type of sector recorded.

_* `0` Defines a Polygon Sector_

_* `1` Defines a Circular Sector`_

_Any other values will cause the sector to be ignored._

6.) `Type-Specific Values`

6.0.) `Polygon Sector` - The end of the line consists of a pipe-delimited section, containing the decimal degree coordinates of the corners of the sector. Each coordinate is a comma-delimited list, containing two values, a latitude and longitude.

_Example:_

_* 54.4672219444444,-6.10361055555556|54.8371386111111,-5.66093388888889|54.7461388888889,-5.43359138888889|54.3371388888889,-5.77817888888889|54.4672219444444,-6.10361055555556_

6.1.) `Circular Sector` - The end of the line consists of two pipe-delimited entried.

_The format is as follows:_

_`Centre|Radius`_

_1.) `Centre` - A comma-delimited list, recording the centre of the Circular Sector. It contains two values, a latitude and longitude, recorded in decimal degrees._

_2.) `Radius` - The radius of the Circular Sector, recorded as a decimal value in nautical miles._