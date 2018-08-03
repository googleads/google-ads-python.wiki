This guide will walk you through how to setup OAuth2 for API access using your
own credentials using [installed application flow](https://developers.google.com/identity/protocols/OAuth2#installed).
These steps only need to be done once, unless you revoke, delete, or need to
change the allowed scopes for your OAuth2 credentials.

### Step 1 - Creating OAuth2 credentials

Follow the steps to [configure a Google API Console project for the Google Ads API](https://developers.google.com/google-ads/api/docs/oauth/cloud-project). Note the **client ID** and **client secret**, download them to a JSON file, and then come back to this page.

### Step 2 - Setting up the client library
 
1. In a terminal, navigate to the [authenticate_in_standalone_application.py](https://github.com/googleads/google-ads-python/blob/master/examples/authentication/authenticate_in_standalone_application.py) example.
 
1. Run this example via the command line, providing the filepath to the JSON file downloaded earlier.
 
   ```
   $ python authenticate_in_standalone_application.py --client_secrets_path INSERT_CLIENT_SECRETS_PATH
   ```
 
1. The example will prompt you to visit a URL where you will need to allow the
   OAuth2 credentials to access the API on your behalf. Navigate to
   the URL in a private browser session or an incognito window. Log in with the
   same Google account you use to access Google Ads, and then click
   **Allow** on the OAuth2 consent screen.
 
   ![Consent screen allow](https://developers.google.com/ads/images/oauth2-consent-allow.png)
 
1. An authorization code will be shown to you. Copy and paste it into the
   **command line** where you're running the **authenticate_in_standalone_application.py**
   example and press enter. The example should complete and display an offline
   refresh token.
 
   ![Authorization code](https://developers.google.com/ads/images/oauth2-authorization-code.png)
 
   ```
   Enter the authorization code: ****
   Access token: ****
   Refresh token: ****
   ```
 
1. Insert your client ID, client secret, and refresh token into the **google-ads.yaml** file.
   You should also specify your developer token.
 
   It should look something like this:
 
   ```
   developer_token: ****
   client_id: ****
   client_secret: ****
   refresh_token: ****
   ```
 
1. You can now initialize a `GoogleAdsClient` using the
   credentials stored in **google-ads.yaml**. To do so, all you need to do is
   initialize either with the `load_from_storage` class method.
 
   The necessary code would look something like the following:
   
   ```
   import google.ads.google_ads.client
 
 
   # Initialize the GoogleAdsClient.
   client = google.ads.google_ads.client.GoogleAdsClient.load_from_storage()
   ```
