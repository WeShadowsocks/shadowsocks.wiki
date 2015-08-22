Here's the page answering questions: does A support B?

## Servers

                  | [Python]  |   [libev]   |    [Go]   | [node.js]
----------------- | --------- | ----------- | ----------| ---------
Fast Open         |     Y     |      Y      |      N    |     N
Multiple Users    |     Y     |      Y      |      Y    |     Y
Management API    |     Y     |      Y      |      N    |     N
Workers           |     Y     |      N      |      N    |     N
Graceful Restart  |     Y     |      N      |      N    |     N
ss-redir          |     N     |      Y      |      N    |     N
ss-tunnel         |     N     |      Y      |      N    |     N
UDP Relay         |     Y     |      Y      |      N    |     Y

## Clients

                   | [Windows] | [ShadowsocksX] | [Qt5] | [Android] | [iOS App Store] | [iOS Cydia]
------------------ | ------- | ------------ | --- | ------- | ------------- | ---------
System Proxy       |    Y    |      Y       |  N  |    Y    |        N      |     Y
CHNRoutes          |    Y    |      Y       |  N  |    Y    |        Y      |     Y
PAC Configuration  |    Y    |      Y       |  N  |    N    |        N      |     N
Profile Switching  |    Y    |      Y       |  Y  |    Y    |        N      |     Y
QR Code Scan       |    Y    |      Y       |  Y  |    Y    |        Y      |     Y
QR Code Generation |    Y    |      Y       |  Y  |    N    |        N      |     Y

[Python]: https://github.com/cr0sswall/shadowsocks
[libev]: https://github.com/cr0sswall/shadowsocks-libev
[Go]: https://github.com/cr0sswall/shadowsocks-go
[node.js]: https://github.com/cr0sswall/shadowsocks-nodejs
[Windows]: https://github.com/cr0sswall/shadowsocks-csharp
[ShadowsocksX]: https://github.com/cr0sswall/shadowsocks-iOS
[qt5]: https://github.com/librehat/shadowsocks-qt5
[Android]: https://github.com/cr0sswall/shadowsocks-android
[iOS App Store]: https://github.com/cr0sswall/shadowsocks-iOS
[iOS Cydia]: https://github.com/linusyang/MobileShadowSocks