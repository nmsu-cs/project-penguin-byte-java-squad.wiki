### Hardware / External Software
This application uses Maven to download external libraries, so opening the project folder in an IDE that has Maven functionality (like IntelliJ) is recommended.
For the development of this application, we hosted our database on a private server that we could access through one of the included libraries. The database needs to be hosted on a server that the device running the programs has access to, and in local instances it is recommended that a mySQL server hosts the database. **We are attempting to include a small sample of the database that can be downloaded and implemented into a local database so functionality may be hosted on a local device.**

### Security
Our database is not open to public access, so any external use of this software will not access any recipes unless altercations that would extend this code to a different server were made.

### Performance
A complicated search (multiple filters applies at once with a unique title) can at most  take up to 5 seconds to present results. 

### Usability
**finish upon ingredient list and updated ui merge**

## Reliability
Given reasonable recipe requests our application can reliably provide recipes and their instructions, as well as a link to the external public source it was harvested from. All recipes are open access and use with attribution, which is fulfilled.