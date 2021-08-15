# Whitelist User

_Whitelisting a User prevents the Anti-Cheat from banning them._

# Properties for Whitelist

```lua
 CAC.Whitelist();
```

| Name | Type | Description |
| --- | --- | --- |
| `Enable` | [BoolValue](https://github.com/CAC-Development/CAC/wiki/BoolValue) | __To enable the Whitelist Feature.__ |
| `User` | [StringValue](https://github.com/CAC-Development/CAC/wiki/StringValue) | __The name of the User that will be whitelisted.__ |

__This documentation on [Whitelists](https://github.com/CAC-Development/CAC/wiki/How-to-add-Whitelists) may help you on how to implement it.__

# Fly Anti-Cheat

_Enabling this feature will detect if a Player in the server reaches past a specific height and ban the User from the game._

# Properties for FlyAC

```lua
 CAC.FlyAC();
```

| Name | Type | Description |
| --- | --- | --- |
| `Enable` | [BoolValue](https://github.com/CAC-Development/CAC/wiki/BoolValue) | __To enable the Fly Detection.__ |
| `Height` | [IntValue](https://github.com/CAC-Development/CAC/wiki/IntValue) | __The height that the AC will use for detecting if the Player passes.__ |
| `Character` | `Object` | __The character object that which will be passed to the AC.__ |


# SpeedAnti-Cheat

_Enabling this feature will detect if a Player in the server reaches past a specific speed and ban the User from the game._

# Properties for SpeedAC

```lua
CAC.SpeedAC();
```

| Name | Type | Description |
| --- | --- | --- |
| `Enable` | [BoolValue](https://github.com/CAC-Development/CAC/wiki/BoolValue) | __To enable the Speed Detection.__ |
| `Speed` | [IntValue](https://github.com/CAC-Development/CAC/wiki/IntValue) | __The speed that the AC will use for detecting if the Player passes.__ |
| `Character` | `Object` | __The character object that which will be passed to the AC.__ |

# Jump Anti-Cheat

_Enabling this feature will detect if a Player in the server reaches past a specific height and ban the User from the game._

# Properties for JumpAC

```lua
CAC.JumpAC();
```

| Name | Type | Description |
| --- | --- | --- |
| `Enable` | [BoolValue](https://github.com/CAC-Development/CAC/wiki/BoolValue) | __To enable the Jump Detection.__ |
| `Jump` | [IntValue](https://github.com/CAC-Development/CAC/wiki/IntValue) | __The height that the AC will use for detecting if the Player passes.__ |
| `Character` | `Object` | __The character object that which will be passed to the AC.__ |

# Teleport Anti-Cheat

_Enabling this feature will detect if a Player in the server had a large increment in its X,Y,Z HumanoidRootPart Position._

# Properties for TeleportAC

```lua
CAC.TeleportAC();
```

| Name | Type | Description |
| --- | --- | --- |
| `Enable` | [BoolValue](https://github.com/CAC-Development/CAC/wiki/BoolValue) | __To enable the Teleport Detection.__ |
| `Character` | `Object` | __The character object that which will be passed to the AC.__ |