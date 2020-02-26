Sector Packs form the base for the regionalised section of VATGlasses' data framework. Each sector pack contains 4 files:

* Controllers - Contains a list of all valid controller positions
* Airspace - Contains a list of all sector ownership frameworks, names, and descriptions
* Sectors - Contains a list of all sectors, with points, altitudes, required runways, and the sector display type
* Runways - Contains a list of all runways, allowing sectors to be runway-specific

Data within sector packs may reference data within other sector packs, using the format `<Pack ID>/<Item ID>`.

If the required data is within the same sector pack, referencing can be done through `<Item ID>` only.

_N.B. The example EGTT Sector Pack covers the whole of the UK (EGTT and EGPX FIRs) and was derived from the UK Sector File. It currently contains an unnecessary level of top-down ownership. This will be changed in the future._

_It is not required for London Bandbox (LON_CTR) to own the Gatwick Final (KKF - usually owned by EGKK_F_APP) sector, for example._

_Please be aware of this when contributing._