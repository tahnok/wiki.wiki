```
---
version: "3"
services:
        influxdb:
                image: influxdb
                volumes:
                        - influxdb:/var/lib/influxdb
                ports:
                        - 8086:8086
volumes:
        influxdb:
```

`curl -i -XPOST 'http://192.168.1.20:8086/write?db=mydb' --data-binary 'temperature value=24'`