This library is available on Nuget [here](https://www.nuget.org/packages/ezviz.net/)

This library is inspired by [this python library](https://github.com/BaQs/pyEzviz)

## Usage

### Create a client and login

```
var client = new EzvizClient("username@email.com", "password");

//To specify the regional API, you can pass in a 3rd optional parameter, the default is "apiieu.ezvizlife.com"

var user = await client.Login();
```

Once logged in, the client can be used to s othe following

### Get all camera

```
var cameras = await client.GetCameras();
```
