## docker compose

[[https://www.linuxserver.io/docs/started-with-compose]]

[sample file](https://gist.github.com/IronicBadger/362c408d1f2c27a0503cb9252b508140)


## Images

https://hub.docker.com/r/yobasystems/alpine-mariadb/

### Unifi

Problem: can't run unifi-controller if docker host has grsec because of extended attrs? details here: https://github.com/moby/moby/issues/23125

solution: make a fake java shell script

```
#!/bin/sh
setfattr -n user.pax.flags -v "mr" /usr/bin/real_java
/usr/bin/real_java "$@"
```

