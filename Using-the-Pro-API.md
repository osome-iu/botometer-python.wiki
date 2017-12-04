# Using the (paid) Pro API

By default, botometer-python is set up to use our [Free API](https://market.mashape.com/OSoMe/botometer). If you want higher ratelimits, you can sign up for our paid [Pro API](https://market.mashape.com/OSoMe/botometer-pro). To make use of the paid resource requires two small tweaks in the workflow: [authentication](#authentication) and [endpoint URL](#endpoint-url).

## Authentication

By default, Botometer uses **user authentication** when interacting with Twitter's API as it is the least restrictive and the ratelimit matches with Botometer's Free API: 180 requests per 15-minute window.
One can instead use Twitter's **application authentication** in order to take advantage of the higher ratelimit that matches our Pro API: 450 requests per 15-minute window. Do note the differences between user and app-only authentication found under the header "Twitter API Authentication Model" in [Twitter's docs on authentication](https://developer.twitter.com/en/docs/basics/authentication/overview/oauth).

To use app-only auth, just omit the `access_token` and `access_token_secret` in the `Botometer` constructor, e.g.:

```python
twitter_app_auth = {
    'consumer_key': 'xxxxx',
    'consumer_secret': 'xxxxxx',
}
bom = botometer.Botometer(mashape_key='xxxxxx',
                          **twitter_app_auth)
```

## Endpoint URL

By default, Botometer uses the [Free API endpoint](https://market.mashape.com/OSoMe/botometer#check-account). In order to use the [Pro API endpoint](https://market.mashape.com/OSoMe/botometer-pro#check-account), add the following line after creating the Botometer object:

```python
bom.api_url = 'https://botometer-pro.p.mashape.com/2/check_account'
```
