<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [Engine settings](#engine-settings)
<!-- END doctoc -->

To use Ollama as an AI provider in DBeaver, configure it as follows:

Ensure that [Ollama](https://ollama.com/) is already installed and running on a server.  
For installation instructions, see the [Ollama docs](https://github.com/ollama/ollama).  
You will need the host address where Ollama is installed to proceed.

1. In DBeaver, go to **Window -> Preferences -> [Model configurations](#engine-settings)**
2. Click **+** and choose **Ollama** as the engine to create a profile
3. Specify the host address of your Ollama server in the **Instance host** field, ensuring it follows the
   format `http://host:port`
4. Click **Load Models**. If the host address is correct, DBeaver will display the available models from your Ollama
   server in the **Model** dropdown menu
5. Select the model you need for your integration
6. Apply the changes

## Engine settings

| Setting                               | Description                                                                                                                                                                                                | Default                |
|---------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|
| **Instance host**                     | Specify the address of the Ollama server in the format `http://host:port`. This is required for connecting and loading available models.                                                                   | http://localhost:11434 |
| **Model**                             | Choose the AI model.                                                                                                                                                                                       |                        |
| **Refresh models**                    | Re-reads the list of all enabled models from the provider.                                                                                                                                                 |                        |
| **Context size**                      | Choose the context size between `2048` and `32768`. A larger number allows the AI to use more data for better answers but may slow down response time. Choose based on your balance of accuracy and speed. | `3000`                 |
| **Temperature**                       | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                         | `0.0`                  |
| **Request timeout (sec)**             | Maximum time DBeaver waits for a response from the AI engine before the request fails.                                                                                                            | `30`                   |
| **Write Ollama queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files).                                                                                                                        | disabled               |

> **Tip**: If you use Ollama with a model that supports tool calling, [AI tools](AI-Tools-and-MCP) are available.