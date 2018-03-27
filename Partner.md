The partner object contains information about the account that accesses the 1C4A service.

It is mandatory to establish a connection to the web service.

## How can I get a partner account?

You can request an account at the website of [Deutsche Post](https://www.deutschepost.de/de/i/internetmarke-porto-drucken/partner-werden.html) or via mail: pcf-1click@deutschepost.de

## Usage

### Creation

You can use the partner factory `require('internetmarke').factory.createPartner()` to create a new partner object.
The following parameters are required to create the object:

* `id`: The id of your partner account, which is called `PARTNER_ID` in the mail
* `secret`: The secret token, which is called `SCHLUESSEL_DPWN_MARKTPLATZ` in the mail
* `keyPhase`: This is optional as long as your key phase equals `1`

### Where to use

The partner object should be passed to the constructor of `Internetmarke` to connect to the 1C4A service.