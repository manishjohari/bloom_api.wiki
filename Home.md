Welcome to the BloomBloom_api wiki!
Requirement : [Link](https://github.com/manishjohari/bloom_api/blob/main/BE%20interview%20-%20Technical%20practice.pdf)

Check [ReadMe](https://github.com/manishjohari/bloom_api/blob/main/README.md) file to setup project, once done here is a list of API

1. Signup user (Registration on Website)

  Curl request::

`curl --location --request POST 'localhost:3000/api/v1/signup' \
--header 'Content-Type: application/json' \
--header 'Cookie: _bloom_api_session=vLnQ1EXQnC9UPjNTXsiCY%2FzqaXXh3C1j8p9uQgXKUgIhzBOx9HiY%2FKCaWWBL88xVLoRyJj95XcjobKQ27BAZK0i9pDLcQBFe9yrmi2enD3Xrsk6oIoqcIZvW%2B3O0OUASIiqR4pGH5fXN4EAcZ31BkNGWUoWGPhuc%2FlC7SFh3rh8ifTmU69OXX2JKpIfoAep3wsiytjXkKbg6ldS0XNxvtLpTO6qnoMq9DmWYTHx5FcCTsnuA3tLJT6uip%2BLLfGp7gJtn%2FnzkMi9qlM5503PAbKuw00R2paFz0%2Fk%3D--09P7nDR2kjDMcUNP--l%2FiEYVua9OxbA5aJU0x1rw%3D%3D' \
--data-raw '{
    "user":
    {
        "email": "bloom@gmail.comm",
        "password": "foobar123",
        "currency_code": "gbp"
    }
}'`


Response: 

`
{
    "user": {
        "user_id": 6,
        "email": "bloom@gmail.comm",
        "auth_token": "pxyAXpbyyRkLq2gaFriz"
    }
}
`



