# Volunteering Org Service

The Volunteer Org Service has two main responsibilities:

 1. Gathering data on various charity organizations from the Aurora - PostgreSQL Database(pre-populated by the Data ML Team).

 2. Fetching emergency contact information.

# API endpoints:
This service exposes the following API endpoints:

 1. GET /volunteerorg/ping -> This is a health check endpoint that returns a 200 OK response if the service is up and running.

 2. GET /volunteerorg/{requestId} -> This endpoint fetches charity data from the Aurora - PostgreSQL Database and returns it in a JSON format.

 3. GET /volunteerorg/{requestId}/emergency-contact -> Fetches the emergency contact information relevant to the given requestID.

# Stakeholders:
Volunteers can:
Fetch charity organization data by clicking the Volunteer Organizations button.
Fetch emergency contact information by clicking the Emergency Contact button.

# Fetching RequestData
The service retrieves RequestData from the Aurora PostgreSQL database based on the provided requestId.
Each RequestData record typically contains parameters such as topics, location, language, and other filters.

Charity organization data:
RequestData parameters are used to query Aurora for matching charity organizations. This data is pre-populated by the Data ML Team, who collect and enrich it from trusted third-party APIs like Charity Navigator, Charity Watch, and GuideStar.

Emergency contact information:
The same RequestData parameters are reused to fetch emergency contact details from Aurora. The results are tailored to the request’s context (e.g., location or language).

# Tech stack:
Java 17
Spring Boot
Maven
Docker