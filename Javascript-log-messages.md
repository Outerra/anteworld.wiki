## Log messages
**Info**: Normally, messages are written as info (**white** text). 
```js
$log("Speed:" + speed_val);
```
**Warning**: By adding **"warning:"**, the message is written as warning (**yellow** text).
```js
$log("warning: You exceeded the speed limit " + speed_limit + " km/h");
```
**Error**: By adding **"error:"**, the message is written as error (**red** text).
```js
$log("error: Unknown source ID");
```