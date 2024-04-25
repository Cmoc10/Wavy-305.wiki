Our backend is stored in google firebase, we have a real time database, cloud functions, and authentication.

## Database Schema
``````````````{``````````````
  ``````````````"$schema": "http://json-schema.org/draft-07/schema#",``````````````
  ``````````````"type": "object",``````````````
  ``````````````"properties": {``````````````
    ``````````````"beaches": {``````````````
      ``````````````"type": "object",``````````````
      ``````````````"additionalProperties": {``````````````
        ``````````````"type": "object",``````````````
        ``````````````"properties": {``````````````
          ``````````````"Description": {"type": "string"},``````````````
          ``````````````"Image": {"type": "string"},``````````````
          ``````````````"Location": {"type": "string"},``````````````
          ``````````````"Name": {"type": "string"}``````````````
        ``````````````},``````````````
        ``````````````"required": ["Description", "Image", "Location", "Name"]``````````````
      ``````````````}``````````````
    ``````````````},``````````````
    ``````````````"reports": {``````````````
      ``````````````"type": "object",``````````````
      ``````````````"additionalProperties": {``````````````
        ``````````````"type": "object",``````````````
        ``````````````"properties": {``````````````
          ``````````````"BeachID": {"type": "string"},``````````````
          ``````````````"ReportDescription": {"type": "string"},``````````````
          ``````````````"ReportType": {"type": "string"},``````````````
          ``````````````"UserID": {"type": "string"}``````````````
        ``````````````},``````````````
        ``````````````"required": ["BeachID", "ReportDescription", "ReportType", "UserID"]``````````````
      ``````````````}``````````````
    ``````````````},``````````````
    ``````````````"users": {``````````````
      ``````````````"type": "object",``````````````
      ``````````````"additionalProperties": {``````````````
        ``````````````"type": "object",``````````````
        ``````````````"properties": {``````````````
          ``````````````"Email": {"type": "string"},``````````````
          ``````````````"Name": {"type": "string"}``````````````
        ``````````````},``````````````
        ``````````````"required": ["Email", "Name"]``````````````
      ``````````````}``````````````
    ``````````````}``````````````
  ``````````````},``````````````
  ``````````````"required": ["beaches", "reports", "users"]``````````````
``````````````}``````````````
## Cloud Functions

### convertKelvinToFahrenheit
This cloud function converts the Kelvin number we get forum our weather API into a more user friendly Fahrenheit number
![code for KTF](https://github.com/Cmoc10/Wavy-305/blob/main/docs/Screenshot_convertKelvinToFahrenheit.png)
### processGlobalChat
Deletes any message that is older than an hour old to keep our app updated. We do this through google cloud scheduler.
![processGlobalChat](https://github.com/Cmoc10/Wavy-305/blob/main/docs/Screenshot_processGlobalChat.png)