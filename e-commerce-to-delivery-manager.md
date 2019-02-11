input
```
{
orderId: int,
product:[{
 productId: int,
 weight: kg,
 dimensions:(length,width,height) inches,
 isPerishable: boolean,
 isFragile: boolean
}]
deliveryLocation: 'string'
}
```
output before booking
```
{
slots:[day,slot,cost]
}
```
output after booking
```
{
string: 'delivery successfully booked'
}
```