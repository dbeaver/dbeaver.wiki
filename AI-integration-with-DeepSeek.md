<!-- frontmatter client="Desktop" status="new" description="Configure DeepSeek as an AI provider in DBeaver." keywords="dbeaver, deepseek, ai provider" -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Settings](#settings)
  - [Use environment variables](#use-environment-variables)
<!-- END doctoc -->
<!-- version 26.2.5 -->

To use DeepSeek with AI Assistant in DBeaver, configure the native DeepSeek engine as follows:

1. Generate an API key on the [DeepSeek API keys page](https://platform.deepseek.com/api_keys).
2. In DBeaver, go to **Window -> Preferences -> AI -> Model configurations**.
3. Click **+** to create a profile. In **Choose AI engine**, select **DeepSeek** in **Engine**, and set **Name** and
   **ID**.
4. Enter the API key in **API token**.
5. Choose a **Model**. Use **Refresh models** next to the field to reload models from the configured endpoint.
6. Click **Test Connection** to verify that the key and model work correctly.
7. Apply the changes.

## Settings

| Setting                           | Description                                                                                                  | Default                    |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------|
| **API token**                     | DeepSeek API key                                                                                             |                            |
| **Model**                         | Model to use                                                                                                 | `deepseek-flash`           |
| **Context window size**           | Context window size; when blank, uses the selected model's catalog size if known                             |                            |
| **Temperature**                   | Initial UI value is 0.0; when blank, the service uses its default                                            |                            |
| **API base URL**                  | Endpoint used to load models and send requests                                                               | `https://api.deepseek.com` |
| **Request timeout (sec)**         | Timeout in seconds for API requests; available under **Advanced settings**                                   | 30                         |
| **Write AI queries to debug log** | Enable debug logging of AI requests in the [Log Viewer](Log-files); available under **Advanced settings** | Off                        |
| **Use environment variables**     | Override saved settings with environment variables; available under **Advanced settings**                    | Off                        |
| **Custom HTTP headers**           | Headers sent with API requests; available under **Advanced settings**                                        |                            |

> **Tip**: If you use DeepSeek with a model that supports tool
> calling, [enable tools](AI-Tools-and-MCP#enable-ai-tools-and-mcp) to use tool calling.

### Use environment variables

| Variable                    | Description  |
|-----------------------------|--------------|
| `DEEPSEEK_API_KEY`          | API token    |
| `DEEPSEEK_BASE_URL`         | API base URL |
| `DBEAVER_AI_DEEPSEEK_MODEL` | Model name   |