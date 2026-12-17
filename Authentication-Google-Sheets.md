<!-- frontmatter client=Desktop description="Configure Google OAuth or access-token authentication for Google Sheets in DBeaver." te_description="Configure access-token authentication for Google Sheets in DBeaver Team Edition desktop." keywords="Google Sheets authentication, Google OAuth, Google Sheets access token" -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), and [Ultimate](Ultimate-Edition) editions only.
<!-- START doctoc -->
#### Table of contents
- [OAuth authentication](#oauth-authentication)
- [Access-token authentication](#access-token-authentication)
<!-- END doctoc -->

DBeaver supports Google OAuth and access-token authentication for [Google Sheets](Database-driver-Google-Sheets).

## OAuth authentication

Google OAuth lets DBeaver sign in to Google in your browser and uses the saved authorization to refresh the access token when you reconnect.

Google OAuth requires a standalone desktop application. Use an access token for distributed applications.

Follow these steps to configure Google OAuth authentication:

1. On the Google Sheets connection page, select **Google OAuth** in the **Authentication** field.

    ![](images/database/google-sheets/google-sheets-oauth.png)

2. Create a Google OAuth Desktop app client and enter its **Client ID** and **Client secret**. 

    > For instructions, see [Create access credentials](https://developers.google.com/workspace/guides/create-credentials).

3. Enable the `Google Sheets` and `Google Drive` APIs in the Google Cloud project. 

    > For instructions, see [Enable Google Workspace APIs](https://developers.google.com/workspace/guides/enable-apis).

4. Select **Save authorization for future connections** to save the authorization.
5. Select **Connect** or **Test Connection**, then sign in to Google in your browser.

The local callback is configured automatically. DBeaver requests Sheets read/write access and Drive metadata read-only
access.

## Access-token authentication

Use an access token when you don't want to configure OAuth.

Follow these steps to configure access-token authentication:

1. On the Google Sheets connection page, select **Access token** in the **Authentication** field.

    ![](images/database/google-sheets/google-sheets-access-token.png)

2. Obtain an access token with the [OAuth 2.0 Playground](https://developers.google.com/oauthplayground), then paste it
   without the `Bearer` prefix.

    > **Example**: If the token is `Bearer ya29.example-token`, paste `ya29.example-token`.

3. Select **Save access token** to store the token.
4. Select **Connect** or **Test Connection**.

The connection requires the `spreadsheets` scope. Metadata discovery requires the `drive.metadata.readonly` scope.

> For more information about Google OAuth scopes,
> see [Configure the OAuth consent screen and choose scopes](https://developers.google.com/sheets/api/guides/authorizing).

> **Note**: Replace the access token and reconnect when it expires. DBeaver doesn't refresh manually supplied access tokens.