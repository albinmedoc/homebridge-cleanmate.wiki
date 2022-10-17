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

All requests to the robot has the same signature, therefor cover the object for the value key below when we are explaining all commands.