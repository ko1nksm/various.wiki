## ディスク使用量をjsonpで返す

**disk.cgi**

```bash
#!/bin/bash

echo Content-Type: text/plain
echo

function diskinfo()
{
        disk=$1
        title=$2
        info=(`df -P 2>/dev/null | grep $disk`)

        if [ -z "$info" ]; then
                info=($disk 0 0 0 0 'NONE')
        fi
        printf '{"name":"%s","size":%s,"used":%s,"remain":%s, "device":"%s", "mount":"%s"}' \
                                        $title ${info[1]} ${info[2]} ${info[3]} ${info[0]} ${info[5]}
}

printf "callback(eval('("
printf [

diskinfo "/disks/temp" "TEMP"
printf ,
diskinfo "/disks/disk0" "DISK0"
printf ,
diskinfo "/disks/disk1" "DISK1"

printf ]
printf ")'));"
```
