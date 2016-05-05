# Modules
## fan
* `fan.loop(startup:function?)`

    start the event loop, can pass startup function or nothing.
* `fan.loopbreak()`

    break the event loop, make sure call this api after all the daemon service(tcpd.bind, udpd.bind, httpd.bind) has been garbage collected.
* `fan.sleep(sec:number)`

    sleep for any seconds, e.g. 0.1 or 10
* `fan.data2hex(data:string)`

    convert binary data to hex string.
* `fan.hex2data(data:string)`

    convert hex string to binary data.

## [[fan.tcpd]]
## [[fan.udpd]]
## [[fan.httpd]]
## [[fan.http]]
## [[fan.mariadb]]

# Samples
## Hello World
```lua
local fan = require "fan"

local function main(time)
    while true do
        fan.sleep(time)
        print(time, os.time())
    end
end

main_co1 = coroutine.create(main)
print(coroutine.resume(main_co1, 2))
main_co2 = coroutine.create(main)
print(coroutine.resume(main_co2, 3))

fan.loop()
```