I included stripe in our project and implemented a simple payment system that handles the payment flow for commissions. See the website for more info: [Stripe Docs](https://stripe.com/docs/).
I set up a Stripe Account for this. The Login details are the following:

Email: REDACTED
Password: REDACTED

## How does it work

I made a frontend component called checkout that includes a button, that acts as a payment button. The user clicks the button and is then redirected to a payment screen provided by stripe. Behind the scenes, the payment request is sent to the backend to be authenticated (Payment Endpoint). The Endpoint then creates a stripe session and returns the session ID. After the Payment has been completed, the user is redirected to a specific url (this can be set in the checkout component in the frontend, same with unsucessfull payments).

Once the payment has gone through, Stripe will send a post request to the recieveWebhooks method in the Payment Endpoint. If the payment was sucessfull, the backend then handles the necessary logic to adjust/change the commission.

## Testing the feature

### Test environment info
There are several api keys which are provided by stripe. These are sandbox keys and therefore can be used for testing. The frontend globals file has the public api key of our Stripe account, while the private one is saved in the backend. Webhooks also require a special api key, which can be set on the stripe website. All of these are saved in the code, which definitly not best practise! (TODO: Save private keys as environment variables somewhere)

If you want to test the payment flow, use generated commission with name "commission that should be paid for" and use testing payment details: [Stripe testing](https://stripe.com/docs/testing). Because we do not have a functional public deployment, we need to use a local webhook to test our implementation. Before starting the application, you need to use the stripe CLI to set up a webhook. See more information here: [Webhooks docs](https://stripe.com/docs/webhooks/test)

### Set up test environment. 

1. Download Stripe CLI
2. Login into CLI using the login details above
3. Execute the following comand: `stripe listen --forward-to localhost:8080/api/v1/payments/webhook`
4. Copy the generated webhook secret (whsec_...) and insert it into webhookEndpointSecret field, which is located in the PaymentEndpoint
5. Have fun
