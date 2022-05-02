We create an ```addressbook``` object as:

```
{
collection: "addressbook",
create_time: "2022-02-04T10:19:30Z",
key: "addressbook_5264dc23-a339-40db-bb84-e0849ded4e68",
permission_read: 2,
permission_write: 1,
update_time: "2022-02-04T10:19:30Z",
user_id: "5264dc23-a339-40db-bb84-e0849ded4e68",
value: {addressbook: Array(0)},
version: "247e6735883b9170eed471dd411095cb"
}
```

```key``` has the format ```addressbook_userid```    
```value``` is an object with array of objects, so the structure becomes ```value.addressbook``` is the array of objects

The data inside the ```value.addressbook``` are objects in the form of ```{user_id: "23424242erfgd34354242"}```


***
- show empy addressbook when array is empty
- when deleting the last friend, show empty addressbook