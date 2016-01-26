**dfreeサンプル**

/disks/～ にマウントした複数のディスクの空き容量を返す。

dfree command = /usr/local/bin/dfree

```shell
#!/bin/sh
df | awk '/disks/{total+=$2;available+=$4}END{print total,available}'
```
