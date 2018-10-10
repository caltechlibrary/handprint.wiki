To enable the use of the Google OCR API, first you must create the necessary credentials in [Google Cloud Platform (GCP)](https://cloud.google.com/docs/overview/#projects).  There is an summary of this process in the Google documentation under the section on [Creating a service account](https://cloud.google.com/docs/authentication/getting-started); what follows below is a walk through with screenshots for better clarity.

## 1.  Create a project in Google GCP

Visit the [Google GCP page for creating service accounts](https://console.cloud.google.com/apis/credentials/serviceaccountkey).  Click the project pull-down menu in the top blue bar, located in-between the name "Google Cloud Platform" and search field &ndash; look for the small white down arrow in the screenshot below:

<p align="center">
<img  width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-gcp-create-service-account-key.png">
</p>

This will generate a pop-up dialog in which you can select an existing project or create a new one.  It's probably best to create a new project, so click the "New project" link in the upper right of the pop-up:

<p align="center">
<img  width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-select-project.png">
</p>

In the page that is presented next, give the project a name that makes sense for your needs, and leave the rest of the fields as they are. Click the **Create** button at the bottom.

<p align="center">
<img  width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-gcp-new-project.png">
</p>


## 2. Create a service account key

The next page should look something like this:

<p align="center">
<img  width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-gcp-create-service-account-key.png">
</p>

Click on the "Select..." button and select "New service account", which should be the only option in the pop-up menu anyway.  Give this new service account a name in the "Service account name" field, and then under "Role", click the "Select a role" button and pick "Project"&nbsp;**>**&nbsp;"Owner" as the role.  Finally, click the **Create** button at the bottom.

<p align="center">
<img  width="500px" src="https://github.com/caltechlibrary/handprint/raw/master/.graphics/google-gcp-role.png">
</p>


## 3. Rename the JSON file

The previous step should have resulted in a JSON file being downloaded to your computer.  Rename the JSON file to `google_credentials.json` and move that file into the credentials directory used by Handprint. As described in the [README file](https://github.com/caltechlibrary/handprint), by default, Handprint looks for credentials in a directory named `creds` within the directory where Handprint is installed, but you can use another directory if you run `handprint` with the `-c` option.

