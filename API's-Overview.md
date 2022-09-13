Welcome to the BloomBloom_api wiki!
Requirement : [Link](https://github.com/manishjohari/bloom_api/blob/main/BE%20interview%20-%20Technical%20practice.pdf)

Check [ReadMe](https://github.com/manishjohari/bloom_api/blob/main/README.md) file to setup project, once done here is a list of API

1. Signup user (Registration on Website)

  Curl request::

> curl --location --request POST 'localhost:3000/api/v1/signup' \
> --header 'Content-Type: application/json' \
> --header 'Cookie: _bloom_api_session=vLnQ1EXQnC9UPjNTXsiCY%2FzqaXXh3C1j8p9uQgXKUgIhzBOx9HiY%2FKCaWWBL88xVLoRyJj95XcjobKQ27BAZK0i9pDLcQBFe9yrmi2enD3Xrsk6oIoqcIZvW%2B3O0OUASIiqR4pGH5fXN4EAcZ31BkNGWUoWGPhuc%2FlC7SFh3rh8ifTmU69OXX2JKpIfoAep3wsiytjXkKbg6ldS0XNxvtLpTO6qnoMq9DmWYTHx5FcCTsnuA3tLJT6uip%2BLLfGp7gJtn%2FnzkMi9qlM5503PAbKuw00R2paFz0%2Fk%3D--09P7nDR2kjDMcUNP--l%2FiEYVua9OxbA5aJU0x1rw%3D%3D' \
> --data-raw '{
>     "user":
>     {
>         "email": "bloom@gmail.comm",
>         "password": "foobar123",
>         "currency_code": "gbp"
>     }
> }'


Response: 


> {
>     "user": {
>         "user_id": 6,
>         "email": "bloom@gmail.comm",
>         "auth_token": "pxyAXpbyyRkLq2gaFriz"
>     }
> }

***



2. Singin Existing user

> curl --location --request POST 'localhost:3000/api/v1/signin' \
> --header 'Content-Type: application/json' \
> --header 'Cookie: _bloom_api_session=JyEKDnEXeVsqJ%2FrN9OBl03tG5NvHpsrN%2ByMZJwW0cvr7iGRwDR4JQFP2nIkvWeWqBn3Zhrhn1rFs2%2Fy%2F8cm6mNYZboY9pzK%2BZW01dk7yl%2F4rde7yRn%2FsVGD01etDBMzDBMB%2BJndS05pAh8a3Ib50BNNMjWF8lVViBNFfRtpW7Rj%2F9GV2nwGxfXpgfmeOeZfOvUNuV1QSDsoYvNJ2KmeX6%2Bd01mIr%2BSnMvIQJTGjNaOIiShTxm3JEpgtkZtZOI7FbPq9vd72SxOgf4IvmOwpQhz0a7QmfYdtzXWY%3D--HJWPMOg1pbB0NWOm--OlgzFDVmNMtmYRqFlh%2BpNw%3D%3D' \
> --data-raw '{
>     "user":
>     {
>         "email": "bloom@gmail.comm",
>         "password": "foobar123"
>     }
> }'

Response:


> {
>     "user": {
>         "user_id": 6,
>         "email": "bloom@gmail.comm",
>         "auth_token": "U7yvr--__C5MDz63fCyz"
>     }
> }

***


3. Signin as an Admin creds (admin@example.com/foobar123) populated via seed.rb and use admin's auth_token in `Authorization` headers to create Frames and Lense.


> curl --location --request POST 'localhost:3000/api/v1/signin' \
> --header 'Content-Type: application/json' \
> --header 'Cookie: _bloom_api_session=Zgdfyjjq1XlAIl7Mgg5JrCcHZuIEmsNPVUOLs9vFaRLu1IuVJyijwfN8%2F5XTXkgJ0zHS2z5xT4girCxWZr2jGUcI76hPChy93BlaYiTdG%2BLxqZOcMuKZLGLbePP5dIwTnNc69%2BnzJWZbIIBsNP7uOVNXF9kaQV5Qk4MpteI4sPhKcnI35sYZunrOM37x%2FLVI64%2FTdAxaBXlQhz7sIb1XQqq8%2F3dmmAfiDScmnAdt3oyIoEAXwjf3c8pl%2FVTV2U0SJfvXdWo2kxzXk55VWd%2BDxsp7rxZxvEz2DFk%3D--3WDcUFAJlqJcuXvB--2jKebFkt1MczXfstMImhog%3D%3D' \
> --data-raw '{
>     "user":
>     {
>         "email": "admin@example.com",
>         "password": "foobar123"
>     }
> }'

