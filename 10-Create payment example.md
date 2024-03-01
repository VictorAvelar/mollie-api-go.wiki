# Create a new payment

```go
package main

import (
 "context"
 "log"

 "github.com/VictorAvelar/mollie-api-go/v4/mollie"
)

func main() {
 config := mollie.NewAPITestingConfig(true)

 client, err := mollie.NewClient(nil, config)
 if err != nil {
  log.Fatal(err)
 }

 ctx := context.Background()

 response, payment, err := client.Payments.Create(ctx, createPayment(), &mollie.PaymentOptions{
  Include: []mollie.IncludeValue{mollie.IncludeQrCode},
 })
 if err != nil {
  log.Fatal(err)
 }

 log.Println(response.Body)
 log.Println(payment)
}

func createPayment() mollie.CreatePayment {
 return mollie.CreatePayment{
  Description:                     "example payment",
  RedirectURL:                     "https://example.com/redirect",
  CancelURL:                       "https://example.com/cancel",
  WebhookURL:                      "https://example.com/webhook",
  RestrictPaymentMethodsToCountry: "NL",
  Amount: &mollie.Amount{
   Currency: "EUR",
   Value:    "10.00",
  },
  Locale: mollie.English,
  Method: []mollie.PaymentMethod{mollie.DirectDebit, mollie.CreditCard},
 }
}

```
