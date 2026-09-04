<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Engine settings](#engine-settings)
<!-- END doctoc -->

To use Azure OpenAI as an AI provider in DBeaver, configure it as follows:

1. Sign in to the [Azure Portal](https://portal.azure.com/)
2. Click **Create a resource** in the menu
3. Open the **AI Apps and Agents** category
4. Select **Azure OpenAI** from the list and click **Create**
5. Generate and copy the credentials for the newly created service
6. In DBeaver, go to **Window -> Preferences -> [Model configurations](#engine-settings)**
7. Click **+** and choose **Azure OpenAI** as the engine to create a profile
8. Insert the credentials
9. Apply the changes

## Engine settings

| Setting                           | Description                                                                                                                                                                                                                                           | Default  |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| **API token**                     | Input your secret key from the provider platform (generate it in the [Azure portal](https://learn.microsoft.com/azure/ai-services/openai/how-to/create-resource)).                                                                                    |          |
| **Endpoint**                      | Configure a custom endpoint URL for Azure OpenAI (for example, `https://<RESOURCE>.openai.azure.com/`). For details, see [Azure OpenAI endpoints](https://learn.microsoft.com/en-us/azure/ai-foundry/foundry-models/concepts/endpoints?tabs=python).  |          |
| **Deployment**                    | Specify the deployment name you assigned when deploying a model in Azure. This is required because Azure identifies models by deployment name, not by raw model ID.                                                                                   |          |
| **Context window size**           | A larger number allows the AI to use more data for better answers but may slow down response time.                                                                                                                                                    |          |
| **Temperature**                   | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                                                                    | `0.0`    |
| **Request timeout (sec)**         | Maximum time DBeaver waits for a response from the AI engine before the request fails.                                                                                                                                                       | `30`     |
| **Write AI queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files).                                                                                                                                                                   | disabled |