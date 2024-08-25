# Menu

## API 스펙
### Menu List
#### body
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
#### body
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
#### body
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