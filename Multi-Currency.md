If the currency set in Woocommerce is anything other than 'INR', the [WooCommerce Currency Switcher plugin](https://wordpress.org/plugins/woocommerce-currency-switcher/) can be used to convert the currency to 'INR' from within the Razorpay plugin.

For this, first you need to install and activate the WooCommerce Currency Switcher plugin.

Once activated, from the Wordpress admin Pagel, goto Woocommerce > Settings > Currency tab.

Assuming the currency set from WooCommerce is 'GBP', this is how the configuration for currency in the 'Currency' tab should be:
[[images/currency_tab.png]]

Save this configuration and you're all set.

Now, if you attempt to pay an amount in 'GBP', the Razorpay plugin converts the amount to 'INR' using the Currency Switcher plugin and makes the payment.

