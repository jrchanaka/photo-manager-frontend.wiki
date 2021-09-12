# Photo Manager API Document


## Get All Photos By User ID

### Request:
Method: **GET**

URL: **http://localhost:3000/photos/101**

### Response:

`[`
`{`
`"id": 204900001,`
`"message": "",`
`"url": "https://placeimg.com/640/640/animals",`
`"timestamp": 1578391381`
`},`
`{`
`"id": 204900002,`
`"message": "",`
`"url": "https://placeimg.com/640/640/arch",`
`"timestamp": 1578391381`
`},`
`{`
`"id": 204900003,`
`"message": "",`
`"url": "https://placeimg.com/640/640/nature",`
`"timestamp": 1578391381`
`},`
`]`


## Get Arranged Photos By User ID

### Request:
Method: **GET**

URL: **http://localhost:3000/photos/saved-list/101**

### Response:

`[`
    `{`
        `"id": 60,`
        `"imageId": 204900029,`
        `"userId": 101,`
        `"order": 1,`
        `"imageUrl": "https://placeimg.com/640/640/animals/204900029.jpeg"`
    `},`
    `{`
        `"id": 61,`
        `"imageId": 204900028,`
        `"userId": 101,`
        `"order": 2,`
        `"imageUrl": "https://placeimg.com/640/640/animals/204900028.jpeg"`
    `}`
`]`


## Save Arranged Photos By User ID

### Request:
Method: **POST**

URL: **http://localhost:3000/photos/101**

Body:

[
`    {`
        `"userId": 101,`
        `"imageId": 204900028,`
        `"imageUrl": "https://placeimg.com/640/640/animals/204900028.jpeg",`
        `"order": 2`
    `},`
    `{`
        `"userId": 101,`
        `"imageId": 204900029,`
        `"imageUrl": "https://placeimg.com/640/640/animals/204900029.jpeg",`
        `"order": 1`
    `}`
`]`

### Response:

`[`
    `{`
        `"userId": 101,`
        `"imageId": 204900029,`
        `"imageUrl": "https://placeimg.com/640/640/animals/204900029.jpeg",`
        `"order": 1,`
        `"id": 62`
    `},`
    `{`
        `"userId": 101,`
        `"imageId": 204900028,`
        `"imageUrl": "https://placeimg.com/640/640/animals/204900028.jpeg",`
        `"order": 2,`
        `"id": 63`
    `}`
`]`