Response:

> {
>     "user": {
>         "user_id": 1,
>         "email": "admin@example.com",
>         **"auth_token": "bmx1VrTZVxZ8syWz6dfV"**
>     }
> }

***


4. Create Frame
   Using auth_token of Admin 

> curl --location --request POST 'localhost:3000/api/admin/v1/frames' \
> --header 'Authorization: bmx1VrTZVxZ8syWz6dfV' \
> --header 'Content-Type: application/json' \
> --header 'Cookie: _bloom_api_session=DnVdiXFmpi83cDK%2F5WqgDnCrZFYLgIPIoj%2BXdCLcdB%2FBajCdtWxa4oaafpjlN2YGW6tTd%2BuZipms5G78R3%2BY%2FZ2RtvHuWhmwuz7quAnN6UaV74np9WOruErg0926eJWJHBCpUawyLSq4%2BJOPace2oO6S86S%2F%2FiwFE1OGjVAmY78B2r%2BA6PPH6zj57EADQazrtqjPObsVWvThSVhXRhIh5tG9VI8ZHTZsA0HhewksvELa%2BL4SoT0SnmI3xkqg1oEthr2YCUZtm%2F%2FGJqcXjXQn0X6TNiIgqJ4zxeg%3D--5tdK0FMcoQsuWAhE--eMa4m7nU%2Bn2VGO9ARZl20g%3D%3D' \
> --data-raw '{
>     "frames": {
>         "name": "Frame 4",
>         "description": "Description Frame Four",
>         "stock": 35,
>         "prices_attributes": {
>             "0": {
>                 "price": 140.0,
>                 "currency_code": "usd"
>             },
>             "1": {
>                 "price": 200.0,
>                 "currency_code": "gbp"
>             }
>         }
>     }
> }'

Response:

> {
>     "frame": {
>         "id": 4,
>         "name": "Frame 4",
>         "description": "Description Frame Four",
>         "status": "active",
>         "stock": 35,
>         "prices": [
>             {
>                 "price": 140.0,
>                 "currency_code": "usd"
>             },
>             {
>                 "price": 200.0,
>                 "currency_code": "gbp"
>             }
>         ]
>     }
> }

***


5. Create Lense (Admin only)

> curl --location --request POST 'localhost:3000/api/admin/v1/lenses' \
> --header 'Authorization: bmx1VrTZVxZ8syWz6dfV' \
> --header 'Content-Type: application/json' \
> --header 'Cookie: _bloom_api_session=2ee%2FnSxUoI6ovc1VVaZ0ZFx1oHrSkdxiCOD12HYr2J%2FIC4flEcXmO3KM6nLQ5wVzXjjuUmqBVvhTNbfPh%2B8jz7wAsMh6WN%2BDCyXDJbuDtHsQ0tEIIRK%2BIBJYmG95xf6qbh4SSH3hBINu4X0N0cOOv2l21hcdAKxfE2D0rQ81BGfFGemWqqCL4wXQs%2FXqPZy5nv8ygvPjciv62Sl20tI6hkeLbQIxYYrIbCmJhYB2TLPxJSxHXPtCzbellPql7VgOO%2Fwmi%2FMYW8mC1xnvqt7usB6x%2Fg%2FbtC1nVV8%3D--V%2B0F0KVod%2B8zgCkN--JIUqIGBp1kFYeiYCFPN2WQ%3D%3D' \
> --data-raw '{
>     "lenses":
>         {
>             "colour": "Lense Four",
>             "description": "Description Lense Four",
>             "stock": 3,
>             "prescription_type": "fashion",
>             "lens_type": "classic",
>             "prices_attributes": {
>                 "0": {
>                     "price": 140.0,
>                     "currency_code": "usd"
>                 },
>                 "1": {
>                     "price": 144.0,
>                     "currency_code": "gbp"
>                 }
>             }
>         }
> }'

Response:

> {
>     "lense": {
>         "id": 3,
>         "colour": "Lense Four",
>         "description": "Description Lense Four",
>         "prescription_type": "fashion",
>         "lens_type": "classic",
>         "stock": 3,
>         "prices": [
>             {
>                 "price": 140.0,
>                 "currency_code": "usd"
>             },
>             {
>                 "price": 144.0,
>                 "currency_code": "gbp"
>             }
>         ]
>     }
> }

