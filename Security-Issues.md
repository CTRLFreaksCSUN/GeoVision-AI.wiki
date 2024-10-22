## Security Concerns
The user could lose their account information from a cyber attack if they decide to not save it into the cloud.
* Mitigation: Implement a secure password policy, and require MFA

An unauthenticated user could get blocked from some client-specified services (such as changing their email or password).
* Mitigation: Make users verify that it is them requesting the change of password via MFA.

If a user decides to save their username and password in cookies (so they won’t have to login next time), then their data is at risk of getting stolen.
* Mitigation: set up two-factor authentication (private PIN number or security questions) for logging into the account.

Server maintenance could delay or disable user progress in the application.
* Mitigation: Schedule maintenance during periods of low user activity, such as late at night when the fewest users are likely to be affected.

Users with malicious intent could upload tampered images to manipulate the program or get unintended information.
* Mitigation: Implement image integrity checks like a hash to detect tampering.

The app may inadvertently store or use copyrighted images.
*Mitigation: include a terms of service and user agreement that defines the usage of uploaded images and ensures compliance with international and local data protection laws.

## How to Protect Sensitive Information that is Stored
Storing user uploaded images in a publicly accessible location could lead to a data breach.
* Mitigation: securing the image by encryption and or restricting access to the location for only authorized users.

Google Maps API could expose the client’s location to hackers attempting to spy on the user.
* Mitigation: disable location tracking when not using the app.

Users may upload sensitive or personal images that contain identifiable information or sensitive locations. 
* Mitigation: ensure end to end encryption.

## Possible Attack Vectors
DoS attacks
* Mitigation: Use a rate-limiting mechanism (like an API gateway or load balancer) to limit the number of requests a single client (IP or user) can send per minute/hour.

Session hijacking
* Implement idle session timeouts (e.g., 15-30 minutes of inactivity) to log users out after a period of inactivity. After session expiration, force the user to re-authenticate to gain access again.

Spyware (keyloggers, stalkerware, etc..)
* Ensure that only authorized users or services can access sensitive parts of your application, such as files, user data, or network resources.

Doxxing
* Only collect the minimum amount of personal data necessary for the app to function as well as encrypt sensitive data both at rest and in transit.

Man-in-the-middle attacks
* Mitigation: encrypt our data for all communications with external services. 