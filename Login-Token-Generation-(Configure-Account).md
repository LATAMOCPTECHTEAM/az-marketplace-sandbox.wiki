To create the access token for your SaaS app, simulating the Configure Account button on Azure, you can simply go to the subscription list and click in one of your subscriptions.

After the pane open, click on the Login (Configure Account) button.

![subscriptions](./assets/subscription-view-login.PNG)


A modal will open with the link to your SaaS application that you configured in the Settings page, containing the token.

![subscriptions](./assets/subscription-login.PNG)


In your SaaS App, you should resolve the token using the Resolve API, to validate and get the subscription details.

