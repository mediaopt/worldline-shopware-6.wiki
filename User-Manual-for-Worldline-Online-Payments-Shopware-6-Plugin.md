

<nav>
  <ul>
    <li><a href="#section1">1. About the Plugin</a></li>
    <li><a href="#section2">2. Plugin Installation</a></li>
    <li><a href="#section3">3. Plugin Activation</a> 
    <li><a href="#section4">4. Plugin Configuration</a> 
    <li><a href="#section5">5. Payment Method Configuration</a> 
    <li><a href="#section6">6. Worldline Transaction Management</a> 
    <li><a href="#section7">7. Cronjobs (Automatic Cancellation and Capture)</a> 
    <li><a href="#section8">8. MOTO (Mail Order Telephone Order)</a> 
    <li><a href="#section9">9. Worldline Backoffice Configuration</a> 
    <li><a href="#section10">10. Support/Support Form</a> 
  </ul>
</nav>

![image](https://github.com/mediaopt/moptworldline/assets/138779501/193642f0-9d43-4ef8-8f58-e063aa28294b)
<p>Shopware 6 versions: from 6.1.0.0<br />
Plugin version: 1.0.0<br />
Plugin language : English / German</p>

<p><strong>This manual shows you step by step how to install the plugin into&nbsp;your online shop. Please test the installation and the configuration of the plugin on a test system before installing it in your live shop.</strong></p>


<h2 id="section1">1. About the Plugin</h2>

<p>The&nbsp;Worldline ePayments Shopware 6 plugin&nbsp;provides an opportunity to handle all payment methods, which are offered by Worldline ePayments.<br />
There are two default plugin flows of making a Worldline transaction:</p>

<ul>
	<li>Full redirect (one shop payment method for all Worldline payment methods)</li>
	<li>Single payment (available payment methods will be loaded via an API connection with Worldline and will be stored as separate shop payment methods)</li>
</ul>

<p>Functionality of the plugin covers the following basic features:&nbsp;</p>

<ul>
	<li>Secure payment in your online shop for your clients</li>
	<li>Full support of all available Worldline payment methods, including those that require line items (Klarna, Oney)</li>
	<li>MOTO (Mail Order Telephone Order)</li>
	<li>Transaction status check, payment capture, refunds, cancellations all possible to make by the merchant directly from the Shopware Backend</li>
	<li>All transaction operations can be done partially if the payment method in question supports them</li>
	<li>Worldline webhook guarantees that the changes made to a Worldline transaction in the Worldline Backoffice will be transmitted to the shop automatically</li>
	<li>A Worldline plugin cron-job allows you to automate the processing of a large number of payments and specify them to your needs</li>
</ul>

<p>For reference to the supported Worldline payment methods see:&nbsp;<a href="https://epayments.developer-ingenico.com/payment-methods/view-by-country/">https://epayments.developer-ingenico.com/payment-methods/view-by-country/</a></p>

<p>For all questions regarding your Worldline account see:&nbsp;<a href="https://epayments-support.ingenico.com/en/get-started/account-management/use-your-account">https://epayments-support.ingenico.com/en/get-started/account-management/use-your-account</a></p>

<h2 id="section2">2. Plugin Installation</h2>

<p>Before you start with the installation process, backup your database and your online shop. If you have concerns about installing the plugin, let this job be done by a professional, or feel free to contact us for help. Please, follow this instruction carefully for an undisturbed use.</p>

<ul>
	<li>Log in to your shop backend.</li>
	<li>Go to: <em>Extensions - M</em><em>y extensions - Apps - Upload extension / </em>or install the plugin via your Shopware Account<em>&nbsp;</em></li>
	<li>Click the button&nbsp;<em>Install the app.&nbsp;</em></li>
</ul>

<h2 id="section3">3. Plugin Activation</h2>

<p>Being in the <em>My extensions - App</em> directory activate the plugin by clicking the switch-on button.&nbsp;</p>

<h2 id="section4">4. Plugin Configuration</h2>

<p>To configure the plugin, click on <em>&quot;...&quot; - Configuration&nbsp;</em></p>

![image](https://github.com/mediaopt/moptworldline/assets/138779501/ad66bdb1-a64b-4de3-855d-6be84485148e)

<p>There you will see the following configuration fields for your Sandbox system (<b>select <i>Sandbox credentials</i></b>) or your live system (<b>select <i>Live credentials</i></b>), the following will focus on the live system, the sandbox configuration works the same way:&nbsp;</p>

![sc1](https://github.com/mediaopt/moptworldline/assets/138779501/e28916d1-714e-486a-939a-f3a838c6ed66)

<ul>
	<li>Live merchant Id: Your Worldline merchant ID</li>
	<li>Live API Key: Your Worldline API Key, configured in the Worldline backoffice, see Worldline Backoffice Configuration</li>
	<li>Live API Secret:&nbsp;Your Worldline API Secret, configured in the Worldline backoffice, see Worldline Backoffice Configuration</li>
</ul>

![sc2](https://github.com/mediaopt/moptworldline/assets/138779501/3ee84328-1f71-475d-beab-db3f5462d832)

<ul>
	<li>Live webhook key: Your webhook key, configured in the Worldline backoffice, see Worldline Backoffice Configuration</li>
	<li>Live webhook secret: Your webhook secret,&nbsp;configured in the Worldline backoffice, see Worldline Backoffice Configuration</li>
	<li>Live endpoint: host for the live endpoint that your Worldline/Ingenico account provides</li>
	<li>Live return URL: URL to be called when finalizing transaction</li>
</ul>

![sc3](https://github.com/mediaopt/moptworldline/assets/138779501/f607bd51-447b-4941-b626-38b2d9f786c5)

<ul>
	<li>Full redirect template name: a name for the template you wish to use with the full redirect method. It must be uploaded in your Worldline account, the plugin will refer to it by the name.</li>
	<li>Iframe template name: a name for the template you wish to use with the Iframe. It must be uploaded in your Worldline account, the plugin will refer to it by the name.</li>
	<li>is live mode: switch between live and test mode</li>
	<li>Test connection: test your API connection</li>
</ul>

![sc4paymentmethods](https://github.com/mediaopt/moptworldline/assets/138779501/f323bec9-729b-4ebd-bd30-ba3e5f2f6933)
![sc5](https://github.com/mediaopt/moptworldline/assets/138779501/4aedc7c6-eba6-4993-9adc-084956128eab)


<ul>
	<li>Payment methods: after choosing a channel, you will see a list of all payment methods that you have activated in your Worldline Backoffice. Default setting is full redirect, iframe and card tokens for all channels.</li>
	<li>Group cards: if you activate this setting, all cards payment methods in the full redirect will be grouped as a single payment method.</li>
	<li>Automatic Capture: cronjob configuration, it will look for&nbsp;the orders made in space of the specified time (not at all, immediately, 1 day, etc) and capture their payments. Direct sales are available under &quot;Immediately&quot;.&nbsp;</li>
	<li>Automatic Cancellation: cronjob configuration, it will look for the orders with the Worldline transaction status 0 (Created) and 46 (Redirected) and set their order status to &quot;Cancelled&quot;.&nbsp;0 and 46&nbsp;appear when a customer closed the payment page and did not try to complete the payment later on.&nbsp;&nbsp;</li>
	<li>Log level: choose between DEBUG, INFO and ERROR.</li>
</ul>

<h2 id="section5">5. Payment method configuration</h2>

<p>Now you need to activate your payment methods for your shop (channel). Default setting is that the full redirect method is activated for all channels. Each channel should be configured separately. As soon as you go to a specific channel, you will see a list of available single-payment methods, loaded through the API connection to your Worldline account&nbsp;- see below an example. Activate your preferred payment methods and click &quot;Save&quot;.</p>

<p>Note that once you activated a payment method here, you don&#39;t have to assign this payment method to a channel manually, the plugin does it for you - this also applies to deactivation.</p>

![sc4paymentmethods](https://github.com/mediaopt/moptworldline/assets/138779501/e41016c2-f57a-4a48-85c8-067e1f7b6c4d)


<p>Here, Worldline full redirect refers to&nbsp;a hosted checkout page, containing all Worldline payment methods. Worldline Iframe is a hosted tokenization page (a client must enter his credit card details in a loaded iFrame).<br />
Worldline saved card refers to activated or deactivated card tokenization (see below).<br />
All other payment methods refer to the hosted checkout page, but for each method separately.<br />
Note that you can rename the payment methods in the way you like.</p>

<p>Both for the hosted checkout and hosted tokenization the used card tokens are being saved as long as &quot;Save card&quot; checkbox has been checked by the customer:<br />

![image](https://github.com/mediaopt/moptworldline/assets/138779501/e9383b4f-761b-4680-8a9f-515fa7503e2b)


<p>so that upon a following order they appear as ready-to-choose payment methods:<br />

![image](https://github.com/mediaopt/moptworldline/assets/138779501/def4f61e-89d9-474e-bf5d-4fd3284c09f6)

<p>They can then be used interchangeably with Iframe and Full redirect. These tokens can also be deleted in the customer account area. Delete operation in the shop also deletes them on Worldline side.</p>

<p>Note that the tokens refer to a plugin payment method Worldline saved card:</p>

![image](https://github.com/mediaopt/moptworldline/assets/138779501/99a15f93-6661-49c6-b974-17f93bbcd5c9)

<p>Please keep it active if you wish to use it in your shop.</p>

<p>Now Worldline plugin is ready to be used by your shop clients.&nbsp;</p>

<ul>
</ul>

<h2 id="section6">6. Worldline Transaction Management</h2>

<p>Worldline plugin allows you to check, partially capture, refund and cancel transactions directly from your Backend. The partial operations can be done either itemwise,&nbsp;amountwise, or mixed. For each operation done you can see its status in the payment log. To get the up-to-date information, click on &quot;Check status&quot;.&nbsp;</p>

<p>We describe at first how to conduct partial operations <strong>itemwise</strong>.&nbsp;</p>

<p>Go to an order and at the end of the page you will find the Worldline transaction control:</p>

![image](https://github.com/mediaopt/moptworldline/assets/138779501/2833e300-ca63-4053-a4a9-9ffc1e027465)

<p>Depending on the transaction mode (direct sales/authorization), you will see either &quot;Captured&quot; or &quot;Pending capture&quot;.&nbsp;</p>

<p>If you wish to completely capture the order, choose all items in complete quantity (in the case above quantity is 2). In the amount field near the button &quot;Capture&quot; you will see the full amount. Now click &quot;Capture&quot;. The payment was captured.&nbsp;</p>

<p>If you wish to capture only certain items in certain quantity, choose these items in this quantity and click &quot;Capture&quot;. Only the amount corresponding to the chosen items will be captured. The captured items will be moved to the &quot;paid&quot; tab.&nbsp;</p>

<p>The same applies to the &quot;Cancel&quot; button, and the cancelled items are moved to the &quot;cancelled&quot; tab. Note: the Klarna payment method does not support partial cancellation.&nbsp;</p>

<p>After items are captured, they are available for refund in the same quantity as they are captured:&nbsp;</p>

![image](https://github.com/mediaopt/moptworldline/assets/138779501/1a2a9391-96a9-4de3-96cf-e9985f0c2c7f)

<p>Now you can do (partial) refund in the same way as for &quot;Capture&quot; and &quot;Cancel&quot;. The refunded items are moved to the &quot;refunded&quot; tab.&nbsp;</p>

<p>Further&nbsp;we describe how to conduct partial operations <strong>amount-wise.</strong></p>

<p>To achieve this, simply do not choose any items and operate directly the amount field near the &quot;Capture&quot; and &quot;Cancel&quot; buttons, in the example below an amount of 70 was entered instead of default 100:&nbsp;</p>

![image](https://github.com/mediaopt/moptworldline/assets/138779501/aa6c3e73-6b7a-4e7d-acfe-0b9d8bf5324a)

<p>Note that it is not possible to enter a sum, exceeding the order amount. Now click &quot;Capture&quot;, and the payment was processed:</p>

![image](https://github.com/mediaopt/moptworldline/assets/138779501/c24e0404-4068-4752-8951-f1f82142d2e7)

<p>The same applies to cancelling and refunding payments.&nbsp;</p>

<p>You can also do&nbsp;<strong>mixed</strong>&nbsp;partial operations: there you just combine itemwise and amountwise, and capture/cancel/refund for chosen items an amount that you want to capture/cancel/refund. Note that you are responsible for choosing an appropriate strategy for your case.&nbsp;</p>

<p>Thus, Worldline transaction control provides a very flexible tool for partial transactions operation.&nbsp;</p>

<h2 id="section7"> 7. Cronjobs (Automatic&nbsp;Cancellation and Capture)</h2>

<p>The following description refers to the usual <a href="https://developer.shopware.com/docs/guides/plugins/plugins/plugin-fundamentals/add-scheduled-task">procedure</a> of running cronjobs in your Shopware shop.</p>

<p>Usually scheduled tasks are registered when installing or updating your plugin. If you don&#39;t want to reinstall your plugin in order to register your scheduled task, you can also use the following command to achieve this: <code data-offset-key="29f1e1f200ee4ff681e4a24dcc88ea7e:1" data-slate-leaf="true">bin/console scheduled-task:register</code></p>

<p>In order to properly test your scheduled task, you first have to run the command <code data-offset-key="999c32a18e514f56a9fde9478d85f60e:1" data-slate-leaf="true">bin/console scheduled-task:run</code>. This will start the <code data-offset-key="999c32a18e514f56a9fde9478d85f60e:3" data-slate-leaf="true">ScheduledTaskRunner</code>, which takes care of your scheduled tasks and their respective timings. It will dispatch a message to the message bus once your scheduled task&#39;s interval is due.</p>

<p>Now you still need to run the command <code data-offset-key="60fe4f229f7d42168a9dad1b68d71243:1" data-slate-leaf="true">bin/console messenger:consume</code> to actually execute the dispatched messages. Make sure, that the <code data-offset-key="60fe4f229f7d42168a9dad1b68d71243:3" data-slate-leaf="true">status</code> of your scheduled task is set to <code data-offset-key="60fe4f229f7d42168a9dad1b68d71243:5" data-slate-leaf="true">scheduled</code> in the <code data-offset-key="60fe4f229f7d42168a9dad1b68d71243:7" data-slate-leaf="true">scheduled_task</code> table, otherwise it won&#39;t be executed. This is not necessary, when you&#39;re using the admin worker.</p>

<h2 id="section8">8. MOTO (Mail Order Telephone Order)</h2>

<p>The Worldline plugin supports creating MOTO orders, i.e. orders that are given either per email or via telefone, so that payment credentials are given to the shop manager directly and he executes the payment himself, operating in the shop admin panel.&nbsp;</p>

<p>Here we describe how you can conduct a payment for a MOTO order:&nbsp;</p>

<p>You start with creating an order via shopware admin panel (Orders &#8594; Add order).</p>

<p>Then you fill out all customer and order items relevant information and&nbsp;choose &quot;Worldline&quot; (Worldline full redirect) payment method as payment method for this order:</p>

![image](https://github.com/mediaopt/moptworldline/assets/138779501/a0e98a47-e093-4cf0-bc00-679f8179a3cc)

![image](https://github.com/mediaopt/moptworldline/assets/138779501/334d0e65-4362-4842-b41c-52ea0f2d0287)

<p>Now save the order and open it again, now at the bottom of the order page you can see the Worldline transaction control with the &quot;Pay for order&quot; button:</p>

![image](https://github.com/mediaopt/moptworldline/assets/138779501/c42cbc86-d996-4fe1-9406-40ee257367b7)

<p>If you click on it, you are sent to the Worldline hosted checkout page. Conduct a payment and go back to the order page, now you can see the usual Worldline transaction control:&nbsp;</p>

![image](https://github.com/mediaopt/moptworldline/assets/138779501/ff066abc-ab77-43fa-a09f-b1d4937b8b17)

<p>Now the payment was made, and you can process your MOTO order further with full support of partial operations.&nbsp;</p>

<h2 id="section9">9. Worldline Backoffice configuration</strong></h2>

<p>In your Worldline/Ingenico Backoffice, go to <em>Configuration - Technical Information - API Settings:</em>&nbsp;create an API Key, which you will need to enter in your Shopware Backend configuration.&nbsp;<br />
<br />
For configuration of the webhook, create a webhook key, and enter your webhook endpoint URL in the form:&nbsp;<a href="http://YOUR_SHOP_URL/worldline/payment/webhook">http://YOUR_SHOP_URL/worldline/payment/webhook</a>&nbsp;</p>

![Screenshot 2022-08-18 134848_2](https://github.com/user-attachments/assets/5c915267-7859-4d46-bbbc-117a1ba6c3f4)

<p>&nbsp;</p>
<h2 id="section10">10. Support/Support Form</h2>

<p>If you have any issues with the plugin, you can contact <b>support@mediaopt.de</b>. There is also an integrated support form in the plugin backend that you can use to contact us. </em></p>

![image](https://github.com/user-attachments/assets/45d6bbb3-4687-4873-beee-efba2407674d)

<p>Enter your <b>contact email</b> to receive any replies regarding your inquiry on this email.

Enter a **short message** describing any issues or recommendations you want to share.

You also have the option to **create an account for the development team** to access your shop backend (given that you have the rights to create another account).

Additionally, you can **attach the logs** and **download** them if you wish to do so.</em></p>



