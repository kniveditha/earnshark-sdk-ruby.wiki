+ On how to find your Key and product_id, check 'Getting Started' chapter.
+ Initialize the object before trying to call the SDK endpoints, check 'Getting Started' chapter on how to initialize.

***


# **Methods Available**

1.	Get Account Information
2.	Get License Information
3.	Get All Licenses Of Product
4.	Add New Subscription 
5.	Get Payment URL 
6.	Get Account Payments 
7.	Renew Subscription 

***
### **1. Get Account Information**
You can retrieve information about a particular account/subscription by using this method.
```ruby
account_id = "Your_account_ID"
accountInfo= earnshark.get_account_information(account_id)
puts accountInfo
```

###  **2. Get License Information**
You can retrieve information on a particular license, by the using this method.
```ruby
license_id = your_id #integer
license_token = 'your license token' 
get_license= earnshark.get_license_information( license_id, license_token )
puts get_license
```

### **3. Get All Licenses Of Product**
You can retrieve all the license data for a particular product, using this method.
```ruby
all_licenses= earnshark.get_all_licenses_of_product()
puts all_licenses
```

### **4. Add New Subscription**
You can add a new subscription to a product (creates a new user), using this method.
<br>Define your body;
```ruby
body = {`
            `:account => {`
                    `:name =>"Account Name",`
                    `:email => "Account@example.com",`
                    `:accountID => "12345678",`
                    `:start_date =>  "01/01/2016"`
                `},`
                `:license_id => 17,`
                `:enableNotifications => false,`
                `:sendInvoiceNow => true`
         `}
```
Pass your body into the SDK call
```ruby
addNewRes = earnshark.new_subscription(body)
puts addNewRes
```

### **5. Get Payment URL**
You can get the portal URL for a subscription(linked to PayPal), by using this method.
```ruby
redirect = 'http://app.earnshark.com' #include your redirect URL
payment_url= earnshark.get_payment_url(account_id, redirect)
puts payment_url
```

### **6. Get Account Payments**
You can get all the payment transactions associated with the account, by using this method. 
```ruby
acc_payments = earnshark.get_account_payments(account_id)
puts acc_payments
```

### **7. Renew Subscription**
Renew/Update a Subscription
```ruby
subscription_id = subscription_to_be_renewed #integer
new_license_id = license_id #integer

renew_subs= earnshark.renew_subscription( subscription_id, new_license_id )
puts renew_subs
```

_The subscription ID can be retrieved by calling the getAccountInformation method._

![image](https://github.com/kniveditha/earnshark-sdk-js/blob/master/license.PNG)