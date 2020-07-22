To simulate a subscription being reinstated after suspension, you can simply go to the subscription list and click in one of your subscriptions.

After the pane open, click on the Simulate Reinstate button.

![subscriptions](./assets/subscription-view-simulate-reinstate.PNG)

A new modal will appear where you can confirm your operation.

![subscriptions](./assets/subscription-simulate-reinstate.PNG)

After confirming the action, a webhook call will be sent to your SaaS App (in case of failure, you can re-send the Webhook in the Operations Grid).

You are expected re-enable the user access in your SaaS app.


* Note that for the Reinstate to be available, the subscription needs to be on the Suspended status.