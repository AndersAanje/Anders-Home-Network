# Ubuntu — History

- 2026-12-19: Joined squad as Ubuntu / Linux Systems Specialist to diagnose failed upgrade on mythserver2.aanje.no (192.168.1.21).
- 2026-12-19: Fixed mythserver2 upgrade: bind9 half-configured because `/etc/bind/named.conf.options` had `dnssec-validation yes;` (invalid in BIND 9.20; requires trust-anchors). Changed to `dnssec-validation auto;` (backup `.bak-20261219`) and ran `dpkg --configure -a`. Downgraded foreign `go-mtpfs` from 24.04 version to resolute `1.0.0+git20200111.42254b1-1build3`. Host now Ubuntu 26.04.1 LTS, apt/dpkg clean, reboot pending for kernel 7.0.0-48.
- 2026-12-19: Added automatic certificate deployment on mythserver2: `/usr/local/sbin/deploy-le-certs.sh` deploys `aanje.no` to UniFi OS Server and `pfsense.aanje.no` to pfSense; `/home/ubuntu/renew_lets_encrypt_cert.sh` renews weekly; certbot deploy hook `/etc/letsencrypt/renewal-hooks/deploy/10-home-network.sh` handles timer renewals.
