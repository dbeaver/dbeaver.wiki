<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Engine settings](#engine-settings)
<!-- END doctoc -->


To use GitHub Copilot as an AI provider in DBeaver, configure it as follows:

1. Sign in to your [GitHub account](https://github.com/)
2. Go to the [GitHub Copilot page](https://github.com/features/copilot) and activate a free trial or subscription
3. In DBeaver, go to **Window -> Preferences -> [Engines](#engine-settings)** and select **GitHub Copilot**
4. Click **Authorize** to get your OAuth code
5. Click **Copy and Open** - this opens the GitHub authorization page
6. Paste the code, confirm access, and authorize the GitHub Copilot plugin
7. After completing the OAuth flow, the access token will be filled in automatically in DBeaver

    > **Important**: The token is visible only once. After you save the changes, it’ll be masked for security.

8. Choose the model
9. Click **Test connection** to verify that the key and model work correctly
10. Apply the changes

## Engine settings

| Setting                           | Description                                                                                                                                            | Default  |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| **Access token**                  | Input your secret key from the provider platform. Can also be acquired by signing in via OAuth using the **Authorize** button.                         |          |
| **Model**                         | Choose the AI model. Models are loaded dynamically and can be refreshed using the **Refresh models** button next to the field.                         |          |
| **Context window size**           | A larger number allows the AI to use more data for better answers but may slow down response time. Choose based on your balance of accuracy and speed. |          |
| **Temperature**                   | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.     | `0.0`    |
| **Write AI queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files).                                                                    | disabled |