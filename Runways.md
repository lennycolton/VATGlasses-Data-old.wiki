The Runways file defines all runways for the sector pack. The data is formatted as a pipe (`|`) delimited file with a `.txt` extension.

Each entry contains a single runway, along with a reference to its associated Airport (taken from the global [Airports](Airports) file.)

The format is as follows:

`ID|Airports|Runway;Comments`

1.) `ID` - Any string value. Must be unique, not required to be sorted or contiguous.

2.) `Airports` - A reference to the ID of the Airport (within the global [Airports](Airports) file.) where the runway is situated.

3.) `Runway` - The name of the Runway, as it is written in the AIP or Airport documentation. Not required to be an integer or unique.