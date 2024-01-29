This is the technical writing portfolio of Paul Burciu.


# Sample Stripe API Documentation

## Introduction
   What is Stripe; What is API all about; Use this API for financial management of online stored money.

## How to connect to the Stripe API
   To connect to the Stripe API, use the base URL: https://api.stripe.com
   You have to register for an account on stripe.com, to be able to get full access.

## How to authenticate to the Stripe API
   Go there, obtain the API key.
   You can find several types of authentication, from which you choose "Bearer Token".
   An example of authentication is:
   https://api.stripe.com/v1/charges\-u 
   "Bearer sk_test_v0rQRqenSs7uso5uewLvjI7b00A9HmbCmN:"

## Requests and Responses of the Stripe API
   What are the requests you can use
   What can you expect as a response

   200 OK
   400 Bad Request

## Functionality
   What can you do using the Stripe API

   As a developer using the Stripe API you can:
   - check balance on a credit card
   - do refunds

### Balance
   You can use the balance request to find out what the available amount on credit card is

   `GET` operation is only possible for this request!

   End-point for this operation:

   `{{baseUrl}}/v1/balance`

#### Responses

   Responses will return standard code:

   Response Code: `200: OK`

   `{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "ron",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "ron",
            "source_types": {
                "card": 0
              }
          }
      ]
  }`

#### Parameters

`parameter1`: This is used when you do action1; type; optional/mandatory; do we have prefixed values; enter an example
