# Rate Limiting

Guidebook enforces a global rate limit across all Open API endpoints. An account is allowed 10000 requests per day. If exceeded, any further requests will return a 429 response.

To retrieve information on your rate limit and remaining request count, you can query the following endpoint:

`GET https://builder.guidebook.com/open-api/v1.1/rate-limit/`
