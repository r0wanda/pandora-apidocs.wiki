# Optional requests
These methods are not necessary for normal use and my have unknown/telemetric uses. Some also have odd/unique properties such as path, name, and response type.

## radio-health
- Method: GET
- Endpoint: https://www.pandora.com/radio-health
- Required headers: None

The purpose of this is unknown, but a request is sent to it every 20 seconds under normal operation. The response is different from any other api response documented here.

### Response
- Type: HTML
- Details: Empty head and a body with the only content being "OK".

## sailthru.json
- Method: GET
- Endpoint: https://www.pandora.com/web-version/1.(xxx).0/sailthru.json
    - Replace (xxx) with any semi-recent or current version number.
- Optional search parameters
    - v: The current unix timestamp. Example: ?v=1700000000000
- Required headers: None

This could be related to the product [Marigold Engage by Sailthru](https://www.sailthru.com/). The timestamp should always be sent as the search parameter "v", but it is not explicitly required. This method is always used at startup, and possibly sent later at an unknown interval/event.

The version number in the url path is required, and as of writing, must be >= 244 and <= the current version (269). The difference between these is 25, which could indicate that it is only allowed for the last 25 versions. Minor versions other than 0 are not allowed, nor are major versions other than 1. If an incorrect version is provided, the status code will be **404**.

### Response
- Type: JSON
- Format:
```json
{
    "version": "1.xxx.0"
}
```
Where "1.xxx.0" is the version sent in the url path, **not** the most recent version.

## community/sso
- Method: POST
- Endpoint: https://www.pandora.com/community/sso
- Required search parameters
    - auth_token: The auth token
- Required cookies
    - csrftoken: The [csrftoken](https://6xq.net/pandora-apidoc/rest/#csrf-token-cookie)
- Required headers
    - X-CsrfToken: The csrftoken
    - X-AuthToken: The auth token
    - Content-Type: application/x-www-form-urlencoded

The purpose of this is unknown. This method is used once, at startup.

### Request body
- Type: urlencoded
- Details: An empty JSON object ("{}")

### Response
None

## JSON stats
JSON stats will have their own page in the future (TODO). Being a telemetry method, there are many possible request bodies which are hard to document.