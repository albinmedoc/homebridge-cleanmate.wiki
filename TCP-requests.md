Every command to the Cleanmate robot is done through tcp-requests that are hex encoded. 

A typical request can look like this:

<table>
  <tr>
    <th>Data</th>
    <td>c2000000</td>
    <td>fa00000001000000c527000001000000</td>
    <td>7b2276657273696f6e223a22312e30222c22636f6e74726f6c223a7b2262726f616463617374223a2230222c2274617267657454797065223a2232222c227461726765744964223a224331463534464530463136323439363839353930454633433646303431333342222c2261757468436f6465223a224142434445464748494a227d2c2276616c7565223a7b22636861726765223a2231222c227472616e736974436d64223a22313034227d7d</td>
  </tr>
  <tr>
    <th>Description</th>
    <td>The length of the packet</td>
    <td>Unknown (Looks like it can be hard coded)</td>
    <td>The actual data</td>
  </tr>
  <tr>
    <th>Length</th>
    <td>8</td>
    <td>32</td>
    <td>*</td>
  </tr>
</table>

The request above is for calling the robot to go charging, the data looks like this:
```
{
  "version": "1.0",
  "control": {
    "broadcast": "0",
    "targetType": "2",
    "targetId": "C1F54FE0F16249689590EF3C6F04133B",
    "authCode": "ABCDEFGHIJ"
  },
  "value": {
    "charge": "1",
    "transitCmd": "104"
  }
}
```

## Size prefix
To get the first 8 characters of the request was a bit hard. At the start I saw no connection between the calls. But finally I figured it out. 
It's the size of the request (the whole packet in bytes).

The length of this section is 8 characters. 

You have to convert the size to hexadecimal. Every pair of characters gets in reverse order, see example below.
```
private formatHexLength(length: number): string {
  const hex = length.toString(16);
  const temp = '0'.repeat(8 - hex.length) + hex;
  let out = '';
  for (let x = temp.length - 1; x > 0; x -= 2) {
    out += temp[x - 1] + temp[x];
  }
  return out;
}
```
### Steps
Let's say for example the size of the request is 6600 which hex is 
![19](https://img.shields.io/badge/-19-blue)
![C8](https://img.shields.io/badge/-C8-orange).

1. Prepend missing characters to make it a total of 8 characters, i.e 
![00](https://img.shields.io/badge/-00-red)
![00](https://img.shields.io/badge/-00-green)
![19](https://img.shields.io/badge/-19-blue)
![C8](https://img.shields.io/badge/-C8-orange)
2. Reverse the characters in pairs, this will result in 
![C8](https://img.shields.io/badge/-C8-orange)
![19](https://img.shields.io/badge/-19-blue)
![00](https://img.shields.io/badge/-00-green)
![00](https://img.shields.io/badge/-00-red)


## Commands

```
{
  "version": "1.0", // At the moment 1.0
  "control": {
    "broadcast": "0", // Always this value
    "targetType": "2", // Always this value
    "targetId": "C1F54FE0F16249689590EF3C6F04133B", // Looks like this can be anything with 32 characters
    "authCode": "ABCDEFGHIJ" // This is you authentication code, 10 characters
  },
  "value": // This is the instruction for the robot
}
```

All requests to the robot has the same signature, therefore cover the object for the value key below when we are explaining all commands.
Keep in mind, every value in the json has to be a string, even though it is a number.

### Get status
```
{
  state: '',
  transitCmd: '98'
}
```

### Start cleaning
```
{
  start: '1',
  transitCmd: '100'
}
```

### Start cleaning with [WorkMode](https://github.com/albinmedoc/homebridge-cleanmate/wiki/Enums#workmode)
```
{
  mode: WorkMode.toString(), // Make sure it's a string
  transitCmd: '106'
}
```

### Clean selected rooms
```
{
  'opCmd': 'cleanBlocks',
  cleanBlocks: [
    {
      'cleanNum': '1', // How many times to clean the room
      'blockNum': RoomId.toString(), // The id of the room, make sure it's a string
    }
    // Add multiple rooms here
  ]
}
```

### Pause cleaning
```
{
  pause: '1',
  isStop: '0', // Don't know what this is
  transitCmd: '102'
}
```

### Go charging
```
{
  charge: '1',
  transitCmd: '104'
}
```

### Change [MopMode](https://github.com/albinmedoc/homebridge-cleanmate/wiki/Enums#mopmode)
```
{
  waterTank: MopMode.toString(), // Make sure it's a string
  transitCmd: '145'
}
```

### Set volume
```
{
  volume: volume.toFixed(1), // Make sure it's a string, it should be a number between 1 and 2 with one decimal, 1 = 0%, 2 = 100%
  voice: '',
  transitCmd: '123'
}
```

### Find robot
```
{
  find: '',
  transitCmd: '143'
}
```