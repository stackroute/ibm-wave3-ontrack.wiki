User
{
"userId" : "String",
"userName" : "String",
"password" : "String",
"gender" : "String",
"phoneNo" : "String",
"dateOfBirth" : "String"
}

Product
{
"productId" : "String",
"productName" : "String",
"productType" : "String",
"brandId" : "String",
"brand" : "String",
"gender" : "String",
"colour" : "String",
"description" : "String",
"dimension" : "String",
"weight" : "String",
"size" : "String",
"mrp" : "String",
"price" : "String",
"imageURL" : "String"
}

Brand
{
"brandId" : "String",
"brand" : "String"
}

Category
{
"productTypeId" : "String",
"productType" : "String",
}

create (user:User)
create (product:Product)
create (brand:Brand)
create (category:Category)
create (f:Female)
create (m:Male)

match(n:User) return n
match(n:Product) return n
match (n:Brand) return n
match (n:Category) return n


MATCH (a:User)-[r:purchases]->(b:Product) where b.productType='casual shoes' return a,r,b
