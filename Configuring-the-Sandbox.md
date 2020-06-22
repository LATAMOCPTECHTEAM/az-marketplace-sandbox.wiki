# Configuring the Sandbox

The first step to use the Sandbox is to configure it with the proper endpoints, you can configure it on the ```/settings``` page.

### Inputs

#### Landing Page Url

It's the URL where the user will be redirect to after creating a subscription. On Azure this would be the 'Configure Account' button. This URL must be accessible by the user (if running on Kubernetes, for example, you'll need a public service or a local port-forward).

This route is expected to receive the query parameter ```token``` which should be resolved in the Resolve API to get the Subscription details.

[Official Documentation here](https://docs.microsoft.com/en-us/azure/marketplace/partner-center-portal/pc-saas-fulfillment-api-v2#purchased-but-not-yet-activated-pendingfulfillmentstart)

#### Webhook URL

It's the URL that the Sandbox will sending the Webhooks notification when the user change plan, change quantity, suspend, reinstate or unsubscribe their subscription.

**Attention! This endpoint should be accessible by the Sandbox Application.**

For example, if your're running the Sandbox using Docker, **your Webhook application should be in the same bridge network to be accessible, or serve through a public endpoint, like [ngrok](https://ngrok.com/).**

[Official Documentation here](https://docs.microsoft.com/en-us/azure/marketplace/partner-center-portal/pc-saas-fulfillment-api-v2#implementing-a-webhook-on-the-saas-service)

