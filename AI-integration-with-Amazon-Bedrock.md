<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- version 25.3 -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Engine settings](#engine-settings)
<!-- END doctoc -->

To use Amazon Bedrock as an AI provider in DBeaver, set it up like this:

1. As an administrator, open the [AWS console](https://console.aws.amazon.com/) and go to IAM (Identity and Access Management)
2. Create or use an IAM user/account that has permissions to use Bedrock, and generate an Access Key ID and Secret Access Key for this user
3. In DBeaver, go to **Window -> Preferences -> AI -> Engines**
4. Click **+** and choose **Amazon Bedrock** as the engine to create a profile
5. Enter the **Access key** and **Secret key**
6. Select your **Region**
7. Choose a model from the **Model/Inference** list
8. Click **Test connection** to verify that the key and model work correctly
9. Apply the changes

## Engine settings

| Setting                                    | Description                                                                                                                                                                                                               | default |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| **Credentials**                            | Select how to authenticate with AWS:<br><br>- [Access/secret keys](AWS-Credentials#access-keys)<br>- [AWS profile](AWS-Credentials#aws-profiles)<br>- [Default credentials](AWS-Credentials#default-credentials) |         |
| **Model/Inference**                        | Choose the AI model. Use Load model list to refresh the available models. You can also type a model name manually.                                                                                                        |         |
| **Show available inferences**              | Fetches and displays the models available to your AWS account in the selected region.                                                                                                                                     | false   |
| **Context size**                           | A larger number allows the AI to use more data for better answers but may slow down response time.                                                                                                                        | `20000` |
| **Temperature**                            | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                                        | `0.0`   |
| **Request timeout (sec)**                  | Maximum time DBeaver waits for a response from the AI engine before the request fails.                                                                                                                           | `30`    |
| **Write AWS Bedrock queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files).                                                                                                                                       | false   |