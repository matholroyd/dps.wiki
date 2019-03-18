# URL examples

---

    GET /info

    Response
    {
      payments: {
        endpoint: {
          [
            'btc',
            'eth',
            'credit_card',
            'paypal'
          ]
        }
      } 
    }
    
---

    GET /payments/endpoint/btc
    {
      transaction: {
        type: 'invoice',
        ref: '12345',
      },
      payer: 'alice@smith.com',
      recipient: 'bob@smith.com',
    }

    Response
    {
      endpoint: {
        type: 'btc',
        address: 'XXXXXX'
      },
    }

---

    GET /payments/endpoint/paypal
    {
      transaction: {
        type: 'invoice',
        ref: '12345',
      },
      payer: 'alice@smith.com',
      recipient: 'bob@smith.com',
    }

    Response
    {
      endpoint: {
        type: 'paypal',
        url: 'XXXXX',
      },
    }

  
---

    POST /payments/pull
    {
      transaction: {
        type: 'invoice',
        ref: '12345',
      },
      payer: 'alice@smith.com',
      recipient: 'bob@smith.com',
      endpoint: {
        type: 'credit_card',
        credit_card: {
          number: 'XXXX',
          expiry_month: 'MM',
          expiry_year: 'YY',
          name: 'Bob Smith',
        }
      }
    }
    
    Response
    {
      status: :success,
      transaction: {
        type: 'invoice',
        ref: '12345',
        state: 'paid'
      },
    }