-The user could lose their account information from a cyber attack if they decide to not save it into the cloud.
* Mitigation: Implement a secure password policy, and require MFA

-An unauthenticated user could get blocked from some client-specified services (such as changing their email or password).
* Mitigation: Make users verify that it is them requesting the change of password via MFA.

-If a user decides to save their username and password in cookies (so they won’t have to login next time), then their data is at risk of getting stolen.
* Mitigation: set up two-factor authentication (private PIN number or security questions) for logging into the account.

-Google Maps API could expose the client’s location to hackers attempting to spy on the user.
* Mitigation: disable location tracking when not using the app.

-Server maintenance could delay or disable user progress in the application.
* Mitigation: Schedule maintenance during periods of low user activity, such as late at night when the fewest users are likely to be affected.

-Users may upload sensitive or personal images that contain identifiable information or sensitive locations. 
* Mitigation: ensure end to end encryption.

-Users with malicious intent could upload tampered images to manipulate the program or get unintended information. 
* Mitigation: implement image integrity checks like a hash to detect tampering.

-Storing user uploaded images in a publicly accessible location could lead to a data breach.
* Mitigation: securing the image by encryption and or restricting access to the location for only authorized users.

-Man in the middle attacks are also a threat. For example data exchanged between the app and google maps could be intercepted and modified in transit.
* Mitigation: encrypt our data for all communications with external services.  

-The app may inadvertently store or use copyrighted images.
* Mitigation: include a terms of service and user agreement that defines the usage of uploaded images and ensures compliance with international and local data protection laws.
