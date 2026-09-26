## Docker on Old Debian

### apt update

Old debian image contain these lines on its apt source.

```
# deb http://snapshot.debian.org/archive/debian/20220622T000000Z stretch main
deb http://deb.debian.org/debian stretch main
# deb http://snapshot.debian.org/archive/debian-security/20220622T000000Z stretch/updates main
deb http://security.debian.org/debian-security stretch/updates main
# deb http://snapshot.debian.org/archive/debian/20220622T000000Z stretch-updates main
deb http://deb.debian.org/debian stretch-updates main
```

Use these commands to make the apt source refer to the snapshot repository:

```sh
sed -i 's/^# //' /etc/apt/sources.list
sed -i '2~2s/^/# /' /etc/apt/sources.list
```