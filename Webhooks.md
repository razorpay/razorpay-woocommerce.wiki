Razorpay supports webhooks with several events. For more details, you can check our [Webhook documentation](https://docs.razorpay.com/v1/page/webhooks). The WooCommerce plugin supports the use of webhooks to get notifications about any payments that were hampered because of network connectivity.

## Woocommerce plug-in

Supports the following webhook events:
1. `payment.authorized`
2. `payment.failed`
3. `subscription.charged` (Provided you have the WooCommerce Subscription plugin installed)

## Set up:

1. Enable webhooks on your Razorpay WooCommerce settings page in `WooCommerce/Settings/Checkout/Razorpay`.
2. Right below the enable option, you will find the Webhook URL. You will need to set this as your Webhook URL in the Razorpay Dashboard. Follow these steps:
  1. Copy the Webhook URL from the WooCommerce settings page.
  1. Go to <https://dashboard.razorpay.com/> and head over to [Settings/Webhooks](https://dashboard.razorpay.com/#/app/webhooks)
  1. Click "Setup/Edit your Webhook" and add the URL and paste the URL.
  1. Create a new webhook secret. This can be a random string, and you don't have to remember it. Do not use your password or Key Secret here.
  1. Copy over the Webhook Secret to the WooCommerce settings page
  1. Activate all the events whose webhooks you'd like to use: The events currently supported by our woocommerce plugin is listed above. 
  1. Click Save.