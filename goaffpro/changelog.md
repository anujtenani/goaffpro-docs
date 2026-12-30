---
description: New Features & Updates
---

# Changelog

### December 2026

#### Tracking & Attribution Settings

A [tracking & attribution](admin-panel/settings/tracking-and-attribution.md) section has been added to the program settings, which lists the referral link and cookie settings below:

* Referral link
  * Default Referral Link
  * Referral Code Persistence
  * Auto Ref Linking
  * Multiple Referral Codes
  * Referral Link Style
  * Referral Link Identifiers
  * Generate Shortened Links
* Cookie
  * Cookie Duration
  * Remove Tracking After Order
  * Cart Based Tracking
  * Customer Cookie Consent
  * Affiliate Conflict Resolution
* Conversion Preference Order
* Rule Based Tracking
* Blocked IP/Origins
* Block Google Ads
* Click to Conversion Window
* Order Processing Delay

You can find these options in the Settings > Tracking & Attribution section.

<figure><img src="../.gitbook/assets/image (4107).png" alt=""><figcaption><p>Settings > Tracking &#x26; Attribution</p></figcaption></figure>

#### Payment Settings&#x20;

The [payment settings](admin-panel/settings/payments.md) section has been updated. Features like the W9 Form, T4A information, and invoices have been moved to the Payment settings.

You can check these in the Settings > Payments section.&#x20;

<figure><img src="../.gitbook/assets/image (4108).png" alt=""><figcaption><p>Settings > Payments section</p></figcaption></figure>

***

### November 2026

#### Sales Reporting update

The [sales reporting](../program-settings/advanced-settings/setup-sales-reporting.md) option has been updated, allowing you to set the volume calculations based on line items, commissionable line items, or commissionable product-qualified volume. You can also choose between default and qualified volume for commission calculation.

You can set this from the Settings > Advanced > Sale reporting section.&#x20;

<figure><img src="../.gitbook/assets/image (4103).png" alt=""><figcaption><p>Settings > Advanced > Sale reporting section</p></figcaption></figure>

#### Tracking Performance Update

The tracking performance feature has been updated. It now has two loading modes, App Embed and Super App Embed.

You can check this in Settings > Developer > Tracking Performance.

<figure><img src="../.gitbook/assets/image (4104).png" alt=""><figcaption><p>Settings > Developer > Tracking Performance section</p></figcaption></figure>

#### Captcha Integration

The captcha integration option has been updated. It now uses the Cloudflare Turnstile captcha by default. You also have the option now to set up custom Cloudflare Turnstile or Google reCAPTCHA for your affiliate portal signup and login pages.

You can set this from the Settings > Integrations > Captcha section.&#x20;

<figure><img src="../.gitbook/assets/image (4105).png" alt=""><figcaption><p>Settings > Integrations > Captcha section</p></figcaption></figure>

#### Shopify Hydrogen/Headless

Configure affiliate tracking for your [Shopify Hydrogen](../program-settings/integrations/shopify-hydrogen-headless-setup.md) or custom headless storefront.&#x20;

You can configure this from the Settings > Integrations > Hydrogen/Headless setup section.&#x20;

<figure><img src="../.gitbook/assets/image (4106).png" alt=""><figcaption><p>Settings > Integrations </p></figcaption></figure>

Copy the tracking code and add it inside the `<head>` tag of the index.html file in your Hydrogen (or headless) project.

<figure><img src="../.gitbook/assets/image (4109).png" alt=""><figcaption><p>Hydrogen / Headless Setup</p></figcaption></figure>

***

### October 2026

#### Affiliate Tax Withholding Rate

Set up a custom [withholding or tax deduction rate](../program-management/manage-affiliates/affiliate-profile-settings/set-affiliates-withholding-tax-rate.md) for individual affiliates in your program.

You can set this from the Affiliates > All Affiliates > Click on the affiliate's name to open their profile page > Settings > Tax ID section.

<figure><img src="../.gitbook/assets/Screenshot 2026-12-23 220846.png" alt=""><figcaption><p>Affiliates > All Affiliates > Click on the affiliate's name > Settings > Tax ID section</p></figcaption></figure>

#### Social Media Tracking&#x20;

Set up social media campaign tracking for your affiliates. You can set up campaigns with details such as deliverables, milestones, assets, and stats.

You can create campaigns from the Social Media > Campaigns section.

<figure><img src="../.gitbook/assets/image (4098).png" alt=""><figcaption><p>Social Media > Campaigns</p></figcaption></figure>

Here, you can set up and monitor the affiliate campaign.&#x20;

