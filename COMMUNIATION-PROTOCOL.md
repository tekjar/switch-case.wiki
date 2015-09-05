#1

Clients can send following JSONs to switch board. Each bit will specify which specific switch to turn ON or OFF 

```
switchboard
{
    "ON": 0b0000 0001       --> Switch on light 1
}

switchboard
{
    "OFF": 0b0000 0010      --> Switch off light 2
}
```

The following header file will define necessary macros 

```
//commands.h

#define SWITCH_1 (1 << 0)
#define SWITCH_2 (1 << 1)
#define SWITCH_3 (1 << 2)
#define SWITCH_4 (1 << 3)
```

Let's say client want to turn on switch 3 and 5, turn off 6 and 7. It'll send the below json to switch board

```
switchboard
{
    "ON": SWITCH_3 | SWITCH_5, "OFF": SWITCH_6 | SWITCH_7
}
```

Now ESP will check current status and do operations on current status. 

```
Current STATUS => 0b0001 1001 => Switch 1, 4, 5 are ON
```

for JSON **ON**. ESP will do 

```
STATUS | value["ON"]
```

for JSON **OFF**. ESP will do

```
STATUS & ~(value["OFF"])
```

###ADVANTAGES

- [ ] Compact Json. Lite payload
- [ ] Only 2 tags possible. **ON** and **OFF**. Easy to parse. Hence, Lite on ESP

