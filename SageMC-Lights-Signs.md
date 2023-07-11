Changing lamps is not only possible with commands, but also with simple signs that you can power with redstone. This way you don't have to use command blocks and you can work on your own project completely independently!

# Creating a set sign:
Create a sign and type:
```
[light] set
<group>
<level>

```

When you have clicked on **done**, a sign will be created. If it is yellow, the creation was successful.
By using set it automatically goes with step size (1 tick), to the requested brightness (0 to 15).
You can now power the sign with redstone to perform the specified action on it.

# Creating a fade sign:
Create a sign and type:
```
[light] fade
<group>
<level>
<speed>
```

When you have clicked on **done**, a sign will be created.
By using set, it goes with the speed you specified (0.0 to 1.0), to the requested brightness (0 to 15).
Now you can right click on the sign and it will be unloaded. 