***



6. List all frames (as a User) : Will display only active frames

> curl --location --request GET 'localhost:3000/api/v1/frames'

Response: 
> [{"id":1,"name":"Frame 1","description":"Description Frame one","status":"active","stock":100,"prices":[{"price":140.0,"currency_code":"usd"},{"price":140.0,"currency_code":"gbp"}]},{"id":2,"name":"Frame 2","description":"Description Frame Two","status":"active","stock":0,"prices":[{"price":140.0,"currency_code":"usd"},{"price":140.0,"currency_code":"gbp"}]},{"id":3,"name":"Frame 3","description":"Description Frame Three","status":"active","stock":0,"prices":[{"price":140.0,"currency_code":"usd"},{"price":140.0,"currency_code":"gbp"}]}]

***



7. List all frames (as an Admin) : Will display all frames

> curl --location --request GET 'localhost:3000/api/admin/v1/frames'

Response: 
> [{"id":1,"name":"Frame 1","description":"Description Frame one","status":"active","stock":100,"prices":[{"price":140.0,"currency_code":"usd"},{"price":140.0,"currency_code":"gbp"}]},{"id":2,"name":"Frame 2","description":"Description Frame Two","status":"active","stock":0,"prices":[{"price":140.0,"currency_code":"usd"},{"price":140.0,"currency_code":"gbp"}]},{"id":3,"name":"Frame 3","description":"Description Frame Three","status":"active","stock":0,"prices":[{"price":140.0,"currency_code":"usd"},{"price":140.0,"currency_code":"gbp"}]},{"id":4,"name":"Frame 4","description":"Description Frame Four","status":"active","stock":35,"prices":[{"price":140.0,"currency_code":"usd"},{"price":200.0,"currency_code":"gbp"}]}]

***


8. List all Lense 
> curl --location --request GET 'localhost:3000/api/admin/v1/lenses'

Response: 

> [{"id":1,"colour":"Green","description":"Description Lense one","prescription_type":"fashion","lens_type":"classic","stock":100,"prices":[{"price":140.0,"currency_code":"usd"},{"price":144.0,"currency_code":"gbp"}]},{"id":2,"colour":"Lense Three","description":"Description Lense Three","prescription_type":"fashion","lens_type":"classic","stock":0,"prices":[{"price":140.0,"currency_code":"usd"},{"price":144.0,"currency_code":"gbp"}]},{"id":3,"colour":"Lense Four","description":"Description Lense Four","prescription_type":"fashion","lens_type":"classic","stock":3,"prices":[{"price":140.0,"currency_code":"usd"},{"price":144.0,"currency_code":"gbp"}]}]

***

9. View final price of Glass

> curl --location --request GET 'localhost:3000/api/v1/glasses/new' \
> --header 'Authorization: bmx1VrTZVxZ8syWz6dfV' \
> --header 'Content-Type: application/json' \
> --header 'Cookie: _bloom_api_session=YrFBF5hC%2FFZYDlSpyvc6w12L1FmKOcjTnpGcpreGKrOq6vznTD3%2B08NGpPgnWBxG2qqUSQpsgmO3Us2Wmd8QXOp20Hedj0XeQx6ho31uoDqH8SQrxpZatbeuqZpVFgE55apj9WWZ818rwnhmLFYD5v4Yrh0oTWonJMuOXnHUs4z8HtB7BB3lP6RT3rRLSr4bG05HFKinDDVpGnCgM5as%2BdiX%2BinTjXwUjxNrOt7nD3WDfO4xDJkW8XTl60aP%2FTKayZDHXQ4Gfe6CJgamJv%2BB9JfR8nEHxwpPlps%3D--Tc6UW44UzjrkobIc--dAEyHXWaGE74yDN9pKKZXQ%3D%3D' \
> --data-raw '{
>     "glasses":{
>         "frame_id": 2,
>         "lense_id": 1
>     }
> }'

Response:
> {
>     "glass": {
>         "frame_id": 2,
>         "lense_id": 1,
>         "currency_code": "usd",
>         "final_price": 280.0,
>         "price_breakdown": {
>             "frame_price": 140.0,
>             "lense_price": 140.0
>         }
>     }
> }

***


10. Create Glass and Reduce stock inventory of Frame and Lense purchased.

> curl --location --request POST 'localhost:3000/api/v1/glasses' 

Response:

> {"error":["Frame out of stock","Lense out of stock"]}

