Some environments have ipv4+ipv6. Others ipv4 only, or ipv6 only.

The information below is a guideline and needs testing.

# ipv4 only

For ipv4-only environments, such as Xneelo, generate private ipv6 address space with https://cd34.com/rfc4193/

The mac address of the server is required.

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
For ipv6-only environments like some new Hetzner dedicated hosts, it might be feasible to generate an ipv4 addresses in the private ranges and use this:
* 10.0.0.0/8 – 10.255.255.255 (24-bit block)
* 172.16.0.0/12 – 172.31.255.255 (20-bit block)
* 192.168.0.0/16 – 192.168.255.255 (16-bit block)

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
