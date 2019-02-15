{
"id" : "String",
"type" : "String",
"brand" : "String",
"color" : "String",
"size" : "String",
"price" : "String"
}

{
"id" : "String",
"name" : "String",
"phno" : "String",
"emailId" : "String",
"gender" : "String",
"RelationshipType" : "purchases",
"products" : Product
}

create (user:User)
create (product:Product)

match(n:User) return n

match(n:Product) return n

MATCH (a:User)-[r:purchases]->(b:Product) where b.type='casual shoes' return a,r,b
