# Project Wiki

## App
[Deployed Application](https://saas-439606.uc.r.appspot.com)
The application is live and ready for you to try! You can upload images to analyze them using the Google Cloud Vision API.

## Demonstration

### Screenshots
#### Before Analysis
<img width="1440" alt="Screenshot 2024-10-24 at 12 44 09 AM" src="https://github.com/user-attachments/assets/50f9b46a-aabf-4a84-a08d-847c7a533add">

#### Uploading an image
<img width="1440" alt="Screenshot 2024-10-24 at 12 44 31 AM" src="https://github.com/user-attachments/assets/3b1ae605-6332-44fe-b044-1121849efe71">

#### After Analysis
<img width="1440" alt="Screenshot 2024-10-24 at 12 44 39 AM" src="https://github.com/user-attachments/assets/bab26b8a-193a-4653-8e71-1ea7ab6ee1e2">

## Explanation
This application is built using **Node.js** and **Express**, and it integrates the **Google Cloud Vision API** for image analysis. Here’s a breakdown of how the code works:

### Key Components
1. **Dependencies**: 
   - `express`: Web framework for Node.js.
   - `multer`: Middleware for handling multipart/form-data, primarily used for file uploads.
   - `@google-cloud/storage`: Google Cloud Storage client library.
   - `@google-cloud/vision`: Google Cloud Vision API client library.

2. **File Upload**: 
   The application uses `multer` to handle file uploads. Uploaded files are temporarily stored in the server's memory.

3. **Image Analysis**: 
   When an image is uploaded, it's sent to the Google Cloud Vision API for label detection. The detected labels are then returned to the user.

4. **File Management**: 
   Uploaded files are deleted from the server after processing to conserve space.

### Deployment
The application was deployed to Google App Engine (GAE) following these steps:
1. **Set up Google Cloud SDK**: Installed and authenticated the SDK on the local machine.
2. **Create app.yaml**: Configured the application settings in the `app.yaml` file.
3. **Deploy**: Used the command `gcloud app deploy` to deploy the application to GAE.

## State of System
The application is **fully functional** and has been tested successfully. Currently, there are no known issues. Users can upload images and receive analyzed results promptly.

If you encounter any issues, please open an issue in this repository for assistance.
