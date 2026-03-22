# Far2l-misc

## Debian 10 git problem fix
### ("failed sending HTTP2 data")

```
apt-get -t buster reinstall libcurl3-gnutls:$(dpkg --print-architecture)=7.64.0-4+deb10u2
sudo apt-mark hold libcurl3-gnutls
```
