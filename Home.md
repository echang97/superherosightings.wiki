Welcome to the wiki!

# Assumptions
* Last 10 Sightings should be sorted by date, then id
* Location coords will be represented by two decimal values: latitude and longitude
* Location and Superpower are independent entities
* Heroes, Sighting, and Organization are dependent on one or more entities
* Deletion confirmation will be handled by an extra page or JavaScript

# Implemented
* CRUD (Create, Read, Update, Delete) operations were successfully implemented for all DTOs
* Filtering the Sightings given a date
* Displaying which Organizations a Hero belongs to
* Displaying which Locations a Hero has been sighted
* Displaying Heroes in a Sighting
* Displaying Heroes in a Organization
* Displaying the Last 10 Sightings sorted by Date then SightingId with a link to the details of each
* Google Maps displaying the latest Sighting with a pin given coordinates

# Limitations
* Adding the pictures for each hero would take some additional time
    * Would have to add another field inside of the Hero table with the directory or image itself
    * Requires a way to upload and store pictures (AND ONLY PICTURES)
        * Require deduplication of file names
    * Add a `img src` to the Thymeleaf for each loop
* My limited expertise with JavaScript and the Google Maps API meant that I couldn't get Google Maps to display multiple pins
    * The loop meant to add multiple pins seems to only care about the first element in the array.
* Validating dates would be possible in JS. Again, limited JS knowledge
    * Validating everything through Spring would also take additional time to implement
* When visiting Hero Details, it displays the locations but not the sighting it's referencing
* ~Does not delete an Organization or Sighting when it no longer has Heroes~ Resolved 10/29/2021
* I'm not very good at designing nice looking websites