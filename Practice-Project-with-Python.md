Before you dive into the Diamond in Rough, this a nice little project that you can practice on. It illustrates the interface between Wechat and the to-be-developed Web Site

The below instructions are based upon the Chinese version from YuCheng.

# Setup Web Server
1. Create a Wechat account if you haven't done so
1. Spin up a Web server that is allow public access
1. Created a PHP Web page on this Web server that you will later on used to receive Wechat info
1. You can use the source code from https://github.com/Crazycheng/wechat/tree/master/user_info
1. Take a note of this URL, you will need it later on  

# Configure Wechat public platform
1. Register a testing account for Webchat public platform
1. Access http://mp.weixin.qq.com/debug/cgi-bin/sandbox?t=sandbox/login  
![Login](http://i4.tietuku.com/b5ad7160dee85181.png)
1. Click on the green registration button (in Chinese, see above button circled in read) 
1. A QRCode is going to pop up
1. Scan the QRCode with your Wechat
1. After you login, click modify as circled below
![setting](http://i4.tietuku.com/d15da7b7649c9aa9.png)
1. Input the URL for the Web page you created earlier
![URL](http://i4.tietuku.com/851c6208ac17a441.png)
1. Modify the value for appID and appsecret accordingly in lib.php
![lib.php](http://i4.tietuku.com/3127ebdbe2b3e690.png)
1. The values for the two fields should be available upon login
![app id and secret](http://i4.tietuku.com/1d31d46f5af72ccd.png)

# Test
1. From Wechat, access this URL: https://open.weixin.qq.com/connect/oauth2/authorize?appid=wx337bf9978d09b6be&redirect_uri=http://zycac.sinaapp.com/user_info.php&response_type=code&scope=snsapi_userinfo&state=STATE#wechat_redirect
replace the value of appid and redirect_url accordingly
1. The URL will print out the information retrieved from the Wechat account that initiate access to the above URL
1. Have fun! 

# Rewrite the PHP code with Python
After you successfully make the PHP code work, try to rewrite it in Python  
Share your success story!  

Report any mistakes of the above steps, or suggest improvements to @Michelle

Please refer to the link below for the Chinese instructions of the practice project  
https://github.com/Crazycheng/wechat  