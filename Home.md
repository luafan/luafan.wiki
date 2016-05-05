# Modules
* [[fan]]
* [[fan.tcpd]]
* [[fan.udpd]]
* [[fan.httpd]]
* [[fan.http]]
* [[fan.mariadb]]

# Samples
## Hello World
```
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