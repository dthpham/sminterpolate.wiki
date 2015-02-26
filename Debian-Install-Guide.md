Only Debian 8.x (Jessie) is supported at the moment.

####Debian 8.x:

Add `contrib` and `non-free` components to your `/etc/apt/sources.list`.

```
deb <repos> jessie main contrib non-free
```

Add a new repository to `/etc/apt/sources.list`.

```
deb http://repo.dthpham.me/ jessie main
```

Import key that is used to sign the release:

```
gpg --keyserver pgp.mit.edu --recv-keys 458C370A
gpg -a --export 458C370A | sudo apt-key add -
```
Finally install it like any other software package:

```
apt-get update
apt-get install butterflow
```