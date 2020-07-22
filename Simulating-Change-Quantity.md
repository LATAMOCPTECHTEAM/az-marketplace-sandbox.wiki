To simulate a Change Quantity from the customer side (when a per-seat plan is considered), you can simply go to the subscription list and click in one of your subscriptions.

After the pane open, click on the Simulate Change Plan button.

![subscriptions](./assets/subscription-view-simulate-change-quantity.PNG)

A new modal will appear where you can select the new quantity.

![subscriptions](./assets/subscription-simulate-change-quantity.PNG)

After confirming the action, a webhook call will be sent to your SaaS App (in case of failure, you can re-send the Webhook in the Operations Grid).

You are expected to call the PATCH Operation API to confirm that the subscription quantityhas changed and you that Azure can start billing the user for the new plan.


* Note that for the Change Quantity to be available, the subscription needs to be on the Subscribed status.