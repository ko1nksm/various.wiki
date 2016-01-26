## dfreeサンプル

/disks/～ にマウントした複数のディスクの空き容量を返す。

***smb.conf***

```
dfree command = /usr/local/bin/dfree.sh
```

***dfree.sh***

```shell
#!/bin/sh
df | awk '/disks/{total+=$2;available+=$4}END{print total,available}'
```
