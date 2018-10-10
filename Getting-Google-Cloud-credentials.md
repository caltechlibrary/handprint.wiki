To enable the use of the Google OCR API, first you must create the necessary credentials in [Google Cloud Platform (GCP)](https://cloud.google.com/docs/overview/#projects).  There is an summary of this process in the Google documentation under the section on [Athenticating an End User](https://cloud.google.com/docs/authentication/end-user); what follows below is a walk through with screenshots for better clarity.

## 1.  Create a project in Google GCP

Visit the [Google resources management page]().  Click the _"Create project"_ link near the top:

<p align="center">
<img  width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-cloud-platform.png">
</p>

In the short form that comes up (which should look similar to the image below), give the project a name; for the _"Location"_, leaving the default of `"No organization"` seems to work fine.

<p align="center">
<img width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-cloud-new-project.png">
</p>

## 2. Create API credentials

After the project is created, you will see a Dashboard page similar to the one shown in this screen excerpt.  Look for the _"APIS & Services"_ option in the left-hand column.  Select the "Credentials" subitem under the "APIs & Services" item.

<p align="center">
<img width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-api-credentials-menu.png">
</p>

## 3. Fill out the OAuth consent screen info

The credentials screen will have 3 sections listed across the top: "Credentials", "OAuth consent screen", and "Domain verification".  Click on "OAuth consent screen".  Fill out the "application name" with something meaningful for you, and leave the rest as-is.  Look for the **Save** button near the bottom and click it.

<p align="center">
<img width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-oauth-consent-info.png">
</p>

