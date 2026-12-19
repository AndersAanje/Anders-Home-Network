# pfSense — History

- 2026-12-19: Joined squad as pfSense / Firewall & Router Specialist; target box 192.168.1.1.
- 2026-12-19: SSH access verified as `BAF@192.168.1.1` using key `id_ed25519_mythserver2` (member of `admins` group). pfSense Plus 26.07.2 / FreeBSD 16.0-CURRENT; gateway status readable via `/usr/local/sbin/pfSsh.php playback gatewaystatus`.
- 2026-12-19: Replaced manual pfSense ACME cert with automatic Let's Encrypt cert `CN=pfsense.aanje.no` issued on mythserver2 via HTTP-01. Disabled old pfSense ACME cert; webGUI cert ref `5f9b4a102925c` updated. Deployment automated by `/usr/local/sbin/deploy-le-certs.sh`, weekly renewal script, and certbot deploy hook `10-home-network.sh`; uses root SSH key `/root/.ssh/id_ed25519_pfsense` and playback script `/etc/phpshellsessions/pfsense-cert-deploy`.
