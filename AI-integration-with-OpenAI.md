<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Engine settings](#engine-settings)
<!-- END doctoc -->


> OpenAI supports two login methods: an API token or a ChatGPT account subscription.

To use OpenAI as an AI provider in DBeaver, configure it as follows:

1. Sign up on the [OpenAI platform](https://openai.com/api/)
2. Navigate to the [API Keys section](https://platform.openai.com/account/api-keys) and generate a new secret key
3. In DBeaver, go to **Window -> Preferences -> [Model configurations](#engine-settings)**
4. Click **+** and choose **OpenAI** as the engine to create a profile
5. Select a login method:
    - **API token**: Insert the secret key into the **API token** field.
    - **ChatGPT account**: Sign in to your ChatGPT account.
6. Choose the model.
7. Click **Test connection** to verify that the key and model work correctly.
8. Apply the changes.

> **Note**: OpenAI services are available in specific countries. Consult the [supported countries](https://platform.openai.com/docs/supported-countries) list to verify availability in your location.

## Engine settings

| Setting                           | Description                                                                                                                                                                                                                                                                  | Default                    |
|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------|
| **API token**                     | Input your secret key from the provider platform.                                                                                                                                                                                                                            |                            |
| **Model**                         | Choose the AI model. Models are loaded dynamically and can be refreshed using the **Refresh models** button next to the field. You can also type a model name manually.                                                                                                      |                            |
| **Context window size**           | A larger number allows the AI to use more data for better answers but may slow down response time. By default, the size is set dynamically based on the selected model (if the model provides this information).                                                             | `128000`                   |
| **Temperature**                   | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                                                                                           | `0.0`                      |
| **Transcript model**              | Choose the AI model for speech-to-text transcription. For details, see [AI speech recognition](AI-speech-recognition). Models are loaded dynamically and can be refreshed using the **Refresh models** button next to the field. You can also type a model name manually. | `whisper-1`                |
| **API base URL**                  | The address where requests to the AI service are sent (for example, `https://api.openai.com/v1/`). Normally this is filled automatically for the selected provider. Change it only if you use a custom endpoint.                                                             | https://api.openai.com/v1/ |
| **Request timeout (sec)**         | Maximum time DBeaver waits for a response from the AI engine before the request fails.                                                                                                                                                                              | `30`                       |
| **Write AI queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files).                                                                                                                                                                                          | disabled                   |

<!-- PRO versions: [LE, EE, UE] start -->
<!--

> **Tip**: If you use OpenAI with a model that supports tool calling, [AI tools](AI-Tools-and-MCP) are available.

-->
<!-- PRO versions: [LE, EE, UE] end -->