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

## 4. Get the client credentials

After clicking **Save** on the previous page, the next screen will show the current credentials.  It should have one key (or more, if this is not the first one you've created).  

<p align="center">
<img width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-api-create-credentials-button.png">
</p>

Under the 3 sections listed across the top, there is a blue button titled **Create credentials**.  Click it, and in the pop-up menu that is shown, select "OAuth client ID".

<p align="center">
<img width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-oauth-create-client-id.png">
</p>

Next, there will be a screen with a bunch of radio boxes on it:

<p align="center">
<img width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-create-oauth-client-id.png">
</p>

Select "Other", fill in the name field that is presented upon selected "Other" (you can use any name, such as "Handprint client"), and click the **Create** button at the bottom.

## 5. Download the credentials JSON file

After clicking **Create** on the previous screen, there will be a pop-up dialog that summarizes the OAuth client id that was just created. Click **OK** on this screen to get to the next page.  This will look like one of the previous screen, but now there will be a new entry, for "OAuth 2.0 client IDs".  Look to the far right of the ID you just created, and find the download button &ndash; it looks like a downward-pointing arrow.  Click the arrow, and it will download a `.json` file.

<p align="center">
<img width="600px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-download-json.png">
</p>

## 6. Rename the JSON file

Rename the JSON file to `google_credentials.json` and move that file into the credentials directory used by Handprint. As described in the [README file](https://github.com/caltechlibrary/handprint), by default, Handprint looks for credentials in a directory named `creds` within the directory where Handprint is installed, but you can use another directory if you run `handprint` with the `-c` option.