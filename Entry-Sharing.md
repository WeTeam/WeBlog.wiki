# Entry Social Sharing #

WeBlog currently comes with two components that can be used for social sharing of blog entries. One is based on [AddThis](http://www.addthis.com/), the other on [ShareThis](http://sharethis.com/). The widget style of each is preset. At this time, if you wish to use an alternate widget style, we recommend creating your own social sharing Sublayout based on the existing.

## AddThis ##

AddThis is usable without an account, and is enabled by default.

[[addthis.png]]

Creating an AddThis account provides you with useful analytics on sharing activity. To setup an AddThis account with WeBlog:

1. [Register for an AddThis account](https://www.addthis.com/register)
1. While signed in to AddThis, go into your Account Settings.
1. Navigate to your Profiles.
1. Grab the Profile ID you wish to use.
1. Set the `WeBlog.AddThisAccountName` setting in `WeBlog.Config` to your Profile ID.

[[addthis_profileid.png]]

## ShareThis ##

A ShareThis component is available, but requires a ShareThis account.

[[sharethis.png]]

To use ShareThis:

1. [Sign up for a ShareThis account](http://sharethis.com/register)
1. Go into the My Account area.
1. Copy your Publisher ID.
1. Set the `WeBlog.ShareThisPublisherID` setting in `WeBlog.Config` to the publisher ID.
1. In the Entry template's Standard Values, remove the ShareEntry-AddThis sublayout.
1. Add the ShareEntry-ShareThis sublayout to the `phBlogBelowEntry` placeholder.

[[sharethis_publisherid.png]]
