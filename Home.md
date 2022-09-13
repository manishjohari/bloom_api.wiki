Welcome to the BloomBloom_api wiki!
Requirement : [Link](https://github.com/manishjohari/bloom_api/blob/main/BE%20interview%20-%20Technical%20practice.pdf)

Check [ReadMe](https://github.com/manishjohari/bloom_api/blob/main/README.md) file to setup project, once done here is a list of API

1. Signup user (Registration on Website)

  Curl request::

> `curl --location --request POST 'localhost:3000/api/v1/signup' \
> --header 'Content-Type: application/json' \
> --header 'Cookie: _bloom_api_session=vLnQ1EXQnC9UPjNTXsiCY%2FzqaXXh3C1j8p9uQgXKUgIhzBOx9HiY%2FKCaWWBL88xVLoRyJj95XcjobKQ27BAZK0i9pDLcQBFe9yrmi2enD3Xrsk6oIoqcIZvW%2B3O0OUASIiqR4pGH5fXN4EAcZ31BkNGWUoWGPhuc%2FlC7SFh3rh8ifTmU69OXX2JKpIfoAep3wsiytjXkKbg6ldS0XNxvtLpTO6qnoMq9DmWYTHx5FcCTsnuA3tLJT6uip%2BLLfGp7gJtn%2FnzkMi9qlM5503PAbKuw00R2paFz0%2Fk%3D--09P7nDR2kjDMcUNP--l%2FiEYVua9OxbA5aJU0x1rw%3D%3D' \
> --data-raw '{
>     "user":
>     {
>         "email": "bloom@gmail.comm",
>         "password": "foobar123",
>         "currency_code": "gbp"
>     }
> }'`


Response: 

> `
> {
>     "user": {
>         "user_id": 6,
>         "email": "bloom@gmail.comm",
>         "auth_token": "pxyAXpbyyRkLq2gaFriz"
>     }
> }
> `


2. Singin Existing user

> `curl --location --request POST 'localhost:3000/api/v1/signin' \
> --header 'Content-Type: application/json' \
> --header 'Cookie: _bloom_api_session=JyEKDnEXeVsqJ%2FrN9OBl03tG5NvHpsrN%2ByMZJwW0cvr7iGRwDR4JQFP2nIkvWeWqBn3Zhrhn1rFs2%2Fy%2F8cm6mNYZboY9pzK%2BZW01dk7yl%2F4rde7yRn%2FsVGD01etDBMzDBMB%2BJndS05pAh8a3Ib50BNNMjWF8lVViBNFfRtpW7Rj%2F9GV2nwGxfXpgfmeOeZfOvUNuV1QSDsoYvNJ2KmeX6%2Bd01mIr%2BSnMvIQJTGjNaOIiShTxm3JEpgtkZtZOI7FbPq9vd72SxOgf4IvmOwpQhz0a7QmfYdtzXWY%3D--HJWPMOg1pbB0NWOm--OlgzFDVmNMtmYRqFlh%2BpNw%3D%3D' \
> --data-raw '{
>     "user":
>     {
>         "email": "bloom@gmail.comm",
>         "password": "foobar123"
>     }
> }'`

Response:

> `
> {
>     "user": {
>         "user_id": 6,
>         "email": "bloom@gmail.comm",
>         "auth_token": "U7yvr--__C5MDz63fCyz"
>     }
> }
> `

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

> `
> {
>     "user": {
>         "user_id": 1,
>         "email": "admin@example.com",
>         **"auth_token": "bmx1VrTZVxZ8syWz6dfV"**
>     }
> }
> `



