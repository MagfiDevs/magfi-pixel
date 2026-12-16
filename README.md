# Magfi Pixel

Google Tag Manager (GTM) template for tracking ad clicks and conversions on your site. Sends events to the Magfi analytics backend.

## Supported Events

- Page view
- Purchase
- Lead
- Sign up
- Add to cart
- Custom event

## Features

- Click ID (`mgfclid`) parsing and cookie persistence
- Cross-session tracking with persistent visitor ID
- First-touch and last-touch attribution
- Google Consent Mode v2 support

## Setup

Install the template from the [Google Tag Manager Community Template Gallery](https://tagmanager.google.com/gallery/#/owners/MagfiDevs/templates/magfi-pixel):

1. In your GTM web container, go to **Templates** and click **Search Gallery** under **Tag Templates**
2. Search for "Magfi", select **Magfi Conversion Tracking Tag** and click **Add to workspace**
3. Go to **Tags**, create a new tag and choose **Magfi Conversion Tracking Tag** as the tag type
4. Enter your **Tracking ID**
5. Select the **Event type**
6. Add a trigger for the event and save the tag
7. **Publish** the container

## Cookies

| Cookie | Duration | Purpose |
|---|---|---|
| `mgfcid` | 30 days | Session ID |
| `mgfcid_cid` | 30 days | Click ID persistence |
| `mgfcid_uid` | 365 days | Persistent visitor ID |
| `mgfcid_fcid` | 365 days | First-touch click ID |

## License

Apache 2.0
