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
responseId:
orderId:
Timestamp:
slotAvailability:
[ 
vehicleId:
AvalibaleContainerSize:
{date:2/12/2019, availability:[
{
slotNo: 1,
status: Yes,
cost:0       
}
{
slotNo: 2,
status: No,
cost:0       
}
 
{
slotNo: 3,
status: Yes,
cost:50       
}]
},
 
{ date:3/12/2019, availability:[
{
slotNo: 1,
status: Yes,
cost:0       
}
{
slotNo: 2,
status: Yes,
cost:10       
}
 
{
slotNo: 3,
status: No,
cost: 0       
}]
},
{ date:3/12/2019, availability:[
{
slotNo: 1,
status: Yes,
cost:0       
}
{
slotNo: 2,
status: Yes,
cost:10       
}
 
{
slotNo: 3,
status: No,
cost: 0       
}]
}
]//Order array
}//document close 


```
output after booking
```
{
string: 'delivery successfully booked'
}
```