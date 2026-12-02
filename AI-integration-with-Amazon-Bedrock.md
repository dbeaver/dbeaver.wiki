<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
<!-- version 25.3 -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Settings](#settings)
  - [Use environment variables](#use-environment-variables)
<!-- END doctoc -->

To use Amazon Bedrock as an AI provider in DBeaver, set it up like this:

1. In DBeaver, go to **Window -> Preferences -> AI -> Model configurations**
2. Click ![](images/icons/add-button.png) and choose **Amazon Bedrock** as the engine to create a profile
3. Select **AWS Credentials** as the authorization type
4. Choose a credentials method:
    - **Access/secret keys**: In the [AWS console](https://console.aws.amazon.com/), create or use an IAM user with permission to use Bedrock. Generate an Access Key ID and Secret Access Key, and enter them in DBeaver. You can also enter an optional session token.
    - **Default credentials**: Use your default AWS credentials.
    - **AWS profile**: Choose a profile configured in your shared AWS credentials files.
    - **User name/password**: Enter your user name and password.
5. Select your **Region**
6. Choose a model from the **Model/Inference** list
7. Click **Test connection** to verify that the credentials and model work correctly
8. Apply the changes

## Settings

| Setting                               | Description                                                                                                                                                                                                                                          | default |
|---------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| **Authorization Type**                | Select **AWS Credentials** to configure AWS credentials in DBeaver, or **Integrated AWS Cloud** to use credentials from a configured [AWS Cloud](AWS-Cloud-Explorer).                                                                    |         |
| **Credentials**                       | When **AWS Credentials** is selected:<br><br>- [Access/secret keys](AWS-Credentials#access-keys), with an optional session token<br>- [Default credentials](AWS-Credentials#default-credentials)<br>- [AWS profile](AWS-Credentials#aws-profiles)<br>- **User name/password**<br><br>When **Integrated AWS Cloud** is selected, use credentials from a configured [AWS Cloud](AWS-Cloud-Explorer). |         |
| **Model/Inference**                        | Choose the AI model. Use Load model list to refresh the available models. You can also type a model name manually.                                                                                                                                                            |         |
| **Show available inferences**              | Fetches and displays the models available to your AWS account in the selected region.                                                                                                                                                                                         | false   |
| **Context size**                           | A larger number allows the AI to use more data for better answers but may slow down response time.                                                                                                                                                                            | `20000` |
| **Temperature**                            | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                                                                                            | `0.0`   |
| **Request timeout (sec)**                  | Maximum time DBeaver waits for a response from the AI engine before the request fails; available under **Advanced settings**                                                                                                                                                                               | `30`    |
| **Use environment variables** | Read supported environment variables to override saved settings; available under **Advanced settings** | Off |
| **Write AWS Bedrock queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files); available under **Advanced settings**                                                                                                                                                                                           | false   |

### Use environment variables

| Variable                           | Description                                                                                                                                              |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `AWS_ACCESS_KEY_ID`                | Access key ID; supply together with `AWS_SECRET_ACCESS_KEY`                                                                                              |
| `AWS_SECRET_ACCESS_KEY`            | Secret access key; supply together with `AWS_ACCESS_KEY_ID`                                                                                              |
| `AWS_SESSION_TOKEN`                | Optional session token for the access/secret key pair                                                                                                    |
| `AWS_PROFILE`                      | Credential profile used if either `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` is not set; saved credentials are used if this variable is also not set |
| `AWS_REGION`                       | Region override                                                                                                                                          |
| `DBEAVER_AI_BEDROCK_MODEL`         | Model name                                                                                                                                               |
| `AWS_ENDPOINT_URL_BEDROCK`         | Metadata client endpoint                                                                                                                                 |
| `AWS_ENDPOINT_URL_BEDROCK_RUNTIME` | Runtime endpoint                                                                                                                                         |
| `AWS_ENDPOINT_URL`                 | Endpoint used for either client if its service-specific endpoint variable is not set                                                                     |