# Build

Clone the repo:
```
$ git clone https://github.com/afg984/minos
```

In `src/minos_client.cc`, change `127.0.0.1` to the address of the server node:
```
16:  CLIENT* clnt = clnt_create("127.0.0.1", MINOS, MINOSVERSION, "udp");
18:  clnt_pcreateerror("127.0.0.1");
```

meson:
```
$ meson build --prefix /usr --buildtype release
```

ninja:
```
$ ninja-build
```

# Install

```
# ninja-build install
```

# Configuration

## Server

Configure the system to use any method to run `/usr/bin/minosd` as `root` on boot.

## Client

Edit `/etc/nsswitch.conf` and add `minos` at the end of `passwd`, `shadow` and `group`
```
passwd:     files sss minos
shadow:     files sss minos
group:      files sss minos
```

