1. Ruby environment is required to use this SDK. If it's not available in your machine, go to [https://www.ruby-lang.org/en/downloads/](https://www.ruby-lang.org/en/downloads/) and install it.

2. In your GemFile include, `gem 'earnshark_sdk', '~> 0.2.1'`

3. To install our Earnshark's [RubyGem](https://rubygems.org/gems/earnshark_sdk) yourself, type the below code in your command prompt <br>`gem install earnshark_sdk`
<br> OR <br> you could type `bundle install` for the bundler to install all required gems in the exact version for you.

4. To initialize the object, you will be needing the product_ID and key. To obtain that go to the EarnShark Dashboard.
<br><br>&emsp;&emsp;&emsp;&emsp;&emsp;_**i.**_ Go to ‘API Integration’
<br><br>![](https://raw.githubusercontent.com/keshav1002/earnshark-sdk-js/master/SDK%20Images/1.png)
<br><br>&emsp;&emsp;&emsp;&emsp;_**ii.**_ Click on ‘Account Endpoint Integration’, and you will find the key and product_id available in the URL
<br><br>![](https://raw.githubusercontent.com/keshav1002/earnshark-sdk-js/master/SDK%20Images/2.jpg)
<br>(The Key goes beyond this screenshot, make sure to copy the whole thing)
<br><br><br> 

5. The license_ID and key could also be found in a similar manner.
The License ID and key can be found by logging in to your EarnShark dashboard and then,
<br><br>&emsp;&emsp;&emsp;&emsp;_**i.**_ Go to ‘License Settings’
<br><br>![](https://raw.githubusercontent.com/keshav1002/earnshark-sdk-js/master/SDK%20Images/3.png)
<br><br>&emsp;&emsp;&emsp;&emsp;_**ii.**_ Click the link button for the license you need
<br><br>![](https://raw.githubusercontent.com/keshav1002/earnshark-sdk-js/master/SDK%20Images/4.png)
<br><br>&emsp;&emsp;&emsp;&emsp;_**iii.**_ You will find the key and id available in the URL
<br><br>![](https://raw.githubusercontent.com/keshav1002/earnshark-sdk-js/master/SDK%20Images/5.png)
<br>(The Key goes beyond this screenshot, make sure to copy the whole thing)