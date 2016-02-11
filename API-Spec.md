# Raffles

Raffle object

```javascript
{
  "item": {
    "name": "Apple iWatch Sport",
    "thumbnail": "http://www.imagesource.com/image.png"
  },
  "tickets": {
    "remaining": 17,
    "total": 100
  }
}
```

## index

* GET /api/v1/raffles
* Params
  * Optional
    * isactive=true
* Response

```javascript
{
  "charity": {
    "name": "United Way",
    "description": "The United Way seeks to blah..."
  },
  "raffles": [
    // See raffle object
  ]
}
```

## purchase

* POST /api/v1/raffles/:id/purchase
* Params

```javascript
// All are required
{
  "count": 3,
  "user": {
    "firstName": "Gerry",
    "lastName": "Pass",
    "email": "rgpass@gmail.com"
  },
  "paymentInfo": {
    // TBD
  }
}
```

* Response

```json
{
  "numbers": [
    32,
    33,
    34
  ]
}
```