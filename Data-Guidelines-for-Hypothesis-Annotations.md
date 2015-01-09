# Controlled Vocabulary

# Stable Identifiers

## URIs

### Primary Source Texts
All references to primary source texts available in Perseus should use the CTS-enabled CITATION URI from the Stable Identifiers section in the Perseus text display 

![perseus text stable identifiers](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/designs/screenshots/timeline1.png)
### Perseus Artifacts

### Perseus Artifacts
References to Artifacts from the Perseus Art and Archaeology collection should use the Permalink for the artifact in the “Web Page” column of the row of the timeline spreadsheet. This link can be found at the top left of the artifact description page in Perseus.  Right click on the link to copy the actual url.

![perseus artifact uris](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/designs/screenshots/timeline2.png)

### Places

All references to places in the ancient world should use the Pleaides URIs. 

#### Pleaides URIs
These can be found near the middle of the main page for a Pleiades place:
![Pleaides canonical uris](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/designs/screenshots/timeline3.png)

#### Pleiades Coordinates
For timelines, you may need the latitude and longitude coordinates. It’s best to use the geoJSON format for this.  You can find this for Pleiades places by clicking on the DARE or DARMC location links that appear to the right of the map:

![DARE link](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/designs/screenshots/timeline4.png)

When you click on this link, you will see the coordinates represented under a field entitled “Geometry and Coordinates” as in the example below. E.g. in this example `{ "type": "Point", "coordinates": [ 23.317799, 38.319076 ] }`  Make sure to copy the {} and [] exactly as appears on the page.


![GeoJSON](https://raw.githubusercontent.com/PerseusDL/perseids_docs/master/designs/screenshots/timeline5.png)

TODO add screenshot

## Non-URIs

### Dates
Format of dates for “Start” and “End” data columns:
BCE Dates should be formatted as -YYY BCE
e.g. -700 BCE
AD Dates should be formatted as YYYY AD
e.g. 0001 AD