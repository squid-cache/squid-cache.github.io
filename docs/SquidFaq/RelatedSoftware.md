---
FaqSection: misc
---
# Related software

## Clients

- [Wget](https://www.gnu.org/software/wget/) is a
command-line Web client. It supports HTTP and FTP URLs, recursive
retrievals, and HTTP proxies.
- If you want to test your Squid cache in batch (from a cron command,
for instance), you can use the
[echoping](https://framagit.org/bortzmeyer/echoping) program,
which will tell you (in plain text or via an exit code) if the cache
is up or not, and will indicate the response times.
- The **squidclient** is bundled with squid. It is very basic, but
especially suited to working with Squid.

## Stress-testing tools

- [curl-loader](https://sourceforge.net/projects/curl-loader) is a
stress-testing tool for performance analysis
- [ApacheBenc](https://httpd.apache.org/docs/2.0/programs/ab.html) (aka
*ab*) is a very basic stress-testing software

## Load Balancers

- [Pen](https://siag.nu/pen/) is a simple load-balancer with session
affinity for TCP-based protocols.
- [Linux Virtual Server](https://www.linuxvirtualserver.org/) is a
kernel-based layer 3-7 load balancer for Linux

## HA Clusters

- [Keepalived](https://www.keepalived.org/) is a software suite that
  implements HA (via VRRP) and status monitoring with failover
  capabilities. It's focused on Linux, support for other OSes is
  unclear.
- [VRRPd](https://gitlab.com/fredbcode/Vrrpd) VRRP daemon

## Monitoring

### Availability monitoring

- [Nagios](https://www.nagios.org/) is a very popular open-source
  enterprise monitoring platform.

### Performance monitoring

- [Munin](https://munin-monitoring.org/) is a very flexible
  platform for collecting long-term performance data
- [Cacti](https://www.cacti.net/) is especially suited for collecting
  SNMP-based data
- [RRDtool](https://oss.oetiker.ch/rrdtool) is the grandparent of F/OSS
  performance monitoring solutions
- [SqStat](https://github.com/lorf/sqstat) is an alternate frontend using
  the cache manager interface to collect and display real-time data.

## Logfile Analysis

- [Squeezer](https://sourceforge.net/projects/squidoptimizer/) is a
  logfile analysis software aimed at measuring Squid's performance
- [SquidStats](https://github.com/kaelthasmanu/SquidStats) is a tool for
  parsing and analyzing Squid logs, providing a user-friendly dashboard to
  visualize real-time connection data.

## Squid add-ons

- [Squirm](https://github.com/kzalewski/squirm) is a configurable, efficient
  redirector for Squid by Chris Foote `<chris AT senet DOT com DOT

- [jesred](https://github.com/sawcache/jesred) by
  Jens Elkner `<elkner AT wotan DOT cs DOT Uni-Magdeburg DOT de>`.

- [SquidGuard](https://en.wikipedia.org/wiki/SquidGuard) is a free (GPL), flexible
  and efficient filter and redirector program for Squid. It lets you
  define multiple access rules with different restrictions for
  different user groups. SquidGuard uses squid standard redirector
  interface.

- The Smart Neighbour (URL disappeared) (or 'Central Squid Server' -
  CSS) is a cut-down version of Squid without HTTP or object caching
  functionality. The CSS deals only with ICP messages. Instead of
  caching objects, the CSS records the availability of objects in each
  of its neighbour caches. Caches that have smart neighbours update
  each smart neighbour with the status of their cache by sending
  ICP_STORE_NOTIFY/ICP_RELEASE_NOTIFY messages upon
  storing/releasing an object from their cache. The CSS maintains an
  up to date 'object map' recording the availability of objects in its
  neighbouring caches.

## Cacheability Validators

[REDbot](https://redbot.org/) is a Python-based tool that checks HTTP
resources for protocol correctness and cacheability.
