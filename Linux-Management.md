## User & Group

`useradd` and `groupadd`

Add home dir for an existing user using [`mkhomedir_helpepr`](https://man7.org/linux/man-pages/man8/mkhomedir_helper.8.html).

Two types of user and group:
- regular user/group
- system user/group

### Debian

https://wiki.debian.org/UserAccounts

`adduser` and `addgroup` as wrapper [[manpage](https://manpages.debian.org/testing/adduser/adduser.8.en.html)].

The UID and GID range are defined in the [Debian Policy](https://www.debian.org/doc/debian-policy/ch-opersys.html#uid-and-gid-classes) (also the term "dynamically allocated").

List of predefined user and group [[manual](https://www.debian.org/doc/manuals/securing-debian-manual/ch12.en.html#idm4686)].

Creating user & group for software daemon [[manual](https://www.debian.org/doc/manuals/securing-debian-manual/bpp-lower-privs.en.html)].

Examples of system user and group creation:
- https://github.com/grafana/grafana/blob/c6fad8695a96577eb466d425e6ac4a759ca30f47/packaging/deb/control/postinst#L25-L32