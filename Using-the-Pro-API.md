# Using the (paid) Pro API

By default, botometer-python is set up to use our [Free API](https://market.mashape.com/OSoMe/botometer). If you want higher ratelimits, you can sign up for our paid [Pro API](https://market.mashape.com/OSoMe/botometer-pro). To make use of the paid resource requires two small tweaks in the workflow: [authentication](#authentication) and [endpoint URL](#endpoint-url).

## Example

```python
# App-only authentication
twitter_app_auth = {
    'consumer_key': 'xxxxx',
    'consumer_secret': 'xxxxxx',
}
# Pro API endpoint
botometer_api_url = 'https://botometer-pro.p.rapidapi.com'

bom = botometer.Botometer(botometer_api_url=botometer_api_url,
                          mashape_key='xxxxxx',
                          **twitter_app_auth)
```

## Authentication

By default, Botometer uses **user authentication** when interacting with Twitter's API as it is the least restrictive and the ratelimit matches with Botometer's Free API: 180 requests per 15-minute window.
One can instead use Twitter's **application authentication** in order to take advantage of the higher ratelimit that matches our Pro API: 450 requests per 15-minute window. Do note the differences between user and app-only authentication found under the header "Twitter API Authentication Model" in [Twitter's docs on authentication](https://developer.twitter.com/en/docs/basics/authentication/overview/oauth).

To use app-only auth, just omit the `access_token` and `access_token_secret` in the `Botometer` constructor (`twitter_app_auth` in the above example).

## Endpoint URL

By default, Botometer uses the [Free API endpoint](https://market.mashape.com/OSoMe/botometer#check-account). In order to use the [Pro API endpoint](https://market.mashape.com/OSoMe/botometer-pro#check-account), use the Botometer constructor's `botometer_api_url` keyword argument as in the above example.

## Version

App-only authentication was added in release 1.3. If you're having trouble, try updating your botometer package.
