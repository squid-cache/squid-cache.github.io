---
categories: [ConfigExample]
---
# Authenticate with a NCSA httpd-style passwords file

In this example a squid installation will use a NCSA-style passwords file to
authenticate users

## The password file

The file is managed with `htpasswd`, which comes with Apache httpd. The
package is called `apache2-utils` on Debian, Ubuntu and Alpine, and
`httpd-tools` on Fedora and RHEL.

To create a new password file:
```
htpasswd -c /etc/squid/passwords username
```
> :warning: `-c` replaces a file that already exists. Use it only for the
    first user.

To add a user, or to change a password:
```
htpasswd /etc/squid/passwords username
```

To delete a user:
```
htpasswd -D /etc/squid/passwords username
```

The first two commands ask for the password. In a script, `htpasswd -i`
reads it from standard input.

On a machine without `htpasswd`, this
[htpasswd generator](https://arabyhost.com/en/tools/htpasswd-generator/)
works out the same line in the browser. Choose bcrypt or apr1 there, and
add the line to the file.

The `basic_ncsa_auth` helper accepts these kinds of lines:

| `htpasswd` option | Stored as | Accepted by Squid |
| --- | --- | --- |
| `-m`, the default | MD5 (`$apr1$`) | yes |
| `-B` | bcrypt (`$2y$`) | if the crypt library of the system supports it |
| `-2`, `-5` | SHA-256 (`$5$`), SHA-512 (`$6$`) | if the crypt library of the system supports it |
| `-d` | DES | yes, for passwords of up to 8 characters |
| `-s` | SHA-1 (`{SHA}`) | no |

bcrypt works with the Squid packages of Debian 12 and 13, Ubuntu 24.04,
Fedora 45 and Alpine 3.23.

## Squid Configuration File

In squid.conf:
```
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwords
auth_param basic children 5
auth_param basic credentialsttl 1 minute
```

The basic auth ACL controls to make use of it are:
```
acl auth proxy_auth REQUIRED

http_access deny !auth
http_access allow auth
http_access deny all
```
