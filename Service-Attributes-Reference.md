Any customisation of the content that gets shared takes the form of data attributes on the anchor tag. The values of the attributes do not have to be percent-escaped.

---
###Common
---

*The following attributes are available for all social media*

#####URL

* `data-qs-url="http://url"`

The url to share. The default is the value of `window.location.href`, the current window's URL, although it is highly recommended to override this value as it is better to have a descriptive, permanent URL used when sharing on social media.

#####Title

* `data-qs-title="title"`

The title of the content to share. This field is not always used by every service but it is recommended that it is defined. The default is `Sharing: `.

##### Target

* `target="value"`

This is a link tag attribute as [defined by W3C](http://www.w3schools.com/tags/att_a_target.asp) and tells the browser how the link should be opened (eg in a new window/tab). The possible relevant values for the attribute are:

* `_blank` - open link in new window or tab
* `_self` - open link in same window (default)

---
###Twitter
---

`data-qs-service="twitter"`

To share content on Twitter, Twitter exposes an endpoint to compose a tweet using the user's current logged-in account, with a fully customisible message.

####Attributes

##### Tweet Body

* `data-qs-tweet-body="message"`

The message you want to tweet. If not defined, it defaults to the value of the `data-qs-title` attribute. The shared URL will follow directly after the tweet.

##### Via Username

* `data-qs-via-username="username"`

The Twitter username intended as the account who linked the content. Will append "via @*username*" to the end of the tweet. Twitter handles resolving the username after the user posts the tweet. This parameter is optional, default is for it not to be included in the message.

##### Count ID

* `data-qs-count-id="id"`

Specifying this attribute will trigger an Ajax GET request to get the number of times the URL has been tweeted. Note that this is a naive approach - support might end unexepectedly and it will only look for exactly the same URL (not different versions - `http://www.test.com`, `http://test.com`, and `http://www.test.com` are all different). The `id` value is the CSS ID of the attribute who's text value to manipulate, as in

```javascript
$(id).text(count);
```

---
###Facebook (sharing)
---
`data-qs-service="facebook-share"`

To share content on Facebook, QuickShare links to the Facebook share endpoint, which opens up a new post dialogue to share a link through the currently logged-in user's account. Facebook will automatically fill out the information (including thumbnail and blurb) using information gathered through its Open Graph web crawler, based on the shared URL. To learn how to optimize for Facebook's Open Graph, visit their ['Sharing Best Practices' guide](https://developers.facebook.com/docs/opengraph/howtos/maximizing-distribution-media-content/).

####Attributes

* `data-qs-count-id="id"`

Specifying this attribute will trigger an Ajax GET request to get the number of times the URL has been shared on Facebook (does not include likes/comments/etc). This approach uses a public Facebook API, but support might unexpectedly end. The `id` value is the CSS ID of the attribute who's text value to manipulate, as in

```javascript
$(id).text(count);
```

---
###Google Plus (sharing)
---
`data-qs-service="google-plus-share"`

To share content on Google Plus, QuickShare links to the Google Plus Share endpoint, which opens up a dialogue to share a link through the currently logged-in user's account. Google Plus will automatically fill out the snippet (thumbnail, etc) attached to the post based on the shared URL, using information gathered through its web crawler. To learn how to optimize for Google Plus's web crawler, visit their [snippet guide](https://developers.google.com/+/web/snippet/).

####Attributes

*no additional attributes*

---
###E-Mail
---
`data-qs-service="mailto"`

To share through e-mail, QuickShare currently relies on a native mail client to handle the sending of the email. Therefore the link will simply open up the default mail client installed on the client device, with a customisable set of fields already filled out. QuickShare uses the URI scheme `mailto`, which means the  tag will look like:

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