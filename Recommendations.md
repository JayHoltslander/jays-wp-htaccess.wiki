## Security
**1.** The best threat prevention I have found against bots is the option for "DENY NO REFERER REQUESTS" option located [here](https://github.com/JayHoltslander/jays-wp-htaccess/blob/master/.htaccess#L675). It's turned off by default so be sure to enable it by uncommenting it and changing "yourblog.com" to your actual website domain. This method: 
1. Is more effective than [putting a captcha on your wp-login](https://wordpress.org/plugins/login-recaptcha/) which many bots can get past. 
2. Isn't as obtrusive as [http auth](https://blogvault.net/password-protecting-wp-login-php-with-http-authentication/).
3. Isn't as [risky](https://www.rackaid.com/blog/wordpress-login/) as renaming your wp-admin or wp-login.

Use this in conjunction with a [captcha](https://wordpress.org/plugins/login-recaptcha/) and/or [2FA](http://www.wpbeginner.com/plugins/improve-wordpress-security-with-google-authenticator/).