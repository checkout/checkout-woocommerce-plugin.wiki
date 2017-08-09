# Install in WooCommerce

Checkout.com has made, accept payment on your online store easy by developing a free payment module for WooCommerce

WooCommerce is a free shop plugin for WordPress. You need to install WooCommerce before installing the Checkout.com module. 

It’s easy to install and use Checkout.com module. Clone the extension from  [Github](https://github.com/CKOTech/checkout-woocommerce-plugin) or download the zip file sent by email, and follow these simple steps to accept card payments in your online shop.


1. Unzip your file and copy/paste the folder **woocommerce-checkout-non-pci-gateway (for NON-PCI merchants) or woocommerce-checkout-pci-gateway (for PCI merchants)** to your [wordpress directory]\wp-content\plugins\

2. Go to your WordPress administration on http://yoururl/wp-admin, and log in.

3. In your WordPress admin, navigate to Plugins and install the Checkout.com Payment Gateway (GW 3.0)

4. Choose WooCommerce in the left menu, and press Settings. Click on **Checkout ** tab and then navigate to Payment Gateways.

5. In the Payment Gateways section, press setting on 'Credit Card Non PCI (Checkout.com)' or 'Credit Card (Checkout.com)' for PCI merchant.
Enter the required information you received from Checkout.com ,the field “Secret Key” and “Public Key  . Press ‘Save changes’ at the bottom of the page.

6. Configure the redirection and the webhook URLs from your checkout hub account. Please refer to the [wiki tab](https://github.com/checkout/checkout-woocommerce-plugin/wiki) for the list of urls to configure.  

After Checkout.com GW3 module has been set up to use, in payment information page, customers will now be able to choose Checkout.com as a valid payment method.


## Updating the plugin on your WordPress website
When updating any of the non-PCI or PCI versions of the plugin, make sure to:

1. Deactivate the current version of the plugin from the WordPress admin panel.

2. Remove the corresponding directory and its content from [wordpress directory]\wp-content\plugins\

3. Upload the new version of the plugin to [wordpress directory]\wp-content\plugins\

4. Activate the new version of the plugin from the WordPress admin panel.

Existing configuration details will not be lost.