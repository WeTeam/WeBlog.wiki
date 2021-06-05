# Using ReCAPTCHA - Obsolete #

:exclamation: This documentation is for WeBlog 4.0.x and ealier. Is it not relevant to latest WeBlog releases.

WeBlog by default uses [MSCaptcha](http://www.mondor.org/captcha.aspx) for comment spam prevention. You may prefer to use [Google's reCAPTCHA](http://www.google.com/recaptcha) because of its security, for consistency with other CAPTCHA use on your site, or because you want to help digitize books.

Enabling reCAPTCHA with WeBlog can be accomplished in just a few steps:

1. In the Entry template's Standard Values, remove the SitecoreCaptcha sublayout
1. Add the reCAPTCHA sublayout to the `phBlogCommentForm` placeholder
1. Uncomment the reCAPTCHA settings in `WeBlog.config` and enter your reCAPTCHA keys (obtained from the [reCAPTCHA website](http://www.google.com/recaptcha))
1. Publish and test

You may also simply remove the !SitecoreCaptcha sublayout in order to disable CAPTCHA entirely (e.g. for an intranet).