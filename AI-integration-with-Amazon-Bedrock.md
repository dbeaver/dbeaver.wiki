<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- version 25.3 -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Engine settings](#engine-settings)
<!-- END doctoc -->

To use Amazon Bedrock as an AI provider in DBeaver, set it up like this:

1. In DBeaver, go to **Window -> Preferences -> AI -> Model configurations**
2. Click **+** and choose **Amazon Bedrock** as the engine to create a profile
3. Select **AWS Credentials** as the authorization type
4. Choose a credentials method:
    - **Access/secret keys**: In the [AWS console](https://console.aws.amazon.com/), create or use an IAM user with permission to use Bedrock. Generate an Access Key ID and Secret Access Key, and enter them in DBeaver.
    - **AWS profile**: Choose a profile configured in your shared AWS credentials files.
5. Select your **Region**
6. Choose a model from the **Model/Inference** list
7. Click **Test connection** to verify that the credentials and model work correctly
8. Apply the changes

## Engine settings

| Setting                               | Description                                                                                                                                                                                                                                          | default |
|---------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| **Authorization Type**                | Select **AWS Credentials** to configure AWS credentials in DBeaver, or **Integrated AWS Cloud** to use credentials from a configured [AWS Cloud](AWS-Cloud-Explorer).                                                                    |         |
| **Credentials**                       | When **AWS Credentials** is selected:<br><br>- [Access/secret keys](AWS-Credentials#access-keys)<br>- [AWS profile](AWS-Credentials#aws-profiles)<br>- [Default credentials](AWS-Credentials#default-credentials)<br><br>When **Integrated AWS Cloud** is selected, use credentials from a configured [AWS Cloud](AWS-Cloud-Explorer). |         |
| **Model/Inference**                        | Choose the AI model. Use Load model list to refresh the available models. You can also type a model name manually.                                                                                                                                                            |         |
| **Show available inferences**              | Fetches and displays the models available to your AWS account in the selected region.                                                                                                                                                                                         | false   |
| **Context size**                           | A larger number allows the AI to use more data for better answers but may slow down response time.                                                                                                                                                                            | `20000` |
| **Temperature**                            | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                                                                                            | `0.0`   |
| **Request timeout (sec)**                  | Maximum time DBeaver waits for a response from the AI engine before the request fails.                                                                                                                                                                               | `30`    |
| **Write AWS Bedrock queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files).                                                                                                                                                                                           | false   |