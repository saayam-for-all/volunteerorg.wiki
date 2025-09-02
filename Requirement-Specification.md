# Volunteering Org Service

The Volunteer Org Service has two main responsibilities:

 1. Gathering data on various charity organizations from third-party APIs like Charity Navigator, Charity Watch, and GuideStar.

 2. Fetching emergency contact information.

# API endpoints:
This service exposes the following API endpoints:

 1. GET /volunteerorg/ping -> This is a health check endpoint that returns a 200 OK response if the service is up and running.

 2. GET /volunteerorg/{requestId} -> This endpoint fetches charity data from third-party APIs and returns it in a JSON format.

 An endpoint to fetch emergency contact information is also required.

# Stakeholders:
Volunteers can fetch charity organization data and emergency contact information by clicking the 'Volunteer Organizations' and 'Emergency Contact' buttons.

# Fetching RequestData
The service fetches request data from the PostgreSQL database using a request ID. The request data contains topics, location, language, etc. The service then uses this data to fetch charity data from third-party APIs.
Currently, the service can fetch charity data from the Charity Navigator API. Support for fetching data from other organizations will be added as well.
Similarly, the fetched RequestData will be used to fetch the emergency contact information.

# Tech stack:
Java 17
Spring Boot
Maven
Docker