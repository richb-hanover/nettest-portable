# About nettest-portable

This computer hosts a number of servers
that are useful for local network testing.
Because you connect it by Ethernet to your local
network, you avoid the latency, packet loss,
and other vagaries of the wider internet.
See the list of test services below.
The [nettest-portable repo](https://github.com/richb-hanover/nettest-portable/blob/main/README.md)
gives more details.

_Version 0.1.4 - 26Nov2026_

## Using nettest-portable

1. [Build the computer and install nettest-portable](#installing-nettest-portable),
   connect it to an Ethernet port
  "near the center" of your network and power it up.
2. It grabs a DHCP address and
   advertises the mDNS name `nettest.local`
3. Connect to this page
   [http://nettest.local](http://nettest.local)
   to see if it's working.
4. Use `nettest.local` as the server for
   various network tests.

## Test services available

**nettest-portable** runs many servers:

* **[iperf (v2)](https://iperf.fr/iperf-doc.php#doc)**
  ... and ...
  **[iperf3](https://iperf.fr/iperf-doc.php#3doc)**
  ... and ... 
  **[netperf](https://hewlettpackard.github.io/netperf/)**
  are "speed test" programs that check
  data transfer rates between hosts.
  Although they have the same spirit,
  they have evolved separately,
  have very different options, and are **not** compatible.
  Different test tools specify their
  own backend servers.
  This docker container hosts them all.

* **[Cutie Network Quality Test](https://github.com/richb-hanover/Cutie-Network-Quality-Test/blob/main/README.md)** 
  A web-based monitor of MOS Quality, packet loss,
  and latency/jitter.
  It uses WebRTC to make these fine-grained
  measurements.
  Browse to [http://nettest.local:4173](http://nettest.local:4173) to try it out.

* **[Crusader Throughput and Latency Tester](https://github.com/Zoxc/crusader/blob/master/README.md)** 
  A Windows, Mac, Linux app that provides detailed
  measurements of transfer rates, latency,
  and packet loss
  between two points on your network.
  Download the pre-built binaries
  (GUI or command-line) from the Crusader
  [Releases tab](https://github.com/Zoxc/crusader/releases/tag/v0.3.2),
  then test against `nettest.local`

## Installing nettest-portable

The repo contains an Ansible playbook
[setup\_nettest\_portable.yml](https://github.com/richb-hanover/nettest-portable/blob/main/setup_nettest_portable.yml) that will configure
a fresh install of Linux on a small computer
(maybe a Raspberry Pi or other small device).
The playbook logs in as _root_ using the provided password,
creates a `nettest` user, then installs Docker,
several utilities, sets the mDNS address
and performs other setup tasks.
Read the playbook (link above) for details. 

For already-configured computers, run these commands:

```bash
mkdir nettest-portable && cd nettest-portable
curl -fsSLO https://raw.githubusercontent.com/richb-hanover/nettest-portable/main/docker-compose.yml
docker compose pull && docker compose up -d
```

To update to the latest release later, run this in the same directory:

```bash
cd nettest-portable
docker compose pull && docker compose up -d
```

## About this project

This Docker container was created by
[Rich Brown](mailto:richb.hanover@gmail.com)
because he needed a tool to test his home network,
and wondered why such a thing didn't already exist.

Read more of Rich's ruminations at his blog:
[Random Neurons Firing](https://randomneuronsfiring.com).
