## Purpose
This repository exists to facilitate the flow of events from one source to another. Therefore, knowledge of community gatherings will be more accessible and not bound to any single platform.

## Supported Scrapers
- ICal
- Google Calendar
- Static JSON

## Docker Instructions
1. Build the appropriate group kernels, put them within a group package file, and the create a submission file for the runner. Follow the instructions here on how to create these files. | [Wiki](https://github.com/AvocadoMoon/Events/wiki)
2. Set RUNNER_SUBMISSION_JSON_PATH as the URL which references your submission file
3. Set the appropriate users you want the container to run as.
4. Set the credentials for the publications user.
5. If using Google calendar scraper, follow Google Calendar instructions
6. Run docker container and watch your publication source be filled with events :)




### Using the Google Calendar Scraper
1. Create a [Google project](https://developers.google.com/focus/cloud-development) with an application that has the capability to read calendars.
2. Create an Oauth flow for the application, and download the Oauth JSON token. | [Tutorial](https://youtu.be/tgO_ADSvY1I?si=Ppx4-naJ3BqFv0kg)
3. Copy the python script in tools directory named "generate_jwt.py" and place it in the same directory as your Oauth token. Execute the script and take the token.json file it produces, and place it within volume mount of your docker container.
4. Whenever token.json expires, the engine will notify you through slack and it's logs that you need to regenerate a new token, and it proceeds to sleep for a single day.

# How the Scraper Works
![How the scraper works](https://github.com/Ezequiel-Valencia/EventScraper/blob/main/Diagram.png)
