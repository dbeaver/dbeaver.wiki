<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Settings](#settings)
  - [Use environment variables](#use-environment-variables)
<!-- END doctoc -->

To use Claude as an AI provider in DBeaver, configure it as follows:

1. As an administrator, sign up on the [Anthropic Console](https://console.anthropic.com/)
2. Navigate to the [Dashboard](https://console.anthropic.com/dashboard) and generate a new API key
3. In DBeaver, go to **Window -> Preferences -> AI -> Model configurations**
4. Click ![](images/icons/add-button.png) and choose **Anthropic Claude** as the engine to create a profile
5. Insert this key into the **API token** field
6. Choose the desired model
7. Click **Test connection** to verify that the key and model work correctly
8. Apply the changes

## Settings

| Setting                           | Description                                                                                                                                            | Default                         |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------|
| **API token**                     | Input your secret key from the provider platform. You can create it in the [Anthropic console](https://console.anthropic.com/dashboard).               |                                 |
| **Model**                         | Choose the AI model. Models are loaded dynamically and can be refreshed using the **Refresh models** button next to the field.                         |                                 |
| **Context window size**           | A larger number allows the AI to use more data for better answers but may slow down response time. By default, it’s set dynamically if model provides. |                                 |
| **Temperature**                   | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.     | `0.0`                           |
| **API base URL**                  | The address where requests to the AI service are sent. Change it only if you use a custom endpoint or proxy.                                           | `https://api.anthropic.com/v1/` |
| **Request timeout (sec)**         | Maximum time DBeaver waits for a response from the AI engine before the request fails; available under **Advanced settings**                  | `30`                            |
| **Use environment variables**     | Read supported environment variables to override saved settings; available under **Advanced settings**                                                 | Off                             |
| **Write AI queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files); available under **Advanced settings**                              | disabled                        |

### Use environment variables

| Variable               | Description                                                |
|------------------------|------------------------------------------------------------|
| `ANTHROPIC_API_KEY`    | API token; used even if `ANTHROPIC_AUTH_TOKEN` is also set |
| `ANTHROPIC_AUTH_TOKEN` | Alternate token used if `ANTHROPIC_API_KEY` is not set     |
| `ANTHROPIC_BASE_URL`   | API base URL                                               |
| `ANTHROPIC_MODEL`      | Model name                                                 |