## Legal concerns
(Inappropriate Images) Users could upload/leak pornographic/scandalous images online.
* Solution: Use real-time image scanning to analyze uploaded content before it's accepted. If inappropriate content is detected, the upload is rejected immediately, and the user receives an error message.

(Data Protection/Privacy Laws) If the program collects or processes images of individuals, buildings, or other personal data, it could fall under regulations like the General Data Protection Regulation (GDPR) or California Consumer Privacy Act (CCPA).
* Solution: Comply with data protection laws by implementing data anonymization techniques (ex. blurring faces, license plates, addresses), obtaining explicit consent from users before processing personal data, and allowing users to request the deletion of their data. Provide a clear privacy policy that outlines data usage, retention, and user rights. 

(Liability for Incorrect Information) If the program misidentifies a location or provides incorrect information(e.g., directing users to dangerous locations), the developers could be held legally liable for any harm caused.
* Solution: Provide a disclaimer that makes it clear that the program may not always provide accurate results and that users should verify information independently. Limit liability through well drafted terms of service and disclaimers.

(Sensitive Locations) The identification of certain locations, such as military bases or government installations, can pose national security risks.
* Solution: Implement restrictions to avoid identifying and showing sensitive or restricted locations. Regularly update the database to exclude high security or classified areas. 


## Third-party software
* Microsoft Azure
* MongoDB
* Flutter
## Intellectual property constraints
* For testing and applying resources from Azure and MongoDB third-party libraries, it comes with a price.
* The Azure API charges $0.000016 per GB-s at execution time (after the free trial period has passed).
* MongoDB has two options: The first is $0.08 per hour and the max storage is 10GB with 2GB of ram. The second option is $0.10 per 1M reads. 
* The max storage for this plan is 1TB with auto scaling ram. 