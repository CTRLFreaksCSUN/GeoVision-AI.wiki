# Design
## Views
![homepage](https://github.com/user-attachments/assets/9d8b6f73-ec3e-4e54-85fd-cda86372a436)

User loads program and app login page is displayed.

![register](https://github.com/user-attachments/assets/a6284b7c-0c9a-4db7-a166-c02190ff88ee)

If user does not currently own an account, they are taken to register page to create new account.

![imageupload](https://github.com/user-attachments/assets/80e623e8-8d05-4555-96cf-b8d157c8498b)

User is logged in and is able to use app features, such as: uploading/dragging and dropping an image file.

![settings](https://github.com/user-attachments/assets/5333ac73-d6db-4388-a831-87d6b8a2be40)

User has the option to modify settings for the most desirable results or to change their account information.

![results](https://github.com/user-attachments/assets/72489215-12fe-4265-a7d8-991752b7909f)

Results are shown above based on the image file processed.

## Desktop Application Architecture diagram

![GeoVision_AppArch](https://github.com/user-attachments/assets/b7ffd56e-4e73-4595-adb3-d692fb5771be)
## UML diagrams
## Design patterns

# Languages/Frameworks/Libraries/Services/APIs:
## Technology Stack:
* Frontend: Flutter
* Backend: Python (OpenCV, Azure AI Vision integration)
* Database: SQLite/JSON for local storage. Cloud DB
* AI Processing: OpenCV, Azure AI Vision API
* Mapping Service: Google Maps API (via Flutter web or external browser)
* Package Manager: pip (for Python dependencies)
### 1. User Interface Layer (UI)
* Technology: Flutter (Desktop Support), TTkBootstrap for integration with Python components
* Purpose: The Flutter framework will provide a modern, cross-platform UI with a consistent look and feel across devices.


Main Features:
* File Upload Search Bar: Allows users to upload an image of a building, artifact, or landscape. Users will also be able to drag and drop file into search bar
* Settings Menu: Users can choose between Map View or Street View to visualize the identified location as well as edit account information.
* Search Button: Initiates the process of analyzing the image and searching for the location.
* Result Display Widget: Shows the identified place's name (city, country, etc.) and includes a view in google maps of where the image is located.
* Interactive Map Button: Redirects the user to Google Maps based on the identification result.
### 2. Image Processing Layer
* Technology: OpenCV, Azure AI Vision API
* Purpose: Image processing and object detection.


Preprocessing (OpenCV):
* Image resizing, grayscale conversion, and noise reduction for optimal analysis.
* Object Detection: Detect landmarks or objects using feature extraction algorithms (e.g., SIFT, ORB).


Azure AI Vision API:
* Object Recognition: Use Azure AI Vision's cloud capabilities for advanced object recognition and to retrieve related metadata.
* Fallback: If no match is found locally, it queries Azure's cloud services.
### 3. Internal Database
* Technology: SQLite (integrated with Flutter via SQLite package) or JSON
* Purpose: Stores local image data and associated metadata (such as location).


Structure:
* Image Storage: Images stored in a hashed format with quick access.
* Metadata: Stores information such as the object name, associated location, and map coordinates.
* Feature Matching Algorithm: Uses descriptors from OpenCV to match the image features locally before querying the cloud.
### 4. AI Image Matching Logic
* Technology: OpenCV, Azure AI Vision API
* Purpose: AI-based image matching algorithm.


Steps:
1. Preprocessing: OpenCV is used to preprocess and extract features from the uploaded image.
2. Feature Matching: Local database search using feature descriptors to match images and metadata.
3. Azure Vision Fallback: If no match is found locally, the Azure AI Vision API will handle the recognition using its cloud database.
4. Result Verification: The matching result is verified and location data (e.g., country, city, landmark) is returned.
### 5. External APIs Layer
* Technology: Google Maps API
* Purpose: Displays the identified location in Google Maps.


Map or Street View Integration:
* Based on user selection, the app will generate a URL with either Map View or Street View coordinates.
* Geocoding API: Converts the identified location (latitude, longitude) to a format Google Maps can use.


Flutter Webview Plugin: For users to open a browser or embedded web view for Google Maps interaction.
### 6. Workflow
1. Create an Account: User will sign up providing first and last name, email, and create a password. 
2. Image Input: The user uploads an image through the Flutter UI.
3. Image Processing: OpenCV performs preprocessing and object detection. Azure AI Vision API is called for external recognition if needed.
4. Database Search: Local image features are matched with those in the internal SQLite database. AI search
5. Location Identification: Upon matching, the app displays the place's name and information in the Flutter UI.
6. Maps Display: The user chooses between Map View or Street View in Google Maps. Flutter launches the appropriate view via the Google Maps API.
7. User Interaction: Users can explore the identified location via Google Maps.


# Need to add security compliance
# Package Manager


pip (v24.2):
* Use pip to install necessary libraries like OpenCV, Azure SDK, and Google Maps Python Client.


# Task Assignments
* Jessica Babos: Project Manager, Editor, Tester, Analyst, Application Developer. ShowResults, LogOut
* Andrew Hua: Application Developer, Tester, Analyst. CreateAccount
* Kenneth Riles: Backend developer, Researcher, Tester. UpdateAccountInfo
* Shadi Zgheib: Backend, ML/AI developer, Tester. Search, InsertImage
* Zachary Mclaughlin: Full Stack Developer, Framework Tester. ForgotPassword, ResumeSearch
# Needed Methods
* CreateAccount
* ForgotPassword
* LogOut
* UpdateAccountInfo
* Search
* InsertImage
* ShowResults
* ResumeSearch

