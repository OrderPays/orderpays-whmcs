# OrderPays for WHMCS

A payment gateway module for WHMCS. Your clients pay their invoices in crypto without leaving your site. When a payment is confirmed the invoice is marked paid by itself, and your share is sent to your own wallet automatically.

**[Download the module](https://github.com/OrderPays/orderpays-whmcs/releases/latest/download/orderpays-whmcs.zip)**

## Install

1. Copy the `modules` folder of the archive into the main folder of your WHMCS.
2. In WHMCS open the payment gateways and activate **OrderPays**.
3. Create a free account at [orderpays.com](https://orderpays.com/register), save the wallet your money should go to, create a key on the API page, paste it into the **API key** box in WHMCS and save.

Your WHMCS has to be on https for invoices to be marked paid by themselves. The module is written for WHMCS 7 and 8 with PHP 7.2 or newer and the curl extension. The README.txt in the archive has the rest: updating, currencies, and where clients pay.

## Price

The module is free. OrderPays takes 1% of each payment, and the network fee comes out of your share. There is no setup fee and no monthly fee.

[Privacy policy](https://orderpays.com/privacy) · [Terms](https://orderpays.com/terms) · support@orderpays.com
