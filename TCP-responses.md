When you have a tcp connection to the robot you will receive many messages, most of them can't be read. 

But once in a while you will get a message that can be hex decoded and read. This is a status update of the Cleanmate robot, you will get this after every request you make.

## Status response

This is the status response from the Cleanmate robot, it will give you information about the robot, what it's doing, the battery level, etc. 

The message looks like this when decoded:

```
{
  version: '1.0',
  control: { targetId: '0', targetType: '6', broadcast: '0' },
  value: {
    noteCmd: '102',
    voice: '2.0',
    workState: '6',
    workMode: '9',
    fan: '0',
    direction: '0',
    brush: '0',
    battery: '100',
    error: '0',
    standbyMode: '0',
    waterTank: '20',
    clearComponent: '1',
    waterMark: '0',
    attract: '0',
    deviceIp: '192.168.86.248',
    devicePort: '8888',
    carpetColor: '1',
    version: '5.11.710(51i)',
    result: '0',
    mopMode: '1',
    extParam: '{"useVoiceSign":"en","uvSwitch":"-1","upVoiceSign":"","existVoiceSign":"en","cleanModule":"1","mapUpdateSign":"0","hadWork":"0","openRegion":"1","carpetpressure":"0","relocaNotice":"0","regionSign":""}'
  }
}
```

Here we describe the different values:
| Key            | Description                                                                               |
| -------------- | ----------------------------------------------------------------------------------------- |
| noteCmd        | The id of the command?                                                                    |
| voice          | The volume level, 1.0 = 0%, 2.0 = 100%                                                    |
| workState      | The [WorkState](https://github.com/albinmedoc/homebridge-cleanmate/wiki/Enums#workstate)  |
| workMode       | The [WorkMode](https://github.com/albinmedoc/homebridge-cleanmate/wiki/Enums#workmode)    |
| fan            | Unknown                                                                                   |
| direction      | Unknown                                                                                   |
| brush          | Unknown                                                                                   |
| battery        | The battery level, 0-100                                                                  |
| error          | Unknown                                                                                   |
| standbyMode    | Unknown                                                                                   |
| waterTank      | The [MopMode](https://github.com/albinmedoc/homebridge-cleanmate/wiki/Enums#mopmode)      |
| clearComponent | Unknown                                                                                   |
| waterMark      | Unknown                                                                                   |
| attract        | Unknown                                                                                   |
| deviceIp       | The ip address of the robot                                                               |
| devicePort     | The TCP port                                                                              |
| carpetColor    | Unknown                                                                                   |
| version        | The version of the robot                                                                  |
| result         | Unknown                                                                                   |
| mopMode        | Unknown                                                                                   |
| extParam       | Unknown                                                                                   |