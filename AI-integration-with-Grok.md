<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Settings](#settings)
  - [Use environment variables](#use-environment-variables)
<!-- END doctoc -->

> Grok supports two login methods: an API token or an xAI account subscription.

To use Grok as an AI provider in DBeaver, configure it as follows:

1. Sign up on the [xAI Console](https://console.x.ai/).
2. Open the [API keys page](https://console.x.ai/team/default/api-keys) and generate a new API key.
3. In DBeaver, go to **Window -> Preferences -> AI -> Model configurations**.
4. Click ![](images/icons/add-button.png) and choose **Grok/xAI** as the engine to create a profile.
5. Select a login method:
    - **API token**: Insert the API key into the **API token** field.
    - **xAI account**: Sign in to your xAI account.
6. Choose the model.
7. Click **Test connection** to verify that the key and model work correctly.
8. Apply the changes.

## Settings

| Setting                           | Description                                                                                                                                                                                                | Default  |
|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| **API token**                     | Input your secret key from the [xAI Console](https://console.x.ai/team/default/api-keys).                                                                                                                  |          |
| **Model**                         | Choose the AI model. Models are loaded dynamically and can be refreshed using the **Refresh models** button next to the field. You can also type a model name manually.                                    |          |
| **Context window size**           | A larger number allows the AI to use more data for better answers but may slow down response time. By default, the size is set dynamically based on the selected model when this information is available. |          |
| **Temperature**                   | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse). Higher temperature can lead to less predictable results.                                                                        | `0.0`    |
| **Request timeout (sec)**         | Maximum time DBeaver waits for a response from the AI engine before the request fails; available under **Advanced settings**                                                                      | `30`     |
| **Use environment variables**     | Read supported environment variables to override saved settings; available under **Advanced settings**                                                                                                     | Off      |
| **Write AI queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files); available under **Advanced settings**                                                                                  | disabled |

### Use environment variables

| Variable                   | Description  |
|----------------------------|--------------|
| `XAI_API_KEY`              | API token    |
| `DBEAVER_AI_GROK_BASE_URL` | API base URL |
| `DBEAVER_AI_GROK_MODEL`    | Model name   |

Token and base URL overrides apply to **API token** authentication, not **xAI account** authentication.