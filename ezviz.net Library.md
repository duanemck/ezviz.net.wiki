This library is available on Nuget [here](https://www.nuget.org/packages/ezviz.net/)

This library is inspired by [this python library](https://github.com/BaQs/pyEzviz)

## Usage

### Create a client and login

```csharp
var client = new EzvizClient("username@email.com", "password");

//To specify the regional API, you can pass in a 3rd optional parameter, the default is "apiieu.ezvizlife.com"

var user = await client.Login();
```

Once logged in, the client can be used to s othe following

### Get all cameras and act on them

```csharp
var cameras = await client.GetCameras();

foreach (var camera in cameras)
{
  // Get most recent 10 alarms
  var alarms = await camera.GetAlarms();

  //Get most recent alarm from camera (null if none)
  var alarm = await camera.GetLastAlarm();

  // Arm / disarm camera
  await camera.Arm();
  await camera.Disarm();

  //Trigger alarm
  await camera.TriggerAlarm();

  //Stop alarm
  await camera.StopAlarm();

  // Many more actions and properties, check the Intelisense
}

```

### Get alarm snapshot image (Base64)

```csharp
var camera = await client.GetCameras().FirstOrDefault();
var alarm = await camera.GetLastAlarm();

var imageBase64 = client.GetAlarmImageBase64(alarm); 
```

### Arm/Disarm all cameras

```csharp

var mode = client.GetDefenceMode();

//Arm all cameras
await client.SetDefenceMode(DefenceMode.Away);

//Disarm all cameras
await client.SetDefenceMode(DefenceMode.Home);

```
