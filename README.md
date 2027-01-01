# Thijs Eilander · Linux sysadmin and open-source maintainer

I build nginx and Angie modules, package hardened web and mail infrastructure
for Debian and Ubuntu, and maintain tools for WordPress, Rspamd and OWASP CRS.
The packages live at [deb.myguard.nl][apt]. Most of the machinery lives at
[MyGuard Labs][labs]. This is my bench, where even a perfectly good web server
can end up with two sets of patches and a test harness.

## Linux packaging and web server hardening

- [nginx packages][nginx-packages] and [Angie packages][angie-packages] ship
  HTTP/3 builds and dynamic modules. The [APT package index][packages] covers
  the rest of the Linux web and mail stack.
- [Webserver Hardening][hardening] collects patches and configuration for
  nginx, Angie and OpenSSL. [Awesome nginx][awesome] points to distributions
  and third-party modules for the next time you need one more directive.
- [Lua for nginx][lua] is my fork of the OpenResty module.
  [FreeANGIE][freeangie] is an experiment that puts Angie on FreeNGINX.
- [Docker images][docker-hub] and [Docker build recipes][dockerized] are there
  if you'd rather start with a container.

## What I'm building at MyGuard Labs

- [nginx-autocert-module][autocert] handles ACME certificates in nginx.
  [nginx-cache-turbo-module][cache] handles edge page caching. The
  [nginx-module-testkit][testkit] runs functional and leak tests on nginx and
  Angie. File descriptors can go missing without leaving a forwarding address.
- [Mailstrix][mailstrix] scans mail attachments with YARA, including content
  buried in nested documents and archives. [Gozer][gozer] gives Rspamd a single
  HTTP backend for DCC, Razor and Pyzor.
- [ViMbAdmin][vimbadmin] manages Postfix and Dovecot mailboxes and aliases.
  The [WordPress hardening plugin][wordpress] and [Vaultwarden CRS plugin][vault]
  tune web application firewall rules for those apps.

## Side projects and old kit

[Roundcube Elastic for mobile][roundcube] adapts the webmail skin for small
screens. My [libeatmydata fork][eatmydata] is for disposable workloads where
waiting for `fsync()` is beside the point. [Patches][patches] is the drawer of
loose screws. [DShield.py][dshield] and [Botnet.pm][botnet] are archived parts
from earlier lives in firewall logging and SpamAssassin.

Browse [my personal repositories][repos] and the
[MyGuard project directory][directory], or [get in touch][contact]. If it's an
nginx bug, `nginx -V` makes a better introduction than “it worked yesterday”.

[angie-packages]: https://deb.myguard.nl/angie-modules-optimized-extended/
[apt]: https://deb.myguard.nl/
[autocert]: https://github.com/myguard-labs/nginx-autocert-module
[awesome]: https://github.com/eilandert/awesome-nginx
[botnet]: https://github.com/eilandert/Botnet.pm
[cache]: https://github.com/myguard-labs/nginx-cache-turbo-module
[contact]: https://deb.myguard.nl/contact/
[directory]: https://deb.myguard.nl/where-to-find-us/
[docker-hub]: https://hub.docker.com/u/eilandert
[dockerized]: https://github.com/myguard-labs/dockerized
[dshield]: https://github.com/eilandert/DShield.py
[eatmydata]: https://github.com/eilandert/libeatmydata
[freeangie]: https://github.com/eilandert/FreeANGIE
[gozer]: https://github.com/myguard-labs/gozer
[hardening]: https://github.com/eilandert/webserver-hardening
[labs]: https://github.com/myguard-labs
[lua]: https://github.com/eilandert/lua-nginx-module
[mailstrix]: https://github.com/myguard-labs/mailstrix
[nginx-packages]: https://deb.myguard.nl/nginx-modules/
[packages]: https://deb.myguard.nl/packages/
[patches]: https://github.com/eilandert/patches
[repos]: https://github.com/eilandert?tab=repositories
[roundcube]: https://github.com/eilandert/roundcube-elastic4mobile
[testkit]: https://github.com/myguard-labs/nginx-module-testkit
[vault]: https://github.com/myguard-labs/vaultwarden-crs-plugin
[vimbadmin]: https://github.com/myguard-labs/ViMbAdmin
[wordpress]: https://github.com/myguard-labs/wordpress-hardening-plugin
