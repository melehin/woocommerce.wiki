<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Table of Contents

- [4.0](#40)
- [3.9](#39)
- [3.8](#38)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

This document contains all the testing instructions for new features and enhancement that are added to each new release. Bugfix testing instructions will remain part of each PR only.

# 4.0

WooCommerce 4.0 includes 3 main features
- WooCommerce Admin
- Action Scheduler 3.0
- New Onboarding Experience

It also contains several bug fixes and enhancements that we would like to be tested as well.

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
 

### Action Scheduler 3.0

In this release, there is an upgrade of the Action Scheduler library to [Action Scheduler 3.0](https://woocommerce.wordpress.com/2020/01/08/action-scheduler-3-0/). This upgrade is a new, more performant version of Action Scheduler which utilizes custom tables to provide a good experience even on stores with large volumes of orders and posts in the database. This should considerably reduce the load on the standard WordPress database tables while enabling advanced analytics to run even on large stores.

The main thing we want to test is that everything keeps working as usual after the upgrade. 

There are 2 ways to test Action Scheduler. Feel free to pick the one you feel more comfortable with:

* Basic
* Advanced

_Basic:_

1) Make sure you run WooCommerce 3.9.1 on your site and don't have WooCommerce Admin plugin installed;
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

7) Update WooCommerce to beta version 4.0 and repeat the steps 4-6 (you can use the same webhook);

8) Make sure the hook fires and that there are no errors in the logs. 

_Advanced:_

* For more thorough testing, generate a lot of orders. You can use [WC Smooth Generator](https://github.com/woocommerce/wc-smooth-generator) to create fake customers, products, and orders.

* Repeat steps 1-3 from _Basic_ testing instructions;
* Install [WooCommerce Admin](https://wordpress.org/plugins/woocommerce-admin/) plugin and start processing data by navigating to `Analytics > Settings`:

![](https://cldup.com/KuAs_fYAm2.jpg)

* While the data is being processed, update WooCommerce to beta version 4.0;
* Check the logs after the data is done processing. There should be no errors in the logs. 


**Testing Action Scheduler compatibility with other plugins that utilize Action Scheduler functionality** 

If you have plugins on your site that use Action Scheduler, for example, [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) that generates many scheduled actions, you can also test as follows.

Testing is easy for the most part - it's just a matter of updating WooCommerce to 4.0 and keep working as usual.

**What to Test:**

**Stage 1: Prepare you site:**

- Take a backup of your database (AS 3.0 migrates data to custom tables, this can not be undone, you'll need to restore a backup to downgrade)
- Go to `Tools > Scheduled Actions`
- Take a screenshot of the action status counts at the top of the page. Example screenshot: 

![](https://cldup.com/0E1U0OavEM.png)

- (optional): Run the SQL query below to find the number of actions with each hook:
```
SELECT post_title, COUNT(*) as action_count
FROM wp_posts
WHERE post_type = 'scheduled-action'
GROUP BY post_title
ORDER BY action_count DESC;
```

**Stage 2: Update WooCommerce to 4.0 beta:**

- Complete Stage 1
- Update WooCommerce to 4.0 beta using [WooCommerce Beta Tester plugin](https://wordpress.org/plugins/woocommerce-beta-tester/)
- Continue to work with your site as you usually do
- Keep an eye on your error log
- Report any notices, errors or other issues.

**Stage 3: Verify Migration:**

Action Scheduler 3.0 will migrate all data either when that data is accessed (JIT migration) or via scheduled actions in the background (using Action Scheduler of course). After a few minutes or hours, depending on the number of actions on your site, all data should be migrated to custom tables.

**To verify migration:**

- Complete Stages 1 & 2
- Go to `Tools > Scheduled Actions`
- Take a screenshot of the action status counts at the top of the page.
- Verify the counts match the status counts taken in Stage 1 (the `Completed` counts should be higher, because some actions will have been completed to run the migration).
- (optional): Run the SQL query below to find the number of actions with each hook and compare this to the counts found in stage 1:
```
SELECT hook, COUNT(*) as action_count
FROM wp_actionscheduler_actions
GROUP BY hook
ORDER BY action_count DESC;
```

Report any large discrepancies between action counts before and after the migration (as this indicates something didn’t go right). Also, check if any notices or errors are logged to your PHP error logs.

See here [for additional help with migrating to Action Scheduler if you use WooCommerce Subscriptions plugin](https://docs.woocommerce.com/document/subscriptions/whats-new-in-subscriptions-3-0/)

**Advanced Testing**

Because Action Scheduler is designed to run in the background, the above passive testing on a number of different sites and server configurations is the most important thing. You can also help actively test the functionality outlined below.

**Run migration via WP CLI:**

A WP CLI command is provided for processing large data migrations. This can be tested with the following steps:

- Complete Stages 1 & 2
- Run the command `wp action-scheduler migrate`
- Wait for migration to complete
- Confirm the migration command is no longer available via `wp help`
- Report any notices, errors or other issues.

**Manually Run an Action:**

- Complete Stages 1 & 2
- Go to `Tools > Scheduled Actions`
- Click `Run` on any action
- Confirm the action transitioned to completed status
- Repeat with another action

**Test Recurring Actions:**

Action Scheduler 3.0.0 fixes interval and Cron schedules for recurring actions. These were broken prior to 3.0.0 and therefore, are not actively used by any plugins using the library.

To test recurring actions are working with 3.0.0, before completing Stages 1 & 2 & 3:

- Create a recurring action or actions using [this plugin](https://github.com/woocommerce/action-scheduler-test-data-generator), or by manually calling [as_schedule_cron_action()](https://actionscheduler.org/api/#function-reference--as_schedule_cron_action) or [as_schedule_recurring_action()](https://actionscheduler.org/api/#function-reference--as_schedule_recurring_action).
- Complete Stages 1 & 2 & 3
- Confirm the recurring actions migrated correctly
- Confirm the recurring actions run correctly
- Confirm after being run, the recurring actions are rescheduled for the correct time on the correct schedule
- Report any notices, errors or other issues.

**What to report?**

We are primarily looking for:

- large discrepancies between action count before and after the migration (as this indicates something didn't go right)
- notices or errors logged to your PHP error logs
- a halting of scheduled actions processing (evidenced by having scheduled actions in the past)
- other odd behavior was seen after updating to Action Scheduler


### New Onboarding Experience

This release adds an a/b test to the setup wizard, which for 50% of users will allow opt-in to the new WooCommerce Admin onboarding experience. This allows us to test our changes, prior to launching for all new users next year.

**Note that the new onboarding experience is available on sites running WordPress 5.3+.**

For users in the test group, the WooCommerce Admin installation step is done before anything else, and the user is redirected to the new onboarding experience after install.

To test:

- Go to `/wp-admin/admin.php?page=wc-setup` and try your luck with the a/b test logic. If you are part of the 50% that gets selected for the `a` (control) old version, you should just see the normal setup wizard with no changes as shown below:

![](https://cldup.com/jhDZMAPt6C.png)

- Update the `woocommerce_setup_ab_wc_admin_onboarding` option in your database to `b` to enable new onboarding experience. The easiest way to do that is by using the snippet that you can find [here](https://gist.github.com/justinshreve/6e945dcb4714134156aba1b3c7f086cf). You can implement the snippet using the [Code Snippets](https://en-gb.wordpress.org/plugins/code-snippets/) plugin;
- Go back to `/wp-admin/admin.php?page=wc-setup` - you should now see the new onboarding prompt screen that looks like this:

![](https://cldup.com/5xcXhWbGs5.png)

- Test the continue/skip link and make sure you can use the normal setup wizard;
- Go back to `/wp-admin/admin.php?page=wc-setup` once again, and click `Yes Please`;
- You should be redirected to the start of the new onboarding experience;
- Go through the new Setup Wizard and make sure you can complete all the steps successfully. 

### Additional enhancements

In addition to the above, we have also included the following user-facing enhancements and bug fixes in WooCommerce 4.0:

**1) Updated “Country” Label to “Country / Region”.**
To test:
Verify that the country / region label is shown in the following instances:
* Checkout
* Admin order view
* Setup Wizard

![](https://cldup.com/TomqCb8Bg4.png)

**2) Changed the shipping options to not calculate until shipping address details are provided**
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


**3) Enhancements and extra information on order details**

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

**4) Old Setup Wizard shipping setup verification logic correction:**

To test:

- Set up a new site or remove your shipping set up on an existing site by removing shipping methods and zones via `WooCommerce / Settings / Shipping / Shipping zones`;
- Start the Setup Wizard. If you are testing on the new site and presented with the window that reads `Get your store up and running more quickly with our new and improved setup experience`, select `Continue with the old setup wizard`. If you are testing on the existing site, you can append `admin.php?page=wc-setup` to your site's URL to start the Setup Wizard. Your final URL should look as follows: `https://my-test-site.com/wp-admin/admin.php?page=wc-setup` - proceed with the old Setup Wizard by selecting `Continue with the old setup wizard` option. 
- On the `Shipping` setup step, select `Free Shipping` for the local shipping zone;
- Next, disable the toggle next to `Locations not covered by your other zones`. Your setup should look as follows:

![](https://cldup.com/L_7heJibg3.jpg)

- Click on the `Continue` button;
- You should be able to continue with Setup Wizard. 


**5) Increased range and precision for `min_price` and `max_price` in the product meta lookup table**


Previously the `Filter Products by Price` widget was not displaying the correct maximum price on the filter when the highest product price in the store was greater than 100,000,000.

To test: 

* Add or edit a product and set it's price to an amount greater than 100,000,000
* Add `Filter Products by Price` widget in shop sidebar and see the widget price range.
* Price range should have the correct maximum and minimum values.

![](https://cldup.com/6R7rVGCfhP.png) 


**6) Fix for duplicate webhook deliveries**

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