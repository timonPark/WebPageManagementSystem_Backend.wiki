# Menu

## API 스펙
### Menu List
#### Request body
```
query {
  menus {
    statusCode
    data {
      menuNo
      name
      orderNo
      
    }
    message
  }
}
```

#### header
```
{
  "Authorization" : "Bearer {accessToken}"
}
```

***

### Create Menu
#### Request body
```
mutation CreateMenu($input: CreateMenuReqDto) {
  createMenu(input: $input) {
    statusCode
    data {
      menuNo
      name
      url
      orderNo
      isManager
    }
    message
  }
}
```
#### Variables
```
{
  "input": {
    "name": "통계",
    "url": "",
    "orderNo": 3,
    "isManager": "Y"
  }
}
```

#### header
```
{
  "Authorization" : "Bearer {accessToken}"
}
```

***

### Update Menu
#### Request body
```
mutation UpdateMenu($input: UpdateMenuReqDto) {
  updateMenu(input: $input) {
    statusCode
    data {
      result
    }
    message
  }
}
```
#### Variables
```
{
  "input": {
    "menuNo": 77,
    "name": "메뉴관리",
    "url": "",
    "orderNo": 4,
    "isManager": "Y"
  }
}
```

#### header
```
{
  "Authorization" : "Bearer {accessToken}"
}
```
#### Response Body
##### Success
```
{
  "data": {
    "updateMenu": {
      "statusCode": "200",
      "data": {
        "result": true
      },
      "message": ""
   }
}

}
```
##### error
- 존재하지 않는 메뉴
```
{
  "data": {
    "updateMenu": {
      "statusCode": "404",
      "data": null,
      "message": "No value present"
    }
  }
}
```