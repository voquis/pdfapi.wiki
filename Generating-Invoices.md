To generate an invoice, POST the following with ```Content-Type: application/json```

```
{
    "logoHeight": 55,
    "emailTelUnderLogo": true,
    "company": {
        "name": "Exmaple Limited",
        "number": "SC123456",
        "vatNumber": "123456789",
        "email": "mycompany@example.com",
        "telephone": "01234 567 890",
        "logoUrl": "http://example.com/logo.png",
        "address": {
            "line1": "My Company Name",
            "line2": "1 Street Avenue",
            "city": "Townville",
            "postcode": "EX4 MPL"
        }
    },
    "invoice": {
        "ref": "INV0001",
        "summary": "For the provision of services pertaining to something",
        "notes": "",
        "instructions": "Please make payments by cheque or balance transfer to:<br />Account name: My Company Limited<br />Account Number: 11223344<br />Sorting code: 11-22-33",
        "symbol": "&pound;",
        "net": 123.45,
        "tax": 24.71,
        "gross": 148.27,
        "company": {
            "name": "My Valued Customer",
            "address": {
                "line1": "Building 1",
                "line2": "10 Street Road",
                "city": "Cityville",
                "postcode": "P057 C0D"
            }
        },
        "items": [
            {
                "quantity": 1,
                "description": "Service delivery",
                "unitPrice": 123.45,
                "taxPercent": 20,
                "net": 148.27
            }
        ],
        "keyValuePairs": [
            {
                "key": "Tax Point",
                "value": "2000-01-01"
            },
            {
                "key": "Your Ref",
                "value": "REF123456"
            },
            {
                "key": "Meta1",
                "value": "Metadata 1"
            },
            {
                "key": "Something",
                "value": "Anything"
            }
        ]
    }
}
```