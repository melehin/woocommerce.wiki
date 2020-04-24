<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Table of Contents

- [4.1](#41)
- [4.0](#40)
- [3.9](#39)
- [3.8](#38)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

This document contains all the testing instructions for new features and enhancement that are added to each new release. Bugfix testing instructions will remain part of each PR only.

# 4.1

WooCommerce 4.1 includes the following new features:

- [New Onboarding Experience](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions#new-onboarding-experience)
- [CBD Vertical Onboarding Flow](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions#cbd-vertical-onboarding-flow)
- [WooCommerce Payments](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions#woocommerce-payments)
- [New Marketing Hub](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions#new-marketing-hub)

It also contains bug fixes related to tax calculations that we would like to be tested as well:

- [Bug fixes related to Tax Calculations](https://github.com/woocommerce/woocommerce/wiki/Release-Testing-Instructions#bug-fixes-related-to-tax-calculations)

### New Onboarding Experience

This release enables new onboarding experience to 100% of users. 

**Note that the new onboarding experience is available on sites running WordPress 5.3+.**

To test:

- Install WC 4.1 pre-release version
- Go to `yoursite.com/wp-admin/`. Depending on whether you have a brand new installation or existing site where you've never run onboarding wizard before, the new onboarding wizard will either be started automatically or there will be a button to `Run the Setup Wizard` on the Dashboard:

![](https://cldup.com/zTTxY3KyGw.jpg)

- Click on `Run the Setup Wizard`, you should be able to see the following section asking you if you want to proceed. Note that if setup wizard started automatically, you should see the same screen:

![](https://cldup.com/YE56NcSKCl.jpg)

- Test `Not right now` link below the `Yes please` button and confirm that you can go back to the Dashboard where you started;
- Click on `Run the Setup Wizard` on the Dashboard once again, and then click `Yes please`;
- You should be redirected to the start of the new onboarding experience:

![](https://cldup.com/-EAhkDRNHk.jpg)

- Go through the new Setup Wizard and make sure you can complete all the steps successfully. 

Setup Wizard steps include the following:

- After filling out store address details and clicking on the `Continue` button, you should be presented with usage tracking window:

![](https://cldup.com/ZJ7wH3WHmL.jpg)

- Next, you should be presented with the store industry selection: 

![](https://cldup.com/lAA7fMYBVN.jpg)

- Next, you should see the product types section:  

![](https://cldup.com/DgtdTO2rG5.jpg)

- Next, you should be able to see the business details section. Proceed with installing plugins that are offered:

![](https://cldup.com/5_oS9yhJoZ.jpg)

- Next, you should be presented with the themes section:

![](https://cldup.com/gxFfOgNOJn.jpg)

Test the following options here:

- Continue with my active theme
- Choose `Storefront` theme (Free)
- Scroll to the bottom of the page and select the option to upload a theme. Download any free theme from the [WordPress.org Themes repository (themes already filtered to support WooCommerce)](https://wordpress.org/themes/search/woocommerce/) and try to upload the zip file of that theme in the themes section of the onboarding wizard:

![](https://cldup.com/TJKsvTXe_e.jpg)

In order to try different options, you can select one of the options and make sure you can proceed to the next step. Once you can see the next section, go back (via the browser `Click to go back` option) to the themes section and select another theme option. 

- Next, you should be able to see WooCommerce Services section:

![](https://cldup.com/CoakQHyJiz.jpg)

- Click on `Yes please!` button to proceed with the installation of WooCommerce Services;

- You should then be done with the onboarding and be directed back to the WordPress Dashboard and a task list:

![](https://cldup.com/_LR6wLOwe1.png)

Next, test the task list steps by going through each of them one at a time:

- `Purchase and Install extensions` task - feel free to skip it but make sure the pop-up window appears in order to buy them:

![](https://cldup.com/v9lexKy1Zt.jpg)

- `Add your first product` task - you will be redirected to sub-task list where you can select to either create product manually, import products or migrate:

![](https://cldup.com/4snjO9oNnu.jpg)

- Test adding product manually and by importing products:

1. See the documentation on [Adding and Managing Products](https://docs.woocommerce.com/document/managing-products/) in order to know what to expect during the steps of creating a product. As a minimum, please test creating `simple` and `variable` products. 
2. See the documentation on [Product CSV Importer and Exporter](https://docs.woocommerce.com/document/product-csv-importer-exporter/) in order to know what to expect when importing products. You can use this [sample CSV file](https://docs.woocommerce.com/document/product-csv-importer-exporter/dummy-data/) for products import testing. 

- `Personalize your store` task - is pretty straightforward. You should see the following upon clicking on it:

![](https://cldup.com/CIO0seg8pt.png)

Note that once you complete each task, it should be marked as completed on the Task List:

![](https://cldup.com/1HnGRabAp8.jpg)

- `Set up shipping` task - upon clicking on the task, you should see the following:

![](https://cldup.com/HmbF_mPwiN.png)

Proceed with filling out the details of the store location. 

**Note that it is possible that you encounter a blank screen when clicking on the shipping task. Try waiting for a few minutes and refresh the page - the section seems to eventually come up. We are aware of this issue in beta and tracking it [here](https://github.com/woocommerce/woocommerce-admin/issues/4047).**

If the shipping section doesn't come up, please test setting up shipping as described in [Setting up Shipping Zones](https://docs.woocommerce.com/document/setting-up-shipping-zones/) documentation. In order to get to the settings part of WooCommerce, add the following to your site's URL: `wp-admin/admin.php?page=wc-settings`. The final URL should look as follows: `yoursite.com/wp-admin/admin.php?page=wc-settings`

- `Set up tax` task - please test it. You should see the following upon clicking on it:

![](https://cldup.com/vQQ-PVJ7YD.png)

Test both enabling automated sales tax calculations and manually setting up taxes:

1. Automated tax calculations - click on the `Connect` button to proceed. You will need WordPress.com account in order to proceed here:

![](https://cldup.com/tXshHaeN4Q.jpg)

You can use your existing WordPress.com account or create a new one by selecting an option to create a new account.

If you successfully connected WordPress.com account, you should see the following:

![](https://cldup.com/22m8gzYEOX.png)

2. Manually set up tax - click on `Set up tax rates manually`. The documentation on how to set up tax manually can be found in [Setting up Taxes in WooCommerce](https://docs.woocommerce.com/document/setting-up-taxes-in-woocommerce/). 

- `Set up payment` task - you can click on it but skip setting it up by clicking on the `Done` button. 

If you are not able to complete some of the tasks but need to move forward to access WooCommerce's settings, click on `Skip store setup` option:

![](https://cldup.com/1JXjtHMlWd.png)

### CBD Vertical Onboarding Flow

The onboarding updates in 4.1 also includes a special new flow for stores that sell CBD and Hemp-derived products.  This flow is specific to stores located within the United States.

1. Load the Onboarding Wizard by visiting `wp-admin?page=wc-setup`
2. You should see the following screen:

![](https://cldup.com/YE56NcSKCl.jpg)

3. Click "Yes Please".
4. On the next page, be sure to enter a United States based address:

![](https://cldup.com/-EAhkDRNHk.jpg)

5. On the Industry page, you should see "CBD and other hemp-derived products" at the bottom of the list, select that option:

![](https://cldup.com/t1XWPX5f8h.png)

6. Finish the balance of the Onboard Wizard Steps ( Product Types, Business Detilas, and Theme ).
7. When you reach the "Setup Checklist", select "Setup Payments" at the bottom of the list:

![](https://cldup.com/qKBxRpkYe7.png)

8. On the following screen, verify that only the option for Square payements is shown, and click "Set Up" as shown:

![](https://cldup.com/Ikjvo6SYcT.png)

9. On the next screen, verify the plugin installs okay. Click on the "connect" button:

![](https://cldup.com/RfSM7KcgAH.thumb.jpg)

10. Verify that a new window opens for the Square CBD landing page:

![](https://cldup.com/TuBZTMDRMi.thumb.jpg)

### WooCommerce Payments

This new feature is currently available to the stores based in the United States only. This test flow requires that you have Jetpack installed and **connected**. So be sure to install Jetpack prior to doing this, or install it during the Site Profile onboard wizard. These steps here are done with Jetpack already installed, but not connected.

1. Load the Onboarding Wizard by visiting `wp-admin?page=wc-setup`
2. You should see the following screen:

![](https://cldup.com/YE56NcSKCl.jpg)

3. Click "Yes Please".
4. On the next page, **be sure to enter a United States based address**:

![](https://cldup.com/-EAhkDRNHk.jpg)

5. On the Industry page, make sure you **do not select CBD**:

![](https://cldup.com/TCbWuSCus3.png)

6. Finish the balance of the Onboard Wizard Steps ( Product Types, Business Detilas, and Theme ).
7. When you reach the "Setup Checklist" - you need to go connect Jetpack First. Click the Jetpack link on the wp-admin sidebar menu:

![](https://cldup.com/Ds3vAf6DfD.png)

8. Next, follow the Jetpack connection flow. The flow depicted here shows what it looks like when already logged in to WordPress.com. Click "Set up Jetpack"

![](https://cldup.com/53Wl2vwXDE-3000x3000.png)

9. Follow the connection steps, again this experiene will change if you are not logged into WordPress.com. No need to report bugs in these steps as that is out of scope:

![](https://cldup.com/D3HgfZtb0H-3000x3000.png)

_On this screen scroll to the bottom_
![](https://cldup.com/ng1KcmXiXg-3000x3000.png)

_Select the Free Plan Option_
![](https://cldup.com/COjupwL9mr-3000x3000.png)

10. Now Jetpack is connected, but you will be on WordPress.com, click the wp-admin link in the sidebar to return to your test site:

![](https://cldup.com/JFe4LtFHvu.thumb.jpg)

11. This will drop you on the Jetpack page in your wp-admin, navigate back to WooCommerce:

![](https://cldup.com/V8mZpsgC62.png)

12. Click on Setup Payments in the setup checklist:

![](https://cldup.com/RrrKOhrP4N-3000x3000.png)

13. Verify you see the option for WooCommerce Payments as pictured here, and click the pink "Set up" button on this card:

![](https://cldup.com/bYwfZUPNhT-3000x3000.png)

14. On the subsequent screen, the plugin will be installed and activated for WooCommerce Payments. Verify that works as expected, then click the "Verify details" button:

![](https://cldup.com/RSHqg7RORU-3000x3000.png)

15. You should then be redirected to the connect flow as seen below. This concludes testing this part of the setup checklist flow:

![](https://cldup.com/8v8dTdr2b5-3000x3000.png)

### New Marketing Hub:

You'll notice the addition of the brand new Marketing section on the sidebar. When you click on it, you should see the following:

![](https://cldup.com/rWalDrhmSz.png)

What we want to test here is that the connection to the various marketing services that we offer in this section works. 

1. Mailchimp for WooCommerce:

- Click on `Finish setup`:

![](https://cldup.com/aG2HX_sz-T.jpg)

- Verify that you are redirected to the Mailchimp section and click on the `Connect` button there:

![](https://cldup.com/Y15zIaicKh.jpg)

- Verify that you are being presented with the Login pop-up window:

![](https://cldup.com/OBQQpgWDRn.jpg)

2. Facebook for WooCommerce:

- Click on `Finish setup`:

![](https://cldup.com/nd145khq-F.jpg)

- Verify that you are redirected to the Facebook section and click on the `Get started` button there:

![](https://cldup.com/y4089CiljB.jpg)

- Verify that you are being presented with the Login pop-up window:

![](https://cldup.com/nMtOWB547W.jpg)

3. Google Ads for WooCommerce:

- Click on `Finish setup`:

![](https://cldup.com/ltJFd_K7aC.jpg)

- Verify that you are redirected to the Google Ads section and click on the `Get started` button there:

![](https://cldup.com/6AET34lug8.jpg)

- Verify that you are being presented with the Login pop-up window:

![](https://cldup.com/uCj9o0s2Ml.jpg)

As for the rest of the options available throughout Marketing Hub, click on each of them, and verify that the option to connect/purchase appears. For example, click on AutomateWoo:

![](https://cldup.com/cv9S2MAaTP.jpg)

Verify that you can see purchase section:

![](https://cldup.com/Z3WMG1X8fm.jpg)

Click through every link on the purchase section screen to confirm that it works. 

Repeat the same steps for "HubSpot for WooCommerce" and "Amazon & eBay Integration for WooCommerce". Also, click through every link in the "WooCommerce knowledge base" section to confirm all links work:

![](https://cldup.com/J_G1Eu13_2.jpg)

### Bug fixes related to Tax Calculations: 

Before you start testing tax calculations, make sure tax calculations are enabled on your site:

![](https://cldup.com/EViafuDOox.jpg)

Please test the following use cases:

#### Use Case 1:

- Configure tax settings as shown below:

![](https://cldup.com/Y8YFBuXlmO.jpg)

- Add 10% tax rate:

![](https://cldup.com/gcc0yqoPQt.jpg)

- Download and install the [Code Snippets](https://wordpress.org/plugins/code-snippets/) plugin;

- Add the following code snippet to the site using the plugin above (you can also add it directly to your theme's `functions.php` file):

```
add_action('woocommerce_cart_calculate_fees', 'set_box_fee', 10);
function set_box_fee($cart) {
    $boxFee = 1.5/1.1; // 1.5€ fee, of which we only need the net part
    $cart->add_fee(__('Packaging', 'woocommerce'), $boxFee, true);
}
```

Screenshot showing how to add code snippet via Code Snippets plugin is below:

![](https://cldup.com/vt74x7QbsJ.jpg)

- Create a simple product with a price of $71.50:

![](https://cldup.com/DwxdnaaHHW.jpg)

- Create a coupon with a 3% cart discount:

![](https://cldup.com/pn5e8IAuu7.jpg)

- On the front-end of the site, add the product you created to cart, move to checkout page (no need to actually place an order) and apply a coupon. **The product total amount should be 0.86**:

![](https://cldup.com/myVE2XaDFq.jpg)

#### Use Case 2:

- Configure tax settings as shown below:

![](https://cldup.com/pba5yXgesP.jpg)

- Add 2 tax rates as follows (note the difference in priority):

![](https://cldup.com/wwQsXAYj0z.jpg)

- Create [Flat Rate](https://docs.woocommerce.com/document/flat-rate-shipping/) shipping of $10.00;

- Create a [simple product](https://docs.woocommerce.com/document/managing-products/#section-5) with a price of $22.99;

- Add product to cart and checkout - verify that the tax on the checkout page is $3.05:

![](https://cldup.com/qsa5_CYOhr.jpg)

- Place an order and navigate to order page - verify that the tax is still $3.05:

![](https://cldup.com/ViCncdyNWL.jpg)

This is the end of testing instructions for WooCommerce 4.1. Thanks for testing! 

# 4.0

WooCommerce 4.0 includes 3 main features:
- Action Scheduler 3.0
- WooCommerce Admin
- New Onboarding Experience

It also contains several bug fixes and enhancements that we would like to be tested as well.

### Action Scheduler 3.0

In this release, there is an upgrade of the Action Scheduler library to [Action Scheduler 3.0](https://woocommerce.wordpress.com/2020/01/08/action-scheduler-3-0/). This upgrade is a new, more performant version of Action Scheduler which utilizes custom tables to provide a good experience even on stores with large volumes of orders and posts in the database. This should considerably reduce the load on the standard WordPress database tables while enabling advanced analytics to run even on large stores.

The main thing we want to test is that everything keeps working as usual after the upgrade. 

There are 2 ways to test Action Scheduler. Feel free to pick the one you feel more comfortable with:

* Basic
* Advanced

_Basic:_

1) **Make sure you run WooCommerce 3.9.2 on your site and don't have WooCommerce Admin plugin installed;**
2) Set up a [Webhook](https://docs.woocommerce.com/document/webhooks/) delivery URL via [https://webhook.site](https://webhook.site). The URL will be created automatically as soon as you visit the site. Copy the URL to clipboard:

![](https://cldup.com/5XRhermX7w.jpg)

3) Create a Webhook in WooCommerce by navigating to `WooCommerce > Settings > Advanced > Webhooks`:

- Name: `Action Scheduler Test Webhook`
- Status: `Active`
- Topic: `Order updated`
- Delivery URL: paste the URL you copied in the previous step on `https://webhook.site`
- Secret: `test`
- API Version: `WP REST API Integration v3`
- Save

Your Webhook data should look as follows:

![](https://cldup.com/-hACKvwfrG.jpg)

4) Next, navigate to any order on your site and change order status. For example, from `processing` to `completed`;
5) The hook should be fired off which can be checked on the `https://webhook.site`:

![](https://cldup.com/Fhieu1lP_o.jpg)

6) Check error logs by navigating to `WooCommerce / Status / Logs` and selecting `webhooks delivery` log in the dropdown field. Verify that your hook firing was logged and that there are no errors:

![](https://cldup.com/0y_dujaamO.jpg)

7) **Update WooCommerce to beta version 4.0** and repeat the steps 4-6 (you can use the same webhook);

8) Make sure the hook fires and that there are no errors in the logs. 

_Advanced:_

* For more thorough testing, generate a lot of orders. You can use [WC Smooth Generator](https://github.com/woocommerce/wc-smooth-generator) to create fake customers, products, and orders.

* Repeat steps 1-3 from _Basic_ testing instructions;
* Install [WooCommerce Admin](https://wordpress.org/plugins/woocommerce-admin/) plugin and start processing data by navigating to `Analytics > Settings`:

![](https://cldup.com/KuAs_fYAm2.jpg)

* While the data is being processed, update WooCommerce to beta version 4.0;
* Check the logs after the data is done processing. There should be no errors in the logs. 


### WooCommerce Admin

The new version of [WooCommerce Admin plugin is included in this release](https://woocommerce.wordpress.com/2020/01/31/woocommerce-4-0-is-coming/). WooCommerce Admin is a new JavaScript-driven interface for managing your WooCommerce stores that is focusing on creating new and improved reports, and a dashboard to monitor all the important key metrics of your site.

**To test you will need to have WordPress 5.3+. Store running older versions of WordPress will have WooCommerce Admin automatically disabled.**

This testing assumes upgrading WooCommerce to version 4.0 on the existing site with no WooCommerce Admin plugin installed.

As the WooCommerce Admin plugin is now included in WooCommerce 4.0 you should no longer see a prompt to install it in WP Admin. This prompt usually appears at the top of WP-Admin on any WooCommerce page:

![](https://cldup.com/6NesXLmN5l.png)

As we are merging all of the existing WooCommerce Admin functionality you may want to test all areas of it including:

* _WooCommerce / Dashboard:_
  * Navigate to `WooCommerce / Dashboard`;
  * Go through each step to set up the store - make sure you can complete each step successfully:

![](https://cldup.com/e6KEBk-zeO.jpg)


* _Analytics:_

There is a brand new section with all kinds of analytics available. Please check a couple of reports to make sure they match what you expect. For example, you can check how many orders you received in February via `Analytics / Orders` (note that amounts shown are `net`):

![](https://cldup.com/JWeGSBbGPn.jpg)

And compare it to what you see on the `All Orders` view via `WooCommerce / Orders`. Note that in order to compare net amounts, you'd need to open each order on the page:

![](https://cldup.com/-wFf6B3Jh4.jpg)

* _Inbox:_
  * Navigate to `WooCommerce / Dashboard`;
  * Click on `Inbox` on the panel in the top right corner;
  * Go through each option available via `Inbox` - make sure you can complete each step successfully:

![](https://cldup.com/25XCwxxrPk.jpg)

* _Orders:_
  * Navigate to `WooCommerce / Dashboard`;
  * Click on `Orders` on the panel in the top right corner;
  * Proceed through actions available via `Orders` - such as `Begin fulfillment`;
  * Make sure you can complete each step successfully. 

* _Stock:_
  * Navigate to `WooCommerce / Dashboard`;
  * Click on `Stock` on the panel in the top right corner;
  * Update stock of several products;
  * Navigate to each of the products individually to make sure that stock was updated. 

* _Reviews:_
  * Leave reviews on several products on your site;
  * Navigate to `WooCommerce / Dashboard`;
  * Click on `Reviews` on the panel in the top right corner;
  * Proceed through the options available such as `Manage` review;
  * Make sure you can complete each step successfully. 

* _Notices:_
  
Your site may not have any notices (not all the sites do at any given moment) but if it does, you can test them as follows:

  * Navigate to `WooCommerce / Dashboard`;
  * Click on `Notices` on the panel in the top right corner;
  * Make sure that notices get displayed. It could a notice letting you know that your site needs a Database update, for example:

![](https://cldup.com/stxFu6UBt7.jpg)
 

### New Onboarding Experience

This release adds an a/b test to the setup wizard, which for 50% of users will allow opt-in to the new WooCommerce Admin onboarding experience. This allows us to test our changes, prior to launching for all new users next year.

**Note that the new onboarding experience is available on sites running WordPress 5.3+.**

For users in the test group, the WooCommerce Admin installation step is done before anything else, and the user is redirected to the new onboarding experience after install.

To test:

- Go to `/wp-admin/admin.php?page=wc-setup` and try your luck with the a/b test logic. If you are part of the 50% that gets selected for the `a` (control) old version, you should just see the normal setup wizard with no changes as shown below:

![](https://cldup.com/jhDZMAPt6C.png)

- Update the `woocommerce_setup_ab_wc_admin_onboarding` option in your database to `b` to enable new onboarding experience. The easiest way to do that is by using the snippet that you can find [here](https://gist.github.com/justinshreve/6e945dcb4714134156aba1b3c7f086cf). You can implement the snippet using the [Code Snippets](https://en-gb.wordpress.org/plugins/code-snippets/) plugin;
- Go back to `/wp-admin/admin.php?page=wc-setup` - you should now see the new onboarding prompt screen that looks like this:

![](https://cldup.com/5W8rmAxdx0.png)

- Test the continue/skip link and make sure you can use the normal setup wizard;
- Go back to `/wp-admin/admin.php?page=wc-setup` once again, and click `Yes Please`;
- You should be redirected to the start of the new onboarding experience;
- Go through the new Setup Wizard and make sure you can complete all the steps successfully. 

### Additional enhancements

In addition to the above, we have also included the following user-facing enhancements and bug fixes in WooCommerce 4.0:

**1) Changed the shipping options to not calculate until shipping address details are provided**
To test:

* Navigate to `WooCommerce / Settings / General` and make sure `Store Address` is filled out with a test location of your choice and `Default customer location` is set to `No location by default`.

![](https://cldup.com/sQ1gWuPZXT.png)

* Navigate to `WooCommerce / Settings / Shipping` and set up some shipping zones with flat rate shipping methods

![](https://cldup.com/LNmXhRiuV6.png)

* Using your browser's incognito mode add any non-virtual product to your cart and view the cart. You will be prompted to enter your address to see shipping options as the store is not aware of your location due to the `Default customer location` being set to `No location by default` 

![](https://cldup.com/SlP3VdTcpv.png)

* Enter address details that match one of the shipping zones you have. 

![](https://cldup.com/n0dmUSJMAU.png)

* Shipping options will update and match what you specified for the shipping zone

![](https://cldup.com/erH2vVFHUi.png)

* Test further by repeating these steps but changing the `Default customer location` in `WooCommerce / Settings / General` to the other options and make sure the shipping options displayed match. 
For example if you set `Default customer location` to `Shop base address` and you already have a shipping zone for your store address you should see in the cart the correct shipping option for that zone with the option to calculate shipping for your own address.

![](https://cldup.com/MuedUwdeNW.png)


**2) Enhancements and extra information on order details**

To test:

* Create a new order that has a mixture of items, discounts, shipping, taxes etc.
* Open that order in `WooCommerce / Orders`
  * Verify that the cost of the line items now displays their gross amount (before any discounts are applied) This makes it easier to understand how a discount is being applied on a line by line basis.
  * Verify the new information on the screen is present
    * `Items Subtotal:` and `Order Total`
    * Displays `Paid by Customer` with the amount paid on a new line below the order total
  * Verify the totals are correct

![](https://cldup.com/vpYF_BWrGV.png)

  * Refund part or all of the order
  * Verify the new information on the screen is present
    * It displays the total amount refunded below "Paid by customer" along with a new net payment amount

![](https://cldup.com/8QVybJha2J.png)

* Repeat this testing for different payment methods and combinations of items, discounts, shipping, taxes and if you are using plugins that can add fees.

![](https://cldup.com/MniPwRmFwq.png)

**3) Fix for duplicate webhook deliveries**

Previously there was a possibility that WooCommerce may sometimes trigger multiple webhook deliveries for a single webhook if the webhook topic has multiple hooks. The fix means only one delivery will now happen.

To test:

* Navigate to `Appearance / Theme Editor` and select the `Theme Functions (functions.php)` file for editing.
  * Add this line of code to instruct your WooCommerce installation to delivery webhooks synchronously:

`add_filter( 'woocommerce_webhook_deliver_async', '__return_false' );`
  * Save your changes by clicking `Update File`

![](https://cldup.com/pSakbQRWDh.png)

* Set up a [Webhook](https://docs.woocommerce.com/document/webhooks/) delivery URL via [https://webhook.site](https://webhook.site). The URL will be created automatically as soon as you visit the site. Copy the URL to clipboard:

![](https://cldup.com/AWF8dDEKWw.png)

* Navigate to `WooCommerce > Settings > Advanced > Webhooks`:

![](https://cldup.com/Wp_cQgoior.png)

* Create a new Webhook, choosing a webhook topic that has multiple hooks defined. For example, Customer Created (which has 3 defined).
- Name: `Testing webhook delivery fix`
- Status: `Active`
- Topic: `Customer created`
- Delivery URL: paste the URL you copied in the previous step on `https://webhook.site`
- Secret: `test`
- API Version: `WP REST API Integration v3`
- Save

![](https://cldup.com/GxbdC_wf9x.png)

* Navigate to `Users / Add New` and manually create a customer in your WooCommerce Store (use `Role` of `Customer`)

![](https://cldup.com/cWJ4mK3JAw.png)

* The hook should be fired off which can be checked on the [https://webhook.site](https://webhook.site)
* Check error logs by navigating to `WooCommerce / Status / Logs` and selecting `webhooks delivery` log in the dropdown field. Verify that the customer was delivered once (not 3 times):

![](https://cldup.com/Ns7fPuhiCn.png)

# 3.9

### Product Blocks

WooCommerce Product Blocks 2.5 is included in this release. WooCommerce Products Blocks is our eCommerce focused blocks for the Gutenberg editor that has been part of WordPress since 5.0.

The first Product Blocks were included in WooCommerce 3.6. With the inclusion of Product Blocks 2.5 in WooCommerce 3.9, new blocks were added:

- All Products Block

To give merchants the power to change what product data is shown via the All Products block, we’ve introduced a new UI within the block itself to customize content using:

- Inner Blocks

To help customers find products, we’ve introduced an initial batch of filtering blocks which work alongside the All Products Block specifically:

- Filter by Price
- Filter by Attribute
- Active Filters

**In order to have access to the new Product Blocks, you will need to have WordPress 5.3+ installed.**

To test, you’ll want to add a new page or post and add each of the new blocks to that page. Some areas to focus on:

- Blocks discoverability
- Add, edit, publish and delete block
- Block customization

To test the Inner Blocks:

- Add All Products Block
- Click on the pencil icon on the block to edit it
- Edit the blocks inside the preview 

Putting all the block together and test:

- Add Columns Block
- Select the number of columns (for example, 2)
- You can now add different blocks to each column
- You can add All Products Block to the first column
- You can add filter blocks to the second column

If you need more details about recent WooCommerce Blocks changes, visit [WC Blocks 2.5 Release Notes](https://woocommerce.wordpress.com/2019/11/19/wc-blocks-2-5-release-notes/). 

### New Onboarding Experience

This release adds an a/b test to the setup wizard, which for 10% of users will allow opt-in to the new WooCommerce Admin onboarding experience. This allows us to test our changes, prior to launching for all new users next year.

**Note that the new onboarding experience is available on sites running WordPress 5.3+.**

For users in the test group, the WooCommerce Admin installation step is done before anything else, and the user is redirected to the new onboarding experience after install.

To test:

- Uninstall WooCommerce Admin plugin (if you have it installed);
- Go to `/wp-admin/admin.php?page=wc-setup` and try your luck with the a/b test logic. If you are part of the 90% that gets selected for the `a` (control) old version, you should just see the normal setup wizard with no changes as shown below:

![](https://cldup.com/jhDZMAPt6C.png)

- Update the `woocommerce_setup_ab_wc_admin_onboarding` option in your database to `b` to enable new onboarding experience. The easiest way to do that is by using the snippet that you can find [here](https://gist.github.com/justinshreve/6e945dcb4714134156aba1b3c7f086cf). You can implement the snippet using the [Code Snippets](https://en-gb.wordpress.org/plugins/code-snippets/) plugin;
- Go back to `/wp-admin/admin.php?page=wc-setup` - you should now see the new onboarding prompt screen that looks like this:

![](https://cldup.com/5xcXhWbGs5.png)

- Test the continue/skip link and make sure you can use the normal setup wizard;
- Go back to `/wp-admin/admin.php?page=wc-setup` once again, and click `Yes Please`;
- WooCommerce Admin should be installed, and you should be redirected to the start of the new onboarding experience.

### Additional enhancements

**1) Corrected the media element player initialization for product variation descriptions.**

To test:

- Create a product with a variation.
- Add an audio shortcode to the variation description - `[audio src="audio-source.mp3"]`.
- View the product page and select the variation.
- The play bar should be styled as shown below:

![](https://cldup.com/sG5ulqv-u1.png)

Note that if the bar is styled as shown below, something is not working correctly:

![](https://cldup.com/-Qbp2bXCZe.png)

**2) The refund of a manually added fee to order now shows the correct amount on the line item.**

To test:

- Place an order and manually add a fee to that order (note that in order to do that, you'd need to change the order status to `on hold` first and save it. Once done, you'd see an option to `Add items` to an order. After clicking on it, you'd be able to add a fee to an order );
- Save the order with an added fee;
- Refund the product in the order and partially refund the fee;
- The refund shown on the fee should be the correct partial amount that was refunded. See screenshot below for an explanation:

![](https://cldup.com/0MecXwjhNf.jpg)

**3) Fix rounding issues/inconsistencies between cart page and order placed.**

To test:

Case 1:

- Set tax to 7%, price inclusive of taxes and round at subtotal;
- Add 2 products with the following prices: $2 and $2.5;
- Complete order with a quantity 1 of $2 product and quantity 4 of $2.5 product. In the cart the total should be $12.00;
- Go to edit order in wp-admin. Click to recalculate total (order needs to be in `on hold` order status). Without this fix, the order total will change to $12.01. With this fix, it should stay at $12.00.

Case 2:

- Set tax to 20%, enabled on shipping as well, price inclusive of taxes and round at subtotal;
- Add a coupon for $5.00 flat cart discount;
- Add a product with price of $8.99;
- Add Flat Rate shipping for $7.99;
- Add the product (step 3), and apply the coupon (step 2) to the cart. Complete the order with Flat Rate shipping selected (after-tax it should be $9.59). The total in the cart should be $13.58;
- Go to wp-admin to edit the order. Set the status to `on hold` and click to recalculate total. Without this fix, the coupon amount will change to $4.16, but with this fix, the discount should stay at $4.17.

Case 3:

- Set tax to 20%, price inclusive of taxes, and round at subtotal;
- Add 5 products with the following prices: $498, $99, $248, $44 and $69;
- Add all these products in the cart and complete the order;
- On the order received page, without this fix the subtotal amount will be $957.99, but with this fix, it should be correctly set to $958.

**4) Added hover icon on password input fields to briefly toggle input text visibility for browsers.**

To test:

- Logout of WooCommerce site (if logged in);
- Navigate to `My Account` page;
- Enter log in details;
- Click on the new "eye" visibility icon in the password input field;
- Make sure you can see the password.

**5) MaxMind Geolocation Integration (added in WooCommerce 3.9 rc-3).**

To test:

In order to enable geolocation: 

- Navigate to `WooCommerce  > Settings > General`
- Scroll to `General options`
- Next to `Default customer address`, choose `Geolocate` or `Geolocate (with page caching support)`

To complete the process of enabling Geolocation, it is necessary to configure the MaxMind Geolocation Integration with a MaxMind License Key:

1) Create an account on MaxMind:

- To create an account on MaxMind Geolocation, navigate to [https://www.maxmind.com/en/geolite2/signup](https://www.maxmind.com/en/geolite2/signup);
- On the registration page, complete the form with your information such as name and company name. If you are not sure what to choose as `Industry` and `Intended use` fields you can fill as `eCommerce` and `Price localization` respectively;
- After submitting you’ll get an email in a few minutes with a link to set your password. Click on that link and set a password.

2) Create a MaxMind License Key:

- Now that you have an account on the MaxMind website, you can access the license key section at `https://www.maxmind.com/en/accounts/{your_account_number}/license-key`;
- Select `Generate new license key`;
- Next, fill in the form to generate a license key;
- Add a description (just as the name of your store);
- Choose `No` next to `Will this key be used for GeoIP Update?`;
- Select `Confirm`.

You will be presented with a new key. Copy this key straight away as it will be shown only once. 

3) Add MaxMind Geolocation License Key to WooCommerce settings:

- Navigate to `WooCommerce > Settings > Integration > WooCommerce MaxMind Geolocation`;
- Paste the license key;
- Select `Save changes`.

Now your WooCommerce store is ready to geolocate customers.


***


# 3.8

### Product Blocks

WooCommerce Product Blocks 2.4 is included in this release. WooCommerce Products Blocks is our eCommerce focused blocks for the Gutenberg editor that has been part of WordPress since 5.0.

The first Product Blocks were included in WooCommerce 3.6. With the inclusion of Product Blocks 2.4 in WooCommerce 3.8, new blocks were added:

- Reviews by Product
- Reviews by Category
- All Reviews
- Product Search

Existing block enhancements:

- Now it’s possible to allow hidden products to be selected and shown in the **Hand-picked products block**.

In order to have access to the new Product Blocks, you will need to have WordPress 5.1+ installed or have the latest version of the Gutenberg Editor plugin installed.

To test, you’ll want to add a new page or post and add each of the new blocks to that page. Some areas to focus on:

- Blocks discoverability
- Add, edit, publish, and delete block
- Block customization

To test the Hand-picked products block enhancement:

- Create hidden product(s)
- Add new page or post
- Add Hand-picked products block
- Select hidden product(s) to be shown in the block
- Edit, publish, and delete block

### Additional enhancements

In addition to the above, we have also included the following user-facing enhancements in WooCommerce 3.8:

1) Show error message in "My Account - view order" if the order does not exist.

To test:

- Go to `My Account -> Orders -> View order` (any order)
- Change order ID in the URL to a random order ID (make sure it does not exist in WC)
- An error message saying `Invalid order.` should be displayed

2) Change On-Boarding Wizard to opt-out of usage tracking by default.

To test:

- Install and activate WooCommerce on a test site
- WooCommerce on-boarding wizard should start
- On `Store setup` page of the wizard, the checkbox next to `Help WooCommerce improve with usage tracking.` at the bottom of the page **should not** be selected by default

3) Add `Available on backorder` message for products available on backorder.

To test:

- Create a new simple product 
- In the `Inventory` section of the product page
- Set `Stock status` field to `On backorder`
- **Don't** select the box next to `Enable stock management at product level`
- Publish the product
- Navigate to the product page at the front-end of the site
- Notice saying `Available on backorder` should be displayed on the product page

4) Remove broken download link for downloadable products in refund emails.

To test:

- Create a virtual downloadable product
- Place an order for the product and refund it 
- Check Refund email - it **should not** contain `Downloads` section with a link to download product

5) Add Zambia's Provinces to the list of states.

To test:

- Visit `WooCommerce > Settings > Shipping`
- Click on `Add shipping zone`
- In `Zone regions` filed, type `Zambia` - you should be able to see and select different provinces, e.g. `Muchinga`

6) Update the recommended PHP version to 7.0 and the recommended WP version to 5.0. You should see a recommendation notice if you are using a less than recommended version of PHP and WordPress