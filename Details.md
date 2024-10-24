# Project Wiki

## App
[Deployed Application](https://saas-439606.uc.r.appspot.com)  
The application is live and ready for you to try! You can upload images to analyze them using the Google Cloud Vision API.

## Demonstration
### Screenshots
#### Before Analysis
![Before Analysis Screenshot](https://drive.google.com/file/d/1oPB4lM2kXYVvf7DOzx2aDld6VRrQRxy3/view?usp=sharing)

#### After Analysis
![After Analysis Screenshot](link-to-your-after-screenshot.png)

*Note: Replace the links with actual URLs to your screenshots.*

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
