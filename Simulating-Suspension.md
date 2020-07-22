To simulate a subscription being suspended, you can simply go to the subscription list and click in one of your subscriptions.

After the pane open, click on the Simulate Suspend button.

![subscriptions](./assets/subscription-view-simulate-suspend.PNG)

A new modal will appear where you can confirm the operation.

![subscriptions](./assets/subscription-simulate-suspend.PNG)

After confirming the action, a webhook call will be sent to your SaaS App (in case of failure, you can re-send the Webhook in the Operations Grid).

You are expected suspend the user access in your SaaS app.


* Note that for the Suspend to be available, the subscription needs to be on the Subscribed status.