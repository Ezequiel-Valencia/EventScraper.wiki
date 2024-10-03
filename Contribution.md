# How to Contribute
The best way to contribute would be:

- Add more sources to scrape from
- Add more platforms that can be published to
- Review the issues, and tackle on of their problems

Prior to contributing to the codebase please read about the paradigms and DTO's used to create a cohesive and flexible engine. 

## Internal DTO's

- Group Event Kernel
   - Representation of each groups core information regarding their calendars. From this one object all events from this group can be derived.

- Scraper Type
   - Used to differentiate which scrapper grabbed an event in the database.

- Events To Upload From Calendar ID
   - Somewhat self explanatory. An object that contains the events retrieved from a single calendar affiliated with a group, ready to be published to the other source. Usually contained within a list because each group can have multiple calendars. 

## Paradigms

- Scraper/Publisher
   - The generic structure of this code base. There is a scraper which grabs the events, and then there are the publishers which take scraped events, and then publish them on their personal platform.

- Cache DB
   - The database used when executing this scraper serves the purpose of keeping the scraper idempotent. That being, if you run the scraper multiple times in sequence it will only publish events that have not already been published to that platform.


## Misc.

- Group Kernel Source
   - Group kernels are constructed from information in remote JSON files. These remote JSON files are stored in a separate repository. Please read the wiki on that repository to learn more about creating your own Group Kernel JSON file.



 

