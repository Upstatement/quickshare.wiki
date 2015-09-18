Any customization of the content that gets shared takes the form of data attributes on the anchor tag. The values of the attributes do not have to be percent-escaped.

---
##Common
---

*The following attributes are available for all social media*

#####URL

* `data-qs-url="http://url"`

The url to share. The default is the value of `window.location.href`, the current window's URL, although it is highly recommended to override this value as it is better to have a descriptive, permanent URL used when sharing on social media.

#####Title

* `data-qs-title="title"`

The title of the content to share. This field is not always used by every service but it is recommended that it is defined. The default is `Sharing: `.

#####Suffix

* `data-qs-suffix="suffix"`

A string to append to the end of the URL. *Note*: that the URL will remove all trailing forward slashes from the URL before adding the suffix, and to add one to the beginning of the suffix if intended. If not specified, the URL will remain unchanged from the value of the `data-qs-url` attribute.

##### Target

* `target="value"`

This is a link tag attribute as [defined by W3C](http://www.w3schools.com/tags/att_a_target.asp) and tells the browser how the link should be opened (eg in a new window/tab). The possible relevant values for the attribute are:

* `_blank` - open link in new window or tab
* `_self` - open link in same window (default)

---
##Twitter
---

`data-qs-service="twitter"`

To share content on Twitter, Twitter exposes an endpoint to compose a tweet using the user's current logged-in account, with a fully customizable message.

####Attributes

##### Tweet Body

* `data-qs-tweet-body="message"`

The message you want to tweet. If not defined, it defaults to the value of the `data-qs-title` attribute. The shared URL will follow directly after the tweet.

##### Via Username

* `data-qs-via-username="username"`

The Twitter username intended as the account who linked the content. Will append "via @*username*" to the end of the tweet. Twitter handles resolving the username after the user posts the tweet. This parameter is optional, default is for it not to be included in the message.

##### Count Selector

* `data-qs-count-selector="selector"`

Specifying this attribute will trigger an Ajax GET request to get the number of times the URL has been tweeted. Note that this is a naive approach - support might end unexpectedly and it will only look for exactly the same URL (not different versions - `http://www.test.com`, `http://test.com`, and `http://www.test.com` are all different). The `selector` value is the CSS selector of the HTML element who's text value to manipulate.

---
##Facebook (sharing)
---
`data-qs-service="facebook-share"`

To share content on Facebook, QuickShare links to the Facebook share endpoint, which opens up a new post dialogue to share a link through the currently logged-in user's account. Facebook will automatically fill out the information (including thumbnail and blurb) using information gathered through its Open Graph web crawler, based on the shared URL. To learn how to optimize for Facebook's Open Graph, visit their ['Sharing Best Practices' guide](https://developers.facebook.com/docs/opengraph/howtos/maximizing-distribution-media-content/).

####Attributes

##### Count Selector

* `data-qs-count-selector="selector"`

Specifying this attribute will trigger an Ajax GET request to get the number of times the URL has been shared on Facebook (does not include likes/comments/etc). This approach uses a public Facebook API, but support might unexpectedly end. The `selector` value is the CSS selector of the HTML element who's text value to manipulate.

---
##Google Plus (sharing)
---
`data-qs-service="google-plus-share"`

To share content on Google Plus, QuickShare links to the Google Plus Share endpoint, which opens up a dialogue to share a link through the currently logged-in user's account. Google Plus will automatically fill out the snippet (thumbnail, etc) attached to the post based on the shared URL, using information gathered through its web crawler. To learn how to optimize for Google Plus's web crawler, visit their [snippet guide](https://developers.google.com/+/web/snippet/).

####Attributes

*no additional attributes*

---
##E-Mail
---
`data-qs-service="mailto"`

To share through e-mail, QuickShare currently relies on a native mail client to handle the sending of the email. Therefore the link will simply open up the default mail client installed on the client device, with a customizable set of fields already filled out. QuickShare uses the URI scheme `mailto`, which means the  tag will look like:

```html
<a href="mailto:receiver@gmail.com?body=message&subject=subject">
```
####Attributes

#####Mail Body

* `data-qs-mail-body="message"`

The body of the email. This defaults to the value of the `data-qs-title` attribute followed by a space, then the value of the `data-qs-url` attribute.

#####Subject

* `data-qs-subject="subject"`

The subject header of the email. This defaults to the value of the `data-qs-title` attribute.

#####Send To

* `data-qs-send-to="receiver@emailclient.com"`

The email address of the account to which to send the email. To add multiple addresses, simply have each address comma separated, such as in the example below.

`data-qs-send-to="one@example.com,two@example.com"`

---
##Reddit
---
`data-qs-service="reddit"`

Sharing on reddit will link to the submit portal for reddit, with the value of the `data-qs-url` attribute as the content link to be shared, and the value of the `data-qs-title` attribute as the title of the post.

####Attributes

##### Count Selector

* `data-qs-count-selector="selector"`

Specifying this attribute will trigger an Ajax GET request to get the number of upvotes the URL received on reddit. The `selector` value is the CSS selector of the HTML element who's text value to manipulate.

---
##Hacker News
---
`data-qs-service="hacker-news"`

Sharing on Hacker News will link to the submit portal for Hacker News, with the value of the `data-qs-url` attribute as the content link to be shared, and the value of the `data-qs-title` attribute as the title of the post.

####Attributes

##### Count Selector

* `data-qs-count-selector="selector"`

Specifying this attribute will trigger an Ajax GET request to get the number of points the URL received on Hacker News. The `selector` value is the CSS selector of the HTML element who's text value to manipulate.

---
##LinkedIn
---

`data-qs-service="linkedin"`

To share content on LinkedIn, LinkedIn exposes an endpoint to compose a share dialog using the user's current logged-in account, with a fully customizable message. *LinkedIn uses the `title` attribute as the title of the message*.

####Attributes

##### Summary

* `data-qs-summary="summary"`

The message body of the share dialog that will be published alongside the url.

##### Source

* `data-qs-source="source"`

The source where the content was originated from.

---
##Pinterest
---

`data-qs-service="pinterest"`

To share content on Pinterest, Pinterest exposes an endpoint to compose a pin using the user's current logged-in account, with a fully customizable message.

####Attributes

##### Image

* `data-qs-image="http://my-link-to-an-image"`

The image that will appear on the pin.

##### Description

* 'data-qs-description="description"`

A note or summary of the item being pinned.