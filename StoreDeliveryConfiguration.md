# Store Delivery Configuration

## Shipping Method Configuration

The "Store Delivery" shipping method is added to your shop when you install the suite.

You are able to configure the shipping method via the  **Stores > Configuration** menu, via the **Sales > Shipping Method** entry.

![Store Delivery Configuration](static/store-delivery-configuration.png)

Attribute                                | Default Value                          | Description
-----------------------------------------|----------------------------------------|------------
Enabled                                  |            Yes                         | If set to "Yes", customers will be able to choose between your stores as shipping address.
Title                                    |  StoreDelivery                         | The title displayed in checkout for this shipping method.
Method Name                              | Store Delivery                         | The method name displayed in the checkout for this shipping method.
Price                                    |              0                         | The price of this shipping method
Calculate Handling Fee                   |          Fixed                         | If charging an additional handling fee, set Calculate Handling Fee to one of the following: <br/>
                                         |                                        |   - Fixed
                                         |                                        |   - Percent
                                         |                                        |  <br/>Then, enter the Handling Fee rate according to the method used to calculate the fee. For example, if the fee is calculating based on a percentage, enter 0.06 for 6 percent. If using a fixed amount calculation, enter the fee as a decimal.
Displayed Error Message                  | This shipping method is not available. | The message which will be displayed if this shipping method is not available.
Ship to Applicable Countries             | All Allowed Countries                  | Set Ship to Applicable Countries to one of the following: <br/>
                                         |                                        |     - All Allowed Countries : Customers from all countries specified in your store configuration can use flat rate shipping.<br/>
                                         |                                        |     - Specific Countries : After choosing this option, the Ship to Specific Countries list appears. Select each country in the list where flat rate shipping can be used. <br/>
Sort Order                               |                                      1 | Enter a Sort Order number to determine the position of the Store Delivery in the list of shipping methods during checkout. (0 = first, 1 = second, 2 = third, and so on.)
