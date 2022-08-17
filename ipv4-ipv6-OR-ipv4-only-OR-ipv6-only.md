Some environments have ipv4+ipv6. Others ipv4 only, or ipv6 only.

The information below is a guideline and needs testing.

# ipv4 only

For ipv4-only environments, such as Xneelo, generate private ipv6 address space with https://cd34.com/rfc4193/

The mac address of the server is required.

To create a suitable address manually with only `/bin/sh`, the following works (untested for validity):
```
#!/bin/sh

IFS=':'; set $1; unset IFS
printf "fe80::%x:%x:%x:%x\n" $(( 0x${1}${2} ^ 0x200 )) 0x${3}ff 0xfe${4} 0x${5}${6}
```

Example
```
./mac_to_ipv6.sh a8:a1:59:4d:26:b3
fe80::aaa1:59ff:fe4d:26b3
```

Then pass in the generated ipv6 address, along with ipv6 nameservers from a public provider:

Quad9
* 2620:fe::fe
* 2620:fe::9

Google DNS:
* 2001:4860:4860::8888
* 2001:4860:4860::8844

Cloudflare:
* 2606:4700:4700::1111
* 2606:4700:4700::1001 

# ipv6 only
For ipv6-only environments like some new Hetzner dedicated hosts, it might be feasible to generate an ipv4 addresses in the private ranges and use that:
* 10.0.0.0/8
* 172.16.0.0/12
* 192.168.0.0/16

Make sure to enable ipv4 DNS servers such as:

Quad9
* 9.9.9.9
* 149.112.112.112

Google DNS:
* 8.8.8.8
* 8.8.4.4

Cloudflare:
* 1.1.1.1
* 1.0.0.1
