## User & Group

[`useradd`](https://www.man7.org/linux/man-pages/man8/useradd.8.html) and [`groupadd`](https://www.man7.org/linux/man-pages/man8/groupadd.8.html).

Add home dir for an existing user using [`mkhomedir_helpepr`](https://man7.org/linux/man-pages/man8/mkhomedir_helper.8.html).

Two types of user and group:
- regular user/group
- system user/group

### Debian

https://wiki.debian.org/UserAccounts

`adduser` and `addgroup` as wrapper [[manpage](https://manpages.debian.org/stable/adduser/adduser.8.en.html)].

The UID and GID range are defined in the [Debian Policy](https://www.debian.org/doc/debian-policy/ch-opersys.html#uid-and-gid-classes) (also the term "dynamically allocated").

List of predefined user and group [[manual](https://www.debian.org/doc/manuals/securing-debian-manual/ch12.en.html#idm4686)].

Creating user & group for software daemon [[manual](https://www.debian.org/doc/manuals/securing-debian-manual/bpp-lower-privs.en.html)].

Examples of system user and group creation:
- [redis](https://github.com/redis/redis-debian/blob/e3a07c52d6f7004cae203f6e11e27f337870f019/debian/redis-tools.postinst#L23-L33)
- [redis (debian)](https://salsa.debian.org/lamby/pkg-redis/-/blob/d17ecf535976cfadcae7c30620c82c4f70f2da2a/debian/redis-tools.postinst#L23-32)
- [grafana](https://github.com/grafana/grafana/blob/c6fad8695a96577eb466d425e6ac4a759ca30f47/packaging/deb/control/postinst#L25-L32)
- [alloy](https://github.com/grafana/alloy/blob/0dffb9f2829cf6ee5e527568e22a5ba82cb5dd5f/packaging/deb/control/postinst#L14-L19)
- [sftpgo](https://github.com/drakkan/sftpgo/blob/c737df6cd42ef375bf51a2d0a04ea2b1ab9f8842/pkgs/debian/postinst#L6-L17)
- [ntopng](https://github.com/ntop/ntopng/blob/5f11cfb185ef95c1e55362f39cdb81d5ba992b25/packages/ubuntu/debian.ntopng/postinst.in#L54-L61)