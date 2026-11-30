Reference path:
```
ttp://get/vrrp.txt
```

---



Template to parse and normalize Arista EOS VRRP interface configuration.

This template requires output of:

- `show running-config section vrrp|!`

Both legacy and current EOS syntax are supported, including `ip` and `ipv4`
virtual addresses, IPv6 virtual addresses, `priority` and `priority-level`,
and text or IETF MD5 peer authentication. Authentication credentials are not
included in normalized output. IPv4 defaults to VRRPv2 unless version 3 is
configured explicitly; IPv6 uses VRRPv3. The default VRRP priority is 100.

Returns a normalized list of dictionaries with these keys:

- `interface` - interface name string
- `vrf` - interface VRF name or `null` when no VRF is configured
- `group` - VRRP group number integer
- `protocol` - normalized protocol version (`vrrpv2` or `vrrpv3`)
- `virtual_address` - virtual IPv4 or IPv6 address string
- `priority` - VRRP priority integer
- `authentication_type` - authentication type string or `null`

Example normalized output (YAML):

```yaml
- interface: Vlan50
  vrf: CUSTOMER_A
  group: 10
  protocol: vrrpv2
  virtual_address: 10.10.4.10
  priority: 200
  authentication_type: text
```




Template to parse and normalize Cisco IOS-XR VRRP formal configuration.

This template requires output of:

- `show running-config formal router vrrp`
- `show run formal interface | inc vrf`

Configuration belonging to the same interface, address family, and VRRP group
is combined by the TTP group hierarchy. The default VRRP priority of 100 is
returned when priority is not explicitly configured. Text authentication
credentials are not included in the normalized output. IPv4 defaults to
VRRPv2 unless a version is configured explicitly; IPv6 uses VRRPv3.

Returns a normalized list of dictionaries with these keys:

- `interface` - interface name string
- `vrf` - interface VRF name or `null` when no VRF is configured
- `group` - VRRP group number integer
- `protocol` - normalized protocol version (`vrrpv2` or `vrrpv3`)
- `virtual_address` - virtual IPv4 or IPv6 address string
- `priority` - VRRP priority integer
- `authentication_type` - authentication type string or `null`

Example normalized output (YAML):

```yaml
- interface: BVI123
  vrf: CUSTOMER_A
  group: 1
  protocol: vrrpv2
  virtual_address: 123.123.123.97
  priority: 123
  authentication_type: text
```




Template to parse and normalize Cisco NX-OS VRRPv3 configuration.

This template accepts output collected with any of these commands:

- `show running-config vrrp`
- `show running-config vrrpv3`

Also requires `show run interface | inc "interface|vrf"` for interface VRF assignments.

IPv4 and IPv6 address families, multiple interfaces and groups, primary
addresses with or without the `primary` keyword, and explicit or default
priorities are supported. Secondary virtual addresses are not returned. The
default VRRP priority is 100. VRRPv3 does not provide authentication, so
`authentication_type` is returned as `null`.

Returns a normalized list of dictionaries with these keys:

- `interface` - interface name string
- `vrf` - interface VRF name or `null` when no VRF is configured
- `group` - VRRP group number integer
- `protocol` - always `vrrpv3`
- `virtual_address` - primary virtual IPv4 or IPv6 address string
- `priority` - VRRP priority integer
- `authentication_type` - always `null`

Example normalized output (YAML):

```yaml
- interface: Vlan20
  vrf: CUSTOMER_A
  group: 10
  protocol: vrrpv3
  virtual_address: 20.1.1.1
  priority: 150
  authentication_type: null
```




Template to parse and normalize Juniper Junos VRRP configuration.

This template requires output of:

- `show configuration | display inheritance | display set | match vrrp`
- `show configuration routing-instances | display inheritance | display set | match interface`

Statements belonging to the same interface address and VRRP group are merged.
The default Junos VRRP priority of 100 is returned when priority is not
explicitly configured. IPv4 defaults to VRRPv2 unless the global
`set protocols vrrp version-3` statement is present; IPv6 uses VRRPv3.

Returns a normalized list of dictionaries with these keys:

- `interface` - logical interface name string
- `vrf` - routing-instance name or `null` when the interface has no assignment
- `group` - VRRP group number integer
- `protocol` - normalized protocol version (`vrrpv2` or `vrrpv3`)
- `virtual_address` - virtual IPv4 or IPv6 address string
- `priority` - VRRP priority integer
- `authentication_type` - authentication type string or `null`

Example normalized output (YAML):

```yaml
- interface: ae123.123
  vrf: null
  group: 1
  protocol: vrrpv2
  virtual_address: 123.123.102.233
  priority: 123
  authentication_type: md5
```




---

<details><summary>Template Content</summary>
```
<template name="vrrp" results="per_template">
<doc>
Getter template to parse VRRP configuration from network devices.

Supported platforms:

- Arista EOS
- Cisco IOS-XR
- Cisco NX-OS
- Juniper Junos

Returns a normalized list of dictionaries, each dictionary has these keys:

- 'interface' - logical interface name string
- 'vrf' - VRF name or 'null'
- 'group' - VRRP group number integer
- 'protocol' - normalized protocol version ('vrrpv2' or 'vrrpv3')
- 'virtual_address' - virtual IPv4 or IPv6 address string
- 'priority' - VRRP priority integer
- 'authentication_type' - authentication type string or 'null'

Example normalized output (YAML):

'''yaml
- interface: ae123.123
  vrf: null
  group: 1
  protocol: vrrpv2
  virtual_address: 123.123.102.233
  priority: 123
  authentication_type: md5
'''

</doc>

<extend template="ttp://platform/arista_eos_show_running_config_section_vrrp.txt"/>

<extend template="ttp://platform/cisco_xr_show_running_config_formal_router_vrrp.txt"/>

<extend template="ttp://platform/cisco_nxos_show_running_config_vrrpv3.txt"/>

<extend template="ttp://platform/juniper_junos_show_configuration_pipe_display_set_pipe_match_vrrp.txt"/>

</template>

```
</details>