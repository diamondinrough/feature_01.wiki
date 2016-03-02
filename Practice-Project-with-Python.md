Before you dive into the Diamond in Rough, this a nice little project that you can practice on. It illustrates the interface between Wechat and the to-be-developed Web Site

The below instructions are based upon the Chinese version from YuCheng:  
https://github.com/Crazycheng/wechat  

# Setup Web Server
1. Spin up a Web server that is allow public access
1. One of quick option is to do that thru cloud offering, for example, Microsoft's AZURE. Microsoft offer free trial of their AZURE service. The below steps are for AZURE setup  
1. Access account.windowsazure.com and sign up for free trial  
1. Login to dashboard, select "New"   
![AZURE NEW](https://cloud.githubusercontent.com/assets/11450439/13134018/99c1edc0-d5b6-11e5-952d-da64ba2af4a7.png) 
1. Search "PHP Empty Web App" then follow the wizard to create one   
![AZURE NEW PHP](https://cloud.githubusercontent.com/assets/11450439/13134021/a284153c-d5b6-11e5-8fd9-c411e109da82.png)
1. After you created the Web App, go to Settings>Deployment Credentials to setup a FTP account 
![AZURE WEBAPP SETTINGS](https://cloud.githubusercontent.com/assets/11450439/13134022/a8156956-d5b6-11e5-9969-7d91cb531d54.png) 
1. Click "Get Published Profile" to download the info for FTP. The downloaded file is in XML file
1. Refer to http://blogs.msdn.com/b/kaushal/archive/2014/08/02/microsoft-azure-web-site-connect-to-your-site-via-ftp-and-upload-download-files.aspx if you have hardtime figuring out which part should be used for FTP
1. Make a note of the hostname of your Website 

# Configure Wechat public platform
1. Create a Wechat account if you haven't done so
1. Register a testing QRcode for Webchat public platform
1. Access http://mp.weixin.qq.com/debug/cgi-bin/sandbox?t=sandbox/login  
![Login](http://i4.tietuku.com/b5ad7160dee85181.png)
1. Click on the green registration button (in Chinese, see above button circled in read) 
1. A QRCode is going to pop up
1. Scan the QRCode with your Wechat to login
1. After you login, click modify as circled below
![setting](http://i4.tietuku.com/d15da7b7649c9aa9.png)
1. Make a note of the appID and appsecret, you will need them later on for your PHP page  
1. Input the hostname where the PHP code resides in
![URL](http://i4.tietuku.com/851c6208ac17a441.png)

# Modify PHP code
1. Two files: user_info.php and lib.php  
* For Chinese labels, you can use the source code from https://github.com/Crazycheng/wechat/tree/master/user_info  
* For English labels, you can get them from https://github.com/diamondinrough/practices/tree/master/wechatphp   
1. Unless you want to change the page layout, you only have to modify lib.php by replacing the value for appID and appsecret accordingly  
![lib.php](http://i4.tietuku.com/3127ebdbe2b3e690.png)
1. The values for the two fields should be available upon login to Wechat's public platform
![app id and secret](http://i4.tietuku.com/1d31d46f5af72ccd.png)
1. For more information on how to retrieve user information from Wechat, please visit https://mp.weixin.qq.com/advanced/wiki?t=home/index&id=mp1421140839&token=&lang=zh_CN     

# Upload PHP codes to your Web server
Two files: user_info.php and lib.php  
With AZURE, You can do this with any FTP client with the FTP account you created earlier, place the two php files under site/wwwroot

# Test
1. From Wechat, scan the testing QRCode that was available on the same page from where you retrieved the appID and appSecret
1. Access this from Wechat URL: https://open.weixin.qq.com/connect/oauth2/authorize?appid=wx337bf9978d09b6be&redirect_uri=http://zycac.sinaapp.com/user_info.php&response_type=code&scope=snsapi_userinfo&state=STATE#wechat_redirect
replace the value of appid (appid=wx337bf9978d09b6be) and redirect_url(redirect_uri=http://zycac.sinaapp.com/user_info.php) with yours accordingly
1. Afture you authorize the sandbox login, the URL will print out the information retrieved from the Wechat account that initiated access to the above URL
1. Have fun! 

# Rewrite the PHP code with Python
After you successfully make the PHP code work, try to rewrite it in Python  
Share your success story!  

Report any mistakes of the above steps, or suggest improvements to @Michelle