<figure><img src="../.gitbook/assets/image (4097).png" alt=""><figcaption><p>Setup &#x26; Monitor Campaign</p></figcaption></figure>

***

### September 2026

#### Affiliate Notification Email Logs

View the [email notification logs](https://docs.goaffpro.com/program-management/manage-affiliates/affiliate-profile-settings/set-affiliates-notification-preferences#affiliate-email-log) for affiliates to check the emails sent to them, along with the dates and times they were sent and delivered.

You can check this from the Affiliates > All Affiliates > Click on the affiliate's name to open their profile page > Settings > Notification Preferences section.

<figure><img src="../.gitbook/assets/Screenshot 2026-12-23 220842 (1).png" alt=""><figcaption><p>Affiliates > All Affiliates > Click on the affiliate's name > Settings > Notification Preferences section</p></figcaption></figure>

#### Program Analytics&#x20;

The Analytics tab now also displays data points such as:&#x20;

* Cost per new customer acquisition: Average cost to the company per new customer order in the program. (total cost to company/number of new customer orders)
* Average order value: Average order value of the sales made through affiliate referrals.
* Conversion rate: Average order value of the sales made through affiliate referrals.Percentage of total orders relative to total referrals. (number of orders/number of referrals \* 100)
* ROAS: Revenue generated based on the total cost to the company. (total revenue/total cost to company)

You can view these from the Analytics > Visits section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2026-12-23 220850.png" alt=""><figcaption><p>Analytics > Visits</p></figcaption></figure>

#### Sales Tab Update

The Sales tab has been updated. The "pending approval" table and "all sales" table have been combined into a single sales table. You can now view all the sales recorded using affiliate referrals here and filter them by affiliate name, status, order number, order type, and date.

You can check this from the Sales tab in your admin panel.&#x20;

<figure><img src="../.gitbook/assets/image (4096).png" alt=""><figcaption><p>Sales</p></figcaption></figure>

### August 2026

#### Give Commission Only for New Customers

The "Give commission only for new customers" option has been renamed to "Only record new customer purchases." It lets you set the program to only record new customer sales.

You can enable this from the Settings > General > Sales section.

<figure><img src="../.gitbook/assets/Screenshot 2026-11-11 184403421.png" alt=""><figcaption><p>Settings > General > Sales section</p></figcaption></figure>

#### Manager Account Portal

The manager account access portal has now been updated from app.goaffpro.com/manage to goaffpro.com/login&#x20;

You can log in at the goaffpro.com/login page > Select the "I manage programs for brands" option and access the dashboard.

<figure><img src="../.gitbook/assets/image (4031).png" alt=""><figcaption><p>Open goaffpro.com/login > Select "I manage programs for brands" > Access dashboard</p></figcaption></figure>

***

### July 2026

#### Shopify Buy Button Integration

Enable tracking for the [Shopify buy button](changelog.md#shopify-buy-button-integration) that is embedded on external sites.

You can enable this from the Settings > Integrations section. Once enabled, add the displayed tracking code to the pages with the embedded Shopify buy button.

<figure><img src="../.gitbook/assets/image (4024).png" alt=""><figcaption><p>Shopify Buy Button</p></figcaption></figure>

#### Secure Manager Access

Set up [secure access](changelog.md#secure-manager-access) to the GoAffPro admin panel exclusively for users with manager accounts. This will restrict direct app access through the Shopify admin panel. Only users with manager accounts will have the ability to log in to the admin panel via goaffpro.com/login.

You can enable it from the Settings > Extras > Manager only access section.

<figure><img src="../.gitbook/assets/image (4027).png" alt=""><figcaption><p>Secure Manager Access</p></figcaption></figure>

#### Referral & Coupon Option

The "Tracking Modes" section has now been updated and renamed as the "Referral & Coupon Options" section. It lets you enable options for affiliates to customize their referral code, coupon code, personal coupon, and display additional instructions in their dashboard.

You can set them in the Look and Feel > Affiliate Dashboard section.

<figure><img src="../.gitbook/assets/image (4026).png" alt=""><figcaption><p>Referral &#x26; Coupon Options</p></figcaption></figure>

***

### June 2026

#### Marketing CRM for Affiliates

Give your affiliates access to the [marketing CRM feature](../affiliate-email/setup-email-marketing-campaigns/enable-marketing-crm-for-affiliates.md), which allows them to manage contacts and send email campaigns from their dashboard.

You can configure this option from the Marketing > For Affiliates section.&#x20;

<figure><img src="../.gitbook/assets/image (3917).png" alt=""><figcaption><p>Marketing > For Affiliates</p></figcaption></figure>

After enabling it, affiliates can manage their contacts through the dashboard. They can also create and send email campaigns to their contacts or leads.

<figure><img src="../.gitbook/assets/image (3918).png" alt=""><figcaption><p>Affiliate Dashboard > Marketing Tools > Contacts</p></figcaption></figure>

***

### April 2026

#### Developer Section

A [developer section](admin-panel/settings/developer.md) has been added to the program settings, which has all the developer features listed below:

* Webhooks
* Access Tokens
* Debug Integration
* Custom Javascript
* Tracking performance

You can find this in the Settings > Developer section.

<figure><img src="../.gitbook/assets/image (3872).png" alt=""><figcaption><p>Settings > Developer</p></figcaption></figure>

#### Extras section&#x20;

The [account owner](../program-settings/extra-settings/transfer-account-ownership.md) and [two-factor authentication](../program-settings/extra-settings/setup-two-factor-authentication/) options have now been moved to the Extras section in the program settings.&#x20;

You can find these options in the Settings > Extras section.&#x20;

<figure><img src="../.gitbook/assets/image (3873).png" alt=""><figcaption><p>Settings > Extras</p></figcaption></figure>

***

### March 2026

#### Geo-Blocking Affiliate Signups

Set up [geo-restrictions](../program-settings/manage-affiliate-registrations/setup-geo-blocking-for-affiliate-registrations.md) for affiliate signups in your program by whitelisting or blacklisting countries.&#x20;

You can set this from the Settings > General > Affiliate Registrations section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2026-05-07 0107002.png" alt=""><figcaption><p>Settings > General > Affiliate Registrations > Setup Geo-Blocking</p></figcaption></figure>

#### Personal Coupon Configuration

Set up the [customer eligibility](../affiliate-coupons/setup-personal-coupons/automatically-generate-personal-coupons/set-customer-segment-for-personal-coupons.md) for personal coupons of affiliates.

You can set them from the Coupons > Personal Coupons > Click on Change > Setup Personal Coupons section.

<figure><img src="../.gitbook/assets/Screenshot 2026-05-07 0113294.png" alt=""><figcaption><p>Coupons > Personal Coupons > Click on Change > Customer Segments option</p></figcaption></figure>

***

### February 2026

#### Manager Account Access

The manager accounts option now allows you to [limit access](../program-settings/create-affiliate-program-manager/manager-account-accessibility.md) for managers to sections with read or write permissions.&#x20;

You can set this from the Settings > Extras > Manager accounts section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2026-05-07 0058192.png" alt=""><figcaption><p>Settings > Extras > Manager accounts > Limit manager access</p></figcaption></figure>

***

### January 2026

#### Default Sponsor

Set a [default sponsor](../multi-level-affiliate-network/enable-multi-level-marketing/set-default-sponsor.md) for the program so that any new affiliate who is not sponsored will automatically be placed under this affiliate as a downline.

You can set this from the Multi Level > Default Sponsor section.

<figure><img src="../.gitbook/assets/image (44).png" alt=""><figcaption><p>Multi Level > Default Sponsor</p></figcaption></figure>

***

### December 2025

#### Target Bonus&#x20;

The [target bonus](../affiliate-rewards/set-target-for-affiliates/) option now allows you to set the bonus as store credit for the affiliate upon completing the target objective.

You can set this from the Targets > Settings > Target Bonus section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2026-01-22 00064042.png" alt=""><figcaption><p>Targets > Settings > Target Bonus > Add a bonus</p></figcaption></figure>

***

### November 2025

#### Earnings Report

Enable affiliates to download a [payout earnings report](../affiliate-payments/settings/earnings-report-for-affiliates.md) from their dashboard in PDF format. It also lets you customize the earnings report template.&#x20;

You can enable the Earnings Report option from the Settings > Extras section.&#x20;

<figure><img src="../.gitbook/assets/image (3827).png" alt=""><figcaption><p>Settings > Extras > Earnings Reports</p></figcaption></figure>

After enabling it, affiliates can download their payout earnings report from the Payments section in their dashboard.&#x20;

<figure><img src="../.gitbook/assets/image (3830).png" alt=""><figcaption><p>Affiliate Dashboard > Payments</p></figcaption></figure>

#### Affiliate's Notification Preferences

The option to disable all email notifications for an affiliate has been added to the affiliate's notification preferences.

You can set this from the Affiliates > All Affiliates > Click on the affiliate's name to open their profile page > Settings > Notification Preferences section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-12-25 0139463.png" alt=""><figcaption><p>Affiliates > All Affiliates > Click on the affiliate's name > Settings > Notification Preferences section</p></figcaption></figure>

***

### October 2025

#### AI Tools

AI tools have been added to help affiliates and influencers enhance their online presence and optimize revenue potential.

* [Linkything](../affiliate-portal-customization/advanced-customization/enable-linkything-for-affiliates.md) is a tool for creating a link-in-bio landing page that hosts multiple links, allowing users to place a single URL in their social media profile bios.
* [Mirapage](../affiliate-portal-customization/advanced-customization/enable-mirapage-for-affiliates.md) is an AI-enhanced shop-the-look page builder for affiliates, enabling them to add curated products to their page.

You can enable them from the AI Tools tab for your affiliates.&#x20;

<figure><img src="../.gitbook/assets/image (52).png" alt=""><figcaption><p>AI Tools</p></figcaption></figure>

***

### September 2025

#### Shopping with Popup

Display a [shopping with popup](../affiliate-portal-customization/toolbars/setup-shopping-with-popup.md) to customers when they visit your store using an affiliate's referral link.&#x20;

You can enable this from the Look and Feel > Toolbars > Shopping with Popup section.&#x20;

<figure><img src="../.gitbook/assets/image (3814).png" alt=""><figcaption><p>Look and Feel > Toolbars > Shopping with Popup</p></figcaption></figure>

***

### August 2025

#### Chat Widget Integration

Integrate a [chat widget](../affiliate-portal-customization/advanced-customization/chat-widget-integration.md) into your affiliate portal. This will allow you to chat with your affiliates.&#x20;

You can integrate it by pasting the widget code (from the chat service) to the Look and Feel > Affiliate Dashboard > Custom JavaScript Code section.

<figure><img src="../.gitbook/assets/image (3794).png" alt=""><figcaption><p>Look and Feel > Affiliate Dashboard > Custom JavaScript Code section</p></figcaption></figure>

#### Click to Conversion Window

Set a [timeframe](../program-settings/tracking-and-attribution-settings/set-click-to-conversion-window.md) during which a referred customer must make a purchase for the affiliate to receive credit for that sale. It can help prevent fraud, such as cookie stuffing on the order confirmation page through browser extensions.

You can set it from the Settings > Advanced > Click to Conversion window section.

<figure><img src="../.gitbook/assets/image (92).png" alt=""><figcaption><p>Settings > Advanced > Click to Conversion window</p></figcaption></figure>

Here, you can set the minimum and maximum time.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-09-17 1329582.png" alt=""><figcaption><p>Update the click to conversion window</p></figcaption></figure>

#### Tracking Performance

Optimize the referral tracking performance of your affiliate program. It lets you improve your store's performance by caching script files and decreasing server load.

You can set this from the Settings > Advanced > Tracking Performance section.

<figure><img src="../.gitbook/assets/image (93).png" alt=""><figcaption><p>Settings > Advanced > Tracking Performance</p></figcaption></figure>

#### Block Google Ads Update

The [Block Google Ads](../program-settings/tracking-and-attribution-settings/block-commission-from-google-ads.md) feature has been updated. It now lets you set sales made through Google ad clicks to a pending sale status or to ignore ad clicks.&#x20;

You can set this from the Settings > Advanced > Block Google Ads section.

<figure><img src="../.gitbook/assets/image (94).png" alt=""><figcaption><p>Settings > Advanced > Block Google Ads</p></figcaption></figure>

***

### July 2025

#### Automatic Coupons Configuration&#x20;

Set up the [customer eligibility](../affiliate-coupons/setup-referral-coupons/automatically-generate-coupons/set-customer-segment.md) and [minimum cart quantity](../affiliate-coupons/setup-referral-coupons/automatically-generate-coupons/set-minimum-cart-quantity.md) for affiliate coupons.&#x20;

You can set them from the Coupons > Automatic Coupons > Click on Change > Advanced section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-15 1716353.png" alt=""><figcaption><p>Coupons > Automatic Coupons > Click on Change > Advanced section</p></figcaption></figure>

#### Hyper Wallet Integration

Make payments to affiliates from within GoAffPro using Hyperwallet.&#x20;

You can integrate it from the Settings > Integrations > Hyperwallet section.&#x20;

<figure><img src="../.gitbook/assets/image (119).png" alt=""><figcaption><p>Settings > Integrations > Hyperwallet section</p></figcaption></figure>

***

### June 2025

#### Bulk Tools Feature

Use bulk tools to perform [bulk operations](../program-settings/extra-settings/use-bulk-tools.md) such as importing or updating sales, commissions, affiliates, coupons, and customers in your affiliate program.

You can enable the Bulk Tools option from the Settings > Extras section.&#x20;

<figure><img src="../.gitbook/assets/image (98).png" alt=""><figcaption><p>Settings > Extras > Bulk Tools</p></figcaption></figure>

After this, go to the Bulk Tools tab in your admin panel.

<figure><img src="../.gitbook/assets/image (112).png" alt=""><figcaption><p>Bulk Tools</p></figcaption></figure>

#### Notification Language Preference

Preferred language option has been added to the affiliate's notification preferences, ensuring that email notifications are sent to the affiliate in this language.

You can set this from the Affiliates > All Affiliates > Click on the affiliate's name to open their profile page > Settings > Notification Preferences section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-15 1852354.png" alt=""><figcaption><p>Affiliates > All Affiliates > Click on the affiliate's name > Settings > Notification Preferences section</p></figcaption></figure>

#### Declare VAT Exemption

Allow affiliates to declare VAT exemption on their commission payouts.

You can enable it from the Settings > Payments > Withholding Tax/Retention Tax/TDS/VAT section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-15 1853542.png" alt=""><figcaption><p>Settings > Payments > Withholding Tax/Retention Tax/TDS/VAT section</p></figcaption></figure>

***

### May 2025 <a href="#m_-2072715249813402738m_3958914691557586224gmail-may-2025" id="m_-2072715249813402738m_3958914691557586224gmail-may-2025"></a>

#### SPF Record <a href="#m_-2072715249813402738m_3958914691557586224m_314797387393480398gmail-march-2025" id="m_-2072715249813402738m_3958914691557586224m_314797387393480398gmail-march-2025"></a>

Create an [SPF record](../affiliate-email/set-notification-email-address/create-spf-record.md) to verify the authenticity of emails from your domain. This ensures that they are not marked as spam by the recipient's email provider.

You can create it from the Settings > Notifications > From Email section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-22 203630.png" alt=""><figcaption><p>Settings > Notifications > From Email section</p></figcaption></figure>

#### Customize Affiliate Referral Link <a href="#m_-2072715249813402738m_3958914691557586224m_314797387393480398gmail-march-2025" id="m_-2072715249813402738m_3958914691557586224m_314797387393480398gmail-march-2025"></a>

The referral link customization window has been updated. It now allows you to disable the referral link, change the landing page, customize the referral code, and shorten the link.

You can set this from the Affiliates > All Affiliates section. After this, click on the affiliate's name to open their profile page > Referral Link option.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-22 204835.png" alt=""><figcaption><p>Affiliates > All Affiliates > Click on the affiliate's name > Referral Link option</p></figcaption></figure>

#### Affiliate Gifts <a href="#m_-2072715249813402738m_3958914691557586224m_314797387393480398gmail-march-2025" id="m_-2072715249813402738m_3958914691557586224m_314797387393480398gmail-march-2025"></a>

Set up [gifts for affiliates](../affiliate-coupons/setup-gifts-for-affiliates/) by creating a gift template and assigning it to them. Affiliates can redeem these gifts directly from their dashboard. You also have the option to set up gifts for group affiliates.&#x20;

You can set up gifts from the Coupons > Gifts section.&#x20;

<figure><img src="../.gitbook/assets/image (3797).png" alt=""><figcaption><p>Coupons > Gifts</p></figcaption></figure>

***

### April 2025

#### Affiliate Payment Settings

The affiliate payment settings section has been updated. All payment settings, such as payment method, minimum payout amount, and commission hold time, are now located in the same section.

You can go to the Affiliates > All Affiliates section. Then, click on the affiliate's name to open their profile page. Next, go to Settings > Payment Settings section > click on Edit.

<figure><img src="../.gitbook/assets/image (3798).png" alt=""><figcaption><p>Affiliates > All Affiliates > Click on the affiliate's name > Affiliate Profile > Settings > Payment Settings</p></figcaption></figure>

Here, you can set up the payment method and details, minimum payout amount, and commission hold time for the affiliate. &#x20;

<figure><img src="../.gitbook/assets/image (3801).png" alt=""><figcaption><p>Payment Settings</p></figcaption></figure>

***

### March 2025

#### Coupon Template for Group

Set up [coupon templates](../affiliate-commissions/create-commission-groups-for-affiliates/group-configuration/set-coupon-template.md) for affiliate groups to configure different coupons for each group.

You can set it from the Groups > Edit Group > Group Configuration > Customer discount option.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-22 225535.png" alt=""><figcaption><p>Groups > Edit Group > Group Configuration > Customer discount section</p></figcaption></figure>

#### &#xD;Welcome Email for Group

Set up a [custom welcome email](../affiliate-commissions/create-commission-groups-for-affiliates/group-configuration/set-welcome-email.md) for the affiliate group. When affiliates register and are added to this group, they will receive the welcome email.

You can set it from the Groups > Edit Group > Group Configuration > Other Configuration option.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-22 225715.png" alt=""><figcaption><p>Groups > Edit Group > Group Configuration > Other configuration</p></figcaption></figure>

Here, you can select the custom email.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-22 2257304.png" alt=""><figcaption><p>Select the custom email</p></figcaption></figure>

#### &#xD;Custom Email Notification

Create [custom email notification](../affiliate-email/set-email-notifications-for-affiliates/create-custom-email-notifications.md) templates for affiliates. These notifications can be used for automations or as custom welcome emails for groups.

You can create these custom email templates from Settings > Notifications > Affiliate's Notifications > Customize Template > New Customer Notifications.

<figure><img src="../.gitbook/assets/Screenshot 2025-08-22 2308453.png" alt=""><figcaption><p>Settings > Notifications > Affiliate's Notifications Customize Template > Custom notification</p></figcaption></figure>

#### &#xD;Invoices Update

The invoice feature now lets you create multiple invoice templates.&#x20;

You can create them from Settings > Extras > Invoices > New Invoice template.&#x20;

<figure><img src="../.gitbook/assets/image (3796).png" alt=""><figcaption><p>Settings > Extras > Invoices > New Invoice template</p></figcaption></figure>

***

### February 2025

#### Disable Commission on Self Referral

The "Disable Commission for Self Referral" option has been renamed to "Do not record personal purchases." This allows you to prevent affiliates from earning commissions on their own purchases in the store.

You can enable this from the Settings > General > Sales section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-29 2010284.png" alt=""><figcaption><p>Settings > General > Sales section</p></figcaption></figure>

***

### January 2025

#### 1099-NEC form

Generate and issue the [1099-NEC form](../affiliate-payments/settings/w9-form-for-affiliates/generate-1099-nec-form-for-affiliates.md) for your affiliates for your tax filings.&#x20;

You can generate them from the Settings > Extras > W9 Form section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-29 2221584.png" alt=""><figcaption><p>Settings > Extras > W9 Form</p></figcaption></figure>

Here, you generate the 1099-NEC form for the eligible affiliates in your program.&#x20;

<figure><img src="../.gitbook/assets/image (95).png" alt=""><figcaption><p>1099 NEC Generator</p></figcaption></figure>

#### Social Media Campaign Tracking

Track the performance of social media campaigns and posts made by affiliates using the social media campaign tracking option.&#x20;

You can enable the Bulk Tools option from the Settings > Extras section.&#x20;

<figure><img src="../.gitbook/assets/image (96).png" alt=""><figcaption></figcaption></figure>

After this, go to the Social Media tab in your admin panel. Here, you can set up campaign tracking for your affiliates.&#x20;

<figure><img src="../.gitbook/assets/image (97).png" alt=""><figcaption><p>Campaigns</p></figcaption></figure>

#### Commission on Subscription Renewals

Give commissions to affiliates on subscription renewals of customers.&#x20;

To enable this, go to the Settings > Advanced > Conversion Preference Order section.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-08-29 223752.png" alt=""><figcaption><p>Settings > Advanced > Conversion Preference Order</p></figcaption></figure>

***

### December 2024

#### Configure Cookie Consent

Set up the loading of the tracking code according to the customer's cookie consent preference.&#x20;

You can set this from the Settings > Advanced > Custom cookie consent section.

<figure><img src="../.gitbook/assets/image (99).png" alt=""><figcaption><p>Settings > Advanced > Customer cookie consent</p></figcaption></figure>

#### Referral Link Settings

The [Referral Link settings](../program-settings/referral-link-configuration/) have been updated. The following options are now consolidated under a single section:

* Default Referral Link
* Auto ref linking
* Multiple Referral Codes
* Referral Link Style
* Referral Link Identifiers

You can set them from the Settings > Advanced > Referral Link section.&#x20;

<figure><img src="../.gitbook/assets/image (100).png" alt=""><figcaption><p>Settings > Advanced > Referral Link section</p></figcaption></figure>

***

### November 2024

#### Store Credit Redemption at Checkout

Allows your affiliates to redeem their pending payment as store credit at the store checkout.

You can set this from the Settings > Payments > Supported Payment Methods section > Enable the "Show in checkout page" option.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-09-17 135941.png" alt=""><figcaption><p>Settings > Payments > Supported Payment Methods section</p></figcaption></figure>

#### Prevent Indexing of Affiliate Portal

Prevent search engines from indexing your affiliate portal pages.&#x20;

You can enable this from the Look and Feel > Store Profile > Prevent Indexing section.

<figure><img src="../.gitbook/assets/image (91).png" alt=""><figcaption><p>Look and Feel > Store Profile > Prevent Indexing</p></figcaption></figure>

***

### October 2024

#### Coupon Templates

Create [coupon templates](../affiliate-coupons/setup-referral-coupons/create-coupon-templates.md) with custom configurations and assign coupons to affiliates using those templates.&#x20;

You can create the coupon template from the Coupons > Automatic Coupons > Create coupon template option.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-09-17 2218194.png" alt=""><figcaption><p>Coupons > Automatic Coupons > Create coupon template</p></figcaption></figure>

Here, you can create the coupon template and then [assign coupons](https://docs.goaffpro.com/affiliate-coupons/setup-referral-coupons/create-coupon-templates#assign-coupon-to-the-affiliate) to affiliates using that template.

<figure><img src="../.gitbook/assets/image (89).png" alt=""><figcaption><p>Create coupon template</p></figcaption></figure>

#### Personal Coupon Templates

Create [personal coupon templates](../affiliate-coupons/setup-personal-coupons/create-personal-coupon-templates.md) with custom configurations and assign personal coupons to affiliates using those templates.&#x20;

You can create the coupon template from the Coupons > Personal Coupons > Create coupon template option.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-09-17 2223544.png" alt=""><figcaption><p>Coupons > Personal Coupons > Create coupon template</p></figcaption></figure>

#### Affiliate Manager

Give a user [account access](../program-management/manage-affiliates/affiliate-profile-settings/set-affiliate-manager.md) to the dashboard of other affiliates.&#x20;

You can set this from the Affiliates > All Affiliates section. Click on the affiliate's name to open their profile page. Next, go to the Settings > Manage other affiliates section.

<figure><img src="../.gitbook/assets/image (3812).png" alt=""><figcaption><p>Affiliates > All Affiliates > Click on the affiliate's name > Affiliate Profile > Settings > Manage other affiliates</p></figcaption></figure>

When this account user logs into their dashboard, they can select the affiliate account they wish to access. The account you provide access to will not have its own dashboard; instead, it will function as a manager for other affiliate accounts.

<figure><img src="../.gitbook/assets/image (3813).png" alt=""><figcaption><p>Affiliate account access</p></figcaption></figure>

***

### September 2024

#### Post Checkout Popup Update (Shopify)

To enable the Post Checkout Popup in Shopify stores, merchants must now integrate the [post checkout popup block](../how-tos/setup-post-checkout-popup/shopify-popup-integration.md) into the thank you page.&#x20;

You can do this from the Shopify admin panel > Online Stores > Theme > Customize. Here, go to the Checkout and new customer accounts page > Thank you page > Add app block > Select Post Checkout Popup block.&#x20;

<figure><img src="../.gitbook/assets/image (83).png" alt=""><figcaption><p>Shopify admin panel > Online Stores > Theme > Customize > Checkout &#x26; new customers > Thank you > Add block > Post Checkout Popup</p></figcaption></figure>

#### Share A Cart&#x20;

Allow customers and affiliates to create and share cart links, enabling them to share links to pre-filled carts with others.

You can set this up from Look and Feel > Toolbars > Share A Cart option. You will need to add the [share a cart block](../affiliate-portal-customization/toolbars/setup-share-a-cart-button.md) to the cart page in your store theme.&#x20;

<figure><img src="../.gitbook/assets/image (84).png" alt=""><figcaption><p>Look and Feel > Toolbars > Share A Cart</p></figcaption></figure>

#### Mandatory W9 form Requirement for Affiliates

Make it [mandatory for affiliates](../affiliate-payments/settings/w9-form-for-affiliates/mandatory-w9-form-requirement-for-affiliates.md) to complete the W9 form, required for tax filing purposes.&#x20;

You can set this from the Look and Feel > Affiliate Dashboard > Dashboard Tabs > Edit Form. Create a W9 form profile field > Set it as required > Enable the "Disable dashboard access until the profile is completed" option.&#x20;

<figure><img src="../.gitbook/assets/image (85).png" alt=""><figcaption><p>Mandatory filling out of the W9 form</p></figcaption></figure>

***

### August 2024

#### Zendesk SSO

The Zendesk SSO integration allows logged in affiliates access to your zendesk helpdesk in their dashboard.&#x20;

You can integrate this from the Settings > Integrations > Zendesk SSO section.&#x20;

<figure><img src="../.gitbook/assets/image (77).png" alt=""><figcaption><p>Settings > Integrations > Zendesk SSO</p></figcaption></figure>

#### Recruit Feature

The recruit option allows you to [find and recruit influencers](../how-tos/recruiting-affiliates/recruit-influencers.md) for your affiliate program. It helps you locate influencers within your niche, region, or category and lets you invite them to join your program.

You can go to the Recruit tab and search for influencers to invite from there.&#x20;

<figure><img src="../.gitbook/assets/image (78).png" alt=""><figcaption><p>Recruit</p></figcaption></figure>

***

### July 2024

#### Multi Level Commission Rules for Affiliate Groups

Set up rules to decide how multi-level commissions will be distributed for sales to group affiliates.

You can set this from the Groups > Edit Group > MLM Product commissions section > Create new rule.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-10-22 223717 (1).png" alt=""><figcaption><p>Groups > Edit Group > MLM Product commissions</p></figcaption></figure>

Here, you can [select the rule](../affiliate-commissions/create-commission-groups-for-affiliates/set-multi-level-commission-rules-for-group.md) and set the level rate for it.&#x20;

<figure><img src="../.gitbook/assets/image (76).png" alt=""><figcaption><p>Select the rule > Set the level commission</p></figcaption></figure>

***

### May 2024

#### Digital Assets for Affiliates

Upload [digital assets](https://docs.goaffpro.com/program-management/upload-digital-assets-for-affiliates) such as files, links, and articles for your affiliates. They can access these assets from their dashboard and utilize them for promotions.

You can go to the Digital Assets tab and upload assets from there.

<figure><img src="../.gitbook/assets/image (53).png" alt=""><figcaption><p>Digital Assets</p></figcaption></figure>

#### Dynamic Coupons

Set up [dynamic coupons](https://docs.goaffpro.com/affiliate-coupons/enable-dynamic-coupons) for affiliates that generate unique codes automatically. When a customer clicks an affiliate link, the coupon is applied to their cart. The codes are valid for a set period and refresh automatically, helping to prevent coupon leaks.

You can enable this from the Coupons > Dynamic Coupons section.

<figure><img src="../.gitbook/assets/image (54).png" alt=""><figcaption><p>Coupons > Dynamic Coupons</p></figcaption></figure>

***

### April 2024

#### Product Purchase Membership Plan

The membership plan feature can now be set up with a [product purchase](https://docs.goaffpro.com/program-settings/extra-settings/setup-membership-plans/setup-product-purchase-plan) option for affiliates. This allows affiliates to purchase a product that you choose for their membership in your affiliate program.&#x20;

You can create the plan from Membership Plans > New Payment Plan > Select the "One time product purchase" plan type.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-12-31 1750404.png" alt=""><figcaption><p>Membership Plans > New Payment </p></figcaption></figure>

***

### March 2024

#### Automatic Coupons Configuration&#x20;

For affiliate coupons, you can now set up the [discount combination](https://docs.goaffpro.com/affiliate-coupons/setup-referral-coupons/automatically-generate-coupons/set-coupons-to-combine) settings and [apply them to subscriptions](https://docs.goaffpro.com/affiliate-coupons/setup-referral-coupons/automatically-generate-coupons/enable-coupons-to-apply-to-subscriptions).

You can set them from the Coupons > Automatic Coupons > Click on Change > Advanced section.

<figure><img src="../.gitbook/assets/Screenshot 2025-12-31 1756142.png" alt=""><figcaption><p>Coupons > Automatic Coupons > Click on Change > Advanced section</p></figcaption></figure>

***

### January 2024

#### Assign Coupons to Affiliates

The process for [assigning coupons](https://docs.goaffpro.com/affiliate-coupons/assign-coupon-to-affiliate) to affiliates has been updated for improved clarity. You now have clearer options for assigning coupons, whether you want to create a new coupon code in your store or use an existing store coupon to assign to an affiliate.

You can assign coupons to affiliates from Coupons > Coupon Based Commissions > Assign coupon to affiliate.&#x20;

<figure><img src="../.gitbook/assets/Screenshot 2025-12-31 180527.png" alt=""><figcaption><p>Coupons > Coupon Based Commissions > Assign coupon to affiliate</p></figcaption></figure>
