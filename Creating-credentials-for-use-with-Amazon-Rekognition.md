The process explained in the [Amazon documentation](https://docs.aws.amazon.com/rekognition/latest/dg/getting-started.html) requires getting an AWS account and an IAM user, then enabling an access key.  The AWS account is typically created by a designated organizational administrator.  Once you have an account, here is a summary of enabling API access.

## 1. Create an access key

1. Sign in to the AWS Management Console and open the IAM console at https://console.aws.amazon.com/iam/.
2. In the navigation pane, choose **Users**.
3. Choose the name of the user you created in Create an IAM User.
4. Choose the **Security credentials** tab.
5. Choose **Create access key**. Then choose **Download .csv file** to save the access key ID and secret access key to a CSV file on your computer. Store the file in a secure location. You will not have access to the secret access key again after this dialog box closes. After you have downloaded the CSV file, click the **Close** button.