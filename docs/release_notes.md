# Release Notes

## 0.6.24

### BUGS

1. Fixed the Juniper Junos `vlans` getter omitting untagged VLAN membership
   for interfaces with `family ethernet-switching vlan members` configured
   and no explicit `interface-mode`. The getter now defaults to access mode.
2. Fixed the `interfaces` getter to trim leading and trailing whitespace from
   descriptions on A10, Arista EOS, Cisco IOS, Cisco IOS-XR, Cisco NX-OS, and
   Juniper Junos.
3. Fixed description parsing in platform, YANG, and integration templates to
   trim surrounding whitespace and preserve repeated spaces within descriptions.

---

## 0.6.23

### BUGS

1. Fixed the Arista EOS `vlans` getter assigning interface descriptions to
   VLANs. The getter now collects `show run section vlan|!` to retain `!`
   separators between configuration stanzas.
2. Fixed the Arista EOS `interfaces` getter collection command to preserve
   `!` stanza separators by using `show running-config section interface|!`.
3. Fixed the Arista EOS `vrfs` getter collection command to preserve `!` stanza
   separators by using `show running-config section vrf|!`.
4. Fixed the Arista EOS `vrrp` getter collection command to preserve `!` stanza
   separators by using `show running-config section vrrp|!`.

---

## 0.6.22

### BUGS

1. Fixed the Cisco IOS XR and Juniper Junos `bgp_neighbors` getter omitting
   configured dynamic peer ranges when no operational session exists.

### ENHANCEMENTS

1. Added `remote_address_range` to BGP neighbor records. Cisco IOS XR and
   Juniper Junos report configured ranges and populate the field on matching
   operational peers. Peers without a resolved range return `null`.
2. Enhanced Juniper Junos BGP configuration parsing to collect group settings
   and combine repeated import and export policies.
   Global Junos BGP records now report `vrf: default`.

---

## 0.6.21

### TEMPLATES

New templates contributed by [**ggiesen**](https://github.com/ggiesen) 🚀:

1. Added the `arp` getter for Arista EOS, Cisco ASA, Cisco IOS, Cisco IOS-XR,
   Cisco NX-OS, Fortinet FortiOS, Juniper Junos, and Linux. Records include
   IPv4 and IPv6 neighbors, normalized MAC addresses, interfaces, VRFs, ages
   in seconds, and neighbor states.
2. Added interface-to-VRF mapping support where neighbor tables do not identify
   the VRF. Cisco IOS accepts the VRF name through the `vrf` template variable.
3. Cisco IOS, Cisco ASA, and Fortinet templates accept combined command output
   through a single default input.

---

## 0.6.20

### TEMPLATES

New templates contributed by [ggiesen](https://github.com/ggiesen) 🚀:

1. Added Cisco ASA `show bgp neighbors` template for the `bgp_neighbors` getter,
   including IPv6 neighbors and BGP running configuration.
2. Added Cisco ASA `show interface` template for the `interfaces_status` getter.
3. Added Fortinet `get router info bgp neighbors` template for the
   `bgp_neighbors` getter.
4. Added the `ping` getter and platform templates for Arista EOS, Cisco ASA,
   Cisco IOS, Cisco NX-OS, and Linux, with shared normalization of destination,
   packet counts, packet loss, and round-trip min/avg/max times in milliseconds.

### BUGS

1. Fixed the Arista EOS `vrfs` getter to include interfaces assigned with
   `vrf forwarding <name>`.
2. Updated the Cisco IOS `vrfs` getter to collect `show running-config vrf`.

---

## 0.6.19

### BUGS

1. Fixed the Cisco IOS `vrfs` getter collection commands to include
   `show running-config | section interface`, so VRF records include their
   assigned interfaces.

---

## 0.6.18

### ENHANCEMENTS

1. Enhanced the `vrrp` getter with interface VRF data for all supported platforms.
   Records include `vrf`, defaulting to `null` when no assignment is found.

### BUGS

1. Fixed the Arista EOS `interfaces` getter omitting `ip virtual-router address`
   values. Virtual addresses now appear in `ipv4_addresses` with role `vip`
   and the prefix of the matching interface subnet.

---

## 0.6.17

### ENHANCEMENTS

1. Enhanced Cisco IOS `bgp_neighbors` with `show running-config | section bgp`.
   Local AS now comes from neighbor or inherited peer-group `local-as`, falling
   back to the BGP process ASN. Configuration also supplies descriptions,
   update sources, peer groups, and route maps, with direct neighbor settings
   taking precedence over inherited settings.

### BUGS

1. Removed unsupported `local AS` patterns from Cisco IOS BGP neighbor output
   parsing. Local AS values are now collected from BGP configuration.

---

## 0.6.16

### BUGS

1. Enahnced juniper vlans collection command, to account for legacy devices failures with old command.

---

## 0.6.15

### TEMPLATES

1. Added Cisco IOS support to the `bgp_neighbors` getter using
   `show ip bgp all neighbors`, merging repeated neighbors across address families
   and preserving VRF-specific sessions.
2. Added Cisco IOS support to the `lldp_neighbors` getter using
   `show lldp neighbors detail`, including normalized chassis MAC addresses
   and the first advertised management IP.

### BUGS

1. Fixed the Juniper Junos `vlans` getter raising `KeyError: 'vid'` when a
   VLAN has a description but no `vlan-id` configured. VLAN entries without
   an ID are now skipped, allowing valid VLAN records to be returned.

---

## 0.6.14

### ENHANCEMENTS

1. Enhanced the Juniper Junos `bgp_communities` getter to collect routing-instance
   VRF targets, deduplicate them against policy communities and other instances,
   and derive missing community names as `<instance>_L2VPN_RT` or
   `<instance>_L3VPN_RT` from the configured instance type.
2. Enhanced the Cisco IOS-XR `bgp_communities` getter to collect VRF and EVPN
   route targets from formal configuration, prefer existing RPL community names,
   deduplicate target values, and derive missing names as `<vrf>_L3VPN_RT` or
   `<evi>_L2VPN_RT`.

---

## 0.6.13

### ENHANCEMENTS

1. Enhanced the Cisco NX-OS `interfaces` getter to recognize
   `fabric forwarding mode anycast-gateway` and assign the `anycast` IP address
   role to IPv4 and IPv6 addresses on the interface, preserving the
   `secondary` role on secondary addresses.

### BUGS

1. Fixed the Juniper Junos `interfaces` getter to default to `access` mode
   and populate `untagged_vlan` when ethernet-switching VLAN membership is
   configured without an explicit `interface-mode`. Explicit trunk mode and
   `vlan members all` retain their existing behavior.
2. Fixed the `interfaces` getter to normalize IPv6 address values to lowercase
   across all supported platforms, including Juniper virtual gateway addresses.

---

## 0.6.12

### ENHANCEMENTS

1. Enhanced the Cisco NX-OS `bgp_neighbors` getter with
   `show running-config section bgp` output. Neighbor records now include
   local AS numbers and inherited peer-template names from BGP configuration.

### BUGS

1. Fixed the Cisco IOS, Arista EOS, and Cisco NX-OS `vrfs` getters raising
   `KeyError: 'vrf'` when interface configuration includes an interface without
   a VRF assignment. Unassigned interfaces are now ignored.

---

## 0.6.11

### BUGS

1. Fixed the Juniper Junos `interfaces` getter to classify
   `family ethernet-switching vlan members all` as `tagged-all`, with an empty
   tagged VLAN list, even without an explicit trunk mode statement.
2. Fixed the Cisco IOS, Cisco NX-OS, and Arista EOS `interfaces` getters to
   classify explicit `switchport trunk allowed vlan all` configuration as
   `tagged-all`, with an empty tagged VLAN list.

### ENHANCEMENTS

1. Changed the Juniper Junos `interfaces` getter to report IPv4 and IPv6
   `virtual-gateway-address` entries with the `vip` IP address role.
2. Enhanced the Cisco IOS-XR `bgp_neighbors` getter with
   `show run formal router bgp | inc neighbor` output. Neighbor records now
   include peer group settings, direct neighbor overrides, update source, and
   import and export policies collected across address families.

---

## 0.6.10

### BUGS

1. Fixed the Juniper Junos `interfaces` getter to detect logical interfaces
   from any `set interfaces <name> unit <unit> ...` configuration, including
   statements whose properties are not otherwise parsed by the template.

---

## 0.6.9

### BUGS

1. Fixed the Cisco IOS-XR `vrfs` getter to ignore non-unicast address families,
   such as IPv4 flowspec and multicast, when parsing route targets and route
   policies.

---

## 0.6.8

### BUGS

1. Fixed VLAN getter processing to silently ignore VLAN IDs outside the valid
   range of 1 through 4095, including Juniper Junos IRB unit 0 configuration.
2. Fixed the Juniper Junos VLAN getter to classify a logical interface as
   untagged when its VLAN ID matches the parent interface's native VLAN ID,
   instead of marking the logical interface as tagged and the parent as
   untagged.

---

## 0.6.7

### ENHANCEMENTS

1. Enhanced Juniper Junos getter collection commands that use `display set`
   to include `display inheritance`, ensuring inherited configuration is
   included in parser input.

---

## 0.6.6

### ENHANCEMENTS

1. Added A10 support to the `bgp_asn` getter using filtered partition
   configuration output for local `router bgp` and neighbor `remote-as`
   statements.
2. Enhanced the `interfaces` getter IPv4 and IPv6 output with an
   `ip_address_role` field. Roles identify loopback and secondary addresses,
   plus Juniper Junos anycast virtual-gateway and VRRP virtual addresses;
   ordinary addresses use an empty role.

### BUGS

1. Fixed the Arista EOS `vrfs` getter failing when a device has VRF
   configuration without a `router bgp` section. The parser now uses a named
   BGP group and consistently passes a dictionary to the normalizer, including
   when BGP or interface configuration is absent.

---

## 0.6.5

### ENHANCEMENTS

1. Enhanced the `vlans` getter to return tagged and untagged interface
   membership, create VLAN records from interface encapsulation and SVI, BVI,
   or IRB names, resolve Juniper Junos VLAN-name membership, and support Cisco
   IOS-XR interface encapsulation and BVI output.
2. Enhanced the `vrfs` getter to return the interfaces assigned to each VRF
   and return route targets and policies under nested `ipv4` and `ipv6`
   address-family records. Arista and NX-OS EVPN route targets are excluded.

### BUGS

1. Fixed Arista EOS interface parsing for `encapsulation dot1q vlan`
2. A10 show hardware parser fixed to include AX platform parsing

---

## 0.6.4

### ENHANCEMENTS

1. Enhanced the `vrrp` getter to extract the VRRP protocol version and return
   it as `protocol`, normalized to either `vrrpv2` or `vrrpv3`.

### BUGS

1. Fixed the Cisco NX-OS `vrrp` getter to support output collected using
   `show running-config vrrp`, while retaining support for
   `show running-config vrrpv3`.

---

## 0.6.3

### TEMPLATES

1. Added a `vrrp` getter for Arista EOS, Cisco IOS-XR, Cisco NX-OS, and Juniper
   Junos using `show running-config section vrrp`, `show running-config formal
   router vrrp`, `show running-config vrrpv3`, and `show configuration |
   display set | match vrrp` output, respectively. Normalized records include
   the extracted `protocol` as either `vrrpv2` or `vrrpv3`.

### BUGS

1. Fixed Cisco IOS-XR `interfaces` getter parsing for `encapsulation untagged`
   subinterfaces to set access mode and derive the untagged VLAN ID from the
   interface suffix.

---

## 0.6.2



### BUGS

1. Fixed Juniper Junos `interfaces` getter parsing to preserve quotation marks
   in quoted `description` values from `display set` output.

---

## 0.6.1

### ENHANCEMENTS

1. Enhanced the `vrfs` getter to include `instance_type` in normalized VRF
   records, preserving Juniper Junos routing-instance types and setting `vrf`
   for other supported platforms.

### BUGS

1. Fixed Juniper Junos `interfaces` getter parsing for `show configuration
   interfaces | display set` to extract multiple IRB interfaces, unquoted unit
   descriptions, and VRRP `virtual-address` IPv4 values.
2. Fixed interface getter scripts to normalize duplex values to lowercase.
3. Fixed Juniper Junos `bgp_asn` parsing to ignore non-numeric
   `autonomous-system` option values.

---

## 0.6.0

### FEATURES

1. Added `list_getter_platforms(getter=...)` to list platform names and aliases
   supported by a getter template.
2. Added `is_getter_supported(platform=..., getter=...)` to check whether a
   getter template supports a platform before parsing output.

### CHANGES

1. Enhanced `bgp_asn` parsing with a required `local_asn` boolean in normalized
   results and the Pydantic model. Router, `autonomous-system`, and `local-as`
   values are marked as local, while `remote-as` and `peer-as` values are marked
   as non-local across all supported platforms.

---

## 0.5.15

### BUGS

1. Fixing juniper vlan parsing for interfaces to extract vlans by name strings

---

## 0.5.14

### BUGS

1. Fixing MTU extraction for juniper show interfaces
2. Ficing community extraction for Junipers by correcting command to run

---

## 0.5.13

### TEMPLATES

1. Added A10 ACOS `show interfaces` support to the `interfaces_status` getter
   for normalized physical Ethernet, Virtual Ethernet, and trunk interface
   state, properties, counters, errors, and rates.
2. Updated the Juniper Junos `show interfaces` parser to support Ethernet
   link-level output that reports `LAN-PHY mode` and interface speed without
   an `MRU` field.
3. Added A10 ACOS `show lldp neighbors` support to the `lldp_neighbors` getter
   for normalized local and remote interface details, system identity, chassis
   ID, port description, and management address.
4. Added Cisco NX-OS `show ip bgp neighbors vrf all` support to the
   `bgp_neighbors` getter, including session state, VRF, timers, uptime,
   interface, multihop TTL, route policies, address families, and prefix counts.
5. Corrected the Cisco NX-OS `vrfs` getter collection command to
   `show running-config | section "vrf context"` and aligned the platform
   template and test fixture names with the command.
6. Added Cisco NX-OS `show lldp neighbors detail` support to the
   `lldp_neighbors` getter for normalized local and remote interface details,
   system identity, chassis ID, port description, and management address.
7. Added A10 ACOS `show ip bgp neighbors` support to the `bgp_neighbors`
   getter for normalized session state, addresses, ASNs, peer groups, timers,
   uptime, route maps, address families, and prefix counts.

### BUGS

1. Fixed duplicate records from the Cisco NX-OS `vlans` getter when VLAN
   list/range declarations overlap with individual definition blocks. Named
   records are preferred, with the later record retained otherwise.
2. Fixed generated documentation paths for mixed-case template filenames and
   removed stale generated pages, preventing missing-nav and orphan-page
   warnings from MkDocs.

---

## 0.5.12

### TEMPLATES

1. Updated interface getters to set interface type to `virtual` when the interface has a parent.
2. Added `ttp://get/bgp_asn.txt` getter support for Cisco IOS-XR formal BGP
   configuration, returning unique `asn` and `description` records from router,
   `remote-as`, and `local-as` statements.
3. Added Juniper Junos support to the `bgp_asn` getter for global and
   routing-instance `autonomous-system`, `local-as`, and `peer-as` statements.
4. Added Arista EOS support to the `bgp_asn` getter for router, peer-group,
   neighbor, and VRF `remote-as` and `local-as` configuration.
5. Added Cisco NX-OS support to the `bgp_asn` getter for router, peer-template,
   neighbor, and VRF `remote-as` and `local-as` configuration.
6. Added Cisco IOS support to the `bgp_asn` getter for router, peer-group,
   neighbor, and VRF address-family `remote-as` and `local-as` configuration.

---

## 0.5.11

### TEMPLATES

1. Added `ttp://get/interfaces_status.txt` getter template for normalized operational interface status, counters, errors, speeds, and rates across Arista EOS, Cisco IOS, Cisco IOS-XR, Cisco NX-OS, and Juniper Junos.
2. Added `ttp://get/bgp_communities.txt` getter template for normalized concrete BGP community-set records with `value`, `type`, and `name` keys; community patterns are excluded.
3. Added Cisco IOS-XR BGP community parsing using `ttp://platform/cisco_xr_show_rpl_community_set.txt` for `show rpl community-set`, `show rpl extcommunity-set`, and `show rpl large-community-set` command output.
4. Added Juniper Junos BGP community parsing using `ttp://platform/juniper_junos_show_configuration_policy_options_community_pipe_display_set.txt` for `show configuration policy-options community | display set` command output.
5. Added Cisco IOS BGP community parsing using `ttp://platform/cisco_ios_show_running_config_pipe_include_community_list.txt` for `show running-config | include community-list` command output.
6. Added Arista EOS BGP community parsing using `ttp://platform/arista_eos_show_running_config_pipe_include_community_list.txt` for `show running-config | include community-list` command output.
7. Added Cisco NX-OS BGP community parsing using `ttp://platform/cisco_nxos_show_running_config_rpm.txt` for `show running-config rpm` command output.

---

## 0.5.10

### TEMPLATES

1. Added VLAN getter template using `ttp://get/vlans.txt` to return normalized
   VLAN records with `vid`, `name`, and `description` keys.
2. Added Arista EOS VLAN parsing support using
   `ttp://platform/arista_eos_show_running_config_section_vlan.txt` for
   `show running-config section vlan` command output.
3. Added Cisco IOS VLAN parsing support using
   `ttp://platform/cisco_ios_show_running_config_pipe_section_vlan.txt` for
   `show running-config | section vlan` command output.
4. Added Cisco NX-OS VLAN parsing support using
   `ttp://platform/cisco_nxos_show_running_config_vlan.txt` for
   `show running-config vlan` command output.
5. Added Juniper Junos VLAN parsing support using
   `ttp://platform/juniper_junos_show_configuration_vlans_pipe_display_set.txt`
   for `show configuration vlans | display set` command output.

---

## 0.5.9

### TEMPLATES

1. Added Cisco NX-OS inventory parsing support using
   `ttp://platform/cisco_nxos_show_inventory_pipe_json_pretty.txt` for
   `show inventory | json-pretty` command output.
2. Updated `ttp://get/inventory.txt` to use the Cisco NX-OS
   `show inventory | json-pretty` platform template.
3. Added A10 hardware parsing support using
   `ttp://platform/a10_show_hardware.txt` for `show hardware` command output.
4. Updated `ttp://get/inventory.txt` to include A10 inventory parsing through
   the `show hardware` platform template.
5. Added Linux interface parsing support using
   `ttp://platform/linux_ip_address_show.txt` for `ip address show` command
   output.
6. Updated `ttp://get/interfaces.txt` to include Linux interface parsing.
7. Added Cisco NX-OS interface parsing support using
   `ttp://platform/cisco_nxos_show_running_config_interface.txt` for
   `show run formal interface | inc vrf` command output.
8. Updated `ttp://get/interfaces.txt` to include Cisco NX-OS interface parsing.
9. Added Cisco IOS inventory parsing support using
   `ttp://platform/cisco_ios_show_inventory.txt` for `show inventory` command
   output.
10. Updated `ttp://get/inventory.txt` to include Cisco IOS inventory parsing.
11. Added Cisco IOS interface parsing support using
   `ttp://platform/cisco_ios_show_running_config_pipe_section_interface.txt`
   for `show running-config | section interface` command output.
12. Updated `ttp://get/interfaces.txt` to include Cisco IOS interface parsing.
13. Added A10 interface parsing support using
   `ttp://platform/a10_show_running_config_partition_config_all_pipe_section_interface.txt`
   for `show running-config partition-config all | section interface` command
   output.
14. Updated `ttp://get/interfaces.txt` to include A10 interface parsing.

### CHANGES

1. Added `InventoryRecord` Pydantic model in `ttp_templates/utils/models.py` to
   validate normalized inventory records.
2. Moved inventory transformation logic out of TTP template macros and into
   dedicated utility modules:
   - `ttp_templates/utils/arista_eos_process_show_inventory_pipe_json.py`
   - `ttp_templates/utils/cisco_ios_process_show_inventory.py`
   - `ttp_templates/utils/cisco_nxos_process_show_inventory_pipe_json_pretty.py`
   - `ttp_templates/utils/cisco_xr_process_show_inventory.py`
   - `ttp_templates/utils/juniper_junos_process_show_chassis_hardware_pipe_json.py`
3. Updated Arista EOS, Cisco IOS, Cisco NX-OS, Cisco IOS-XR and Juniper Junos
   inventory templates to import their processing functions from
   `ttp_templates/utils/` and return validated normalized records.
4. Added `BgpNeighborRecord` Pydantic model and updated Arista EOS, Cisco IOS-XR
   and Juniper Junos BGP neighbor utility functions to validate normalized
   neighbor records before returning them.
5. Updated Arista EOS and Juniper Junos LLDP neighbor utility functions to use
   the existing `LldpNeighborRecord` model for normalized LLDP records.
6. Added `ArpRecord` Pydantic model and updated Cisco IOS and Cisco IOS-XR ARP
   platform templates to validate parsed ARP entries while preserving TTP result
   structure.
7. Updated A10 `show hardware` parsing to validate normalized inventory records
   with the existing `InventoryRecord` model using
   `ttp_templates/utils/a10_process_show_hardware.py`.
8. Added `ttp_templates/utils/linux_process_ip_address_show.py` to normalize
   Linux operational interface output and validate it with
   `InterfaceConfigRecord`.
9. Added `ttp_templates/utils/cisco_nxos_process_show_running_config_interface.py`
   to normalize Cisco NX-OS interface configuration output and validate it with
   `InterfaceConfigRecord`.
10. Added
   `ttp_templates/utils/cisco_ios_process_show_running_config_pipe_section_interface.py`
   to normalize Cisco IOS interface configuration output, including dot1Q and
   QinQ subinterfaces, and validate it with `InterfaceConfigRecord`.
11. Added
   `ttp_templates/utils/a10_process_show_running_config_partition_config_all_pipe_section_interface.py`
   to normalize A10 interface configuration output and validate it with
   `InterfaceConfigRecord`.

### TESTS

1. Added Cisco NX-OS inventory mock data and expected output under
   `test/platform/cisco_nxos/show_inventory_pipe_json_pretty/`.
2. Extended `test/test_get_inventory.py` to validate Cisco NX-OS inventory
   parsing through the `get/inventory` getter.
3. Added A10 `show hardware` mock data and expected output under
   `test/platform/a10/show_hardware/`.
4. Extended `test/test_get_inventory.py` to validate A10 inventory parsing
   through the `get/inventory` getter.
5. Added Linux `ip address show` mock data and expected output under
   `test/platform/linux/ip_address_show/`.
6. Added Cisco NX-OS `show run formal interface | inc vrf` mock data and expected
   output under `test/platform/cisco_nxos/show_running_config_interface/`.
7. Added Cisco IOS `show inventory` mock data samples and expected output under
   `test/platform/cisco_ios/show_inventory/`.
8. Added Cisco IOS `show running-config | section interface` mock data samples
   and expected output under
   `test/platform/cisco_ios/show_running_config_pipe_section_interface/`,
   including a QinQ subinterface sample.
9. Added A10 `show running-config partition-config all | section interface`
   anonymized mock data and expected output under
   `test/platform/a10/show_running_config_partition_config_all_pipe_section_interface/`.

### DOCS

1. Merged template guidelines into `docs/contribute.md` and rewrote the
   guidance as an AI-friendly step-by-step workflow for adding templates.
2. Updated `CLAUDE.md`, `mkdocs.yml` and generated template reference pages to
   document the new template workflow.
3. Updated `docs/getters_support_matrix.md` to note Cisco NX-OS inventory
   getter support with `show inventory | json-pretty`.
4. Added generated template reference docs and mkdocs navigation entry for
   `ttp://platform/a10_show_hardware.txt`.
5. Updated getter support matrix and generated inventory getter reference docs
   to include A10 inventory support.
6. Updated getter support matrix to include Linux interface getter support.
7. Updated getter support matrix to include Cisco NX-OS interface getter
   support.
8. Updated getter support matrix to include Cisco IOS inventory getter support.
9. Updated getter support matrix to include Cisco IOS interface getter support.
10. Updated getter support matrix to include A10 interface getter support.



---

## 0.5.8

### BUGS

1. Fixing `juniper_junos_process_show_configuration_interfaces_pipe_display_set` untagged_vlan vlan handling for juniper subinterfaces - set mode to access and populate untagged_vlan correctly
2. Fixing `juniper_junos_process_show_configuration_interfaces_pipe_display_set` to not assing parent for any logical interface like `gr` or `lt` or `lo0`

---

## 0.5.7

### BUGS

1. Fixing `cisco_xr_show_bgp_neighbors.txt` template dynamic BGP peers ASN parsing
2. Fixing `juniper_junos_process_show_configuration_interfaces_pipe_display_set` extraction of ips for interfaces with virtual gateways
3. Fixing `juniper_junos_process_show_configuration_interfaces_pipe_display_set` parent assignment logic - skip it for irb and lo0 interfaces
4. Fixing `juniper_junos_process_show_configuration_interfaces_pipe_display_set` to check if bridge port has sub-interface when trying to derive untagged vlan

---

## 0.5.6

### CHANGES

1. Changing `get/interfaces` `lag` to be a parent lag name and adding `lag_id` attribute
2. `get/interfaces` for Arista adding interfaces speeds map
3. Enhancing `get/interfaces` for Arista to calculate access VLAN id for SVI interfaces
4. Changing `vrf` to be `None` for get bgp peerings, if BGP peering belongs to global/default/master VRF

### TEMPLATES

1. Added `platform/cisco_xr_show_running_config_interface.txt` refactoring to alight with interfaces getter data
2. Added `platform/juniper_junos_show_configuration_interfaces_pipe_display_set.txt` template
3. Added `platform/arista_eos_show_lldp_neighbors_detail_pipe_json.txt` template
4. Added `get/lldp_neighbors.txt` getter template supporting Arista EOS
5. Added `platform/juniper_junos_show_lldp_neighbors_detail_pipe_display_json.txt` template

---

## 0.5.5

### CHANGES

1. Changing Arista EOS bgp neighbor template to use "show ip bgp .." command instead of "show bgp .." command

---

## 0.5.4

### BUGS

1. Fixing VRF handling for `platform/cisco_xr_show_bgp_neighbors.txt` template.
2. Fixing BGP peer local ip handling for `platform/cisco_xr_show_bgp_neighbors.txt` template for newer IOS XR syntax
3. Fixing bgp peer group extraction for `platform/arista_eos_show_bgp_neighbors_vrf_all_pipe_json.txt` template for newer JSON format

---

## 0.5.3

### TEMPLATES

1. platform/arista_eos_show_running_config_section_interface
2. get/interfaces.txt

### CHANGES

1. bgp neighbors templates now return local_as and remote_as as integers not strings.
2. Removed filtering of built-in modules for Junos inventory in get_inventory getter.

---

## 0.5.2

### TEMPLATES

1. platform/arista_eos_show_bgp_neighbors_vrf_all_pipe_json.txt
2. get/bgp_neighbors.txt
3. platform/juniper_junos_show_bgp_neighbor_pipe_display_json.txt
4. platform/cisco_xr_show_bgp_neighbors.txt

---

## 0.5.1

### CHANGES

1. Enhancing `get` results return to return only parsing result for matched template

---

## 0.5.0

### Features

- **`get` template collection** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ new `ttp_templates/get/` directory holds getter templates
  modelled after [NAPALM getters](https://napalm.readthedocs.io/en/latest/base.html). Each
  getter bundles platform-specific `<extend>` references and returns a normalised,
  platform-agnostic structure regardless of which vendor's output is supplied.

- **`inventory` getter template** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ first getter: `get/inventory.txt` supports
  Cisco IOS-XR (`cisco_xr`), Cisco NXOS (`cisco_nxos`, `nxos`), Arista EOS
  (`arista_eos`, `eos`), and Juniper Junos (`juniper_junos`, `junos`).
  Returns a list of dicts with keys `slot`, `description`, `module`, `serial`.

- **`get_template(get=...)` argument** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ `get_template` now accepts a `get` keyword
  argument to load a getter template by name (e.g. `get_template(get="inventory")`).
  The `.txt` extension is optional.

- **`parse_output(get=..., platform=...)` routing** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ `parse_output` updated to
  handle getter templates: when `get` is supplied the `platform` argument is
  **required** and is used to select the correct platform-specific input section
  inside the getter template. Raises `ValueError` when `platform` is omitted and
  `RuntimeError` when no input in the getter supports the given platform.

- **`list_templates()` includes `"get"` key** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ the dict returned by `list_templates`
  now has a `"get"` top-level key listing all getter template filenames.

- **`list_templates_refs()` new function** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ returns a flat, sorted list of
  `ttp://` URI strings for every template across all collections (`platform`,
  `yang`, `misc`, `get`). Every URI is directly loadable via
  `get_template(path=ref)`. Supports the same `pattern` glob filter as
  `list_templates`.

### Templates

- Added `ttp://get/inventory.txt` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ multi-platform inventory getter template.
- Updated `ttp://platform/cisco_xr_show_inventory.txt` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ added `platform` list
  to the input block for getter routing compatibility.
- Updated `ttp://platform/arista_eos_show_inventory_pipe_json.txt` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ added
  `platform` list with `arista_eos` and `eos` entries.
- Updated `ttp://platform/cisco_nxos_show_inventory_pipe_json_pretty.txt` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ added
  `platform` list with `cisco_nxos` and `nxos` entries.
- Updated `ttp://platform/juniper_junos_show_chassis_hardware_pipe_json.txt` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ added
  `platform` list with `juniper_junos` and `junos` entries.

---

## v0.4.0

### Bugs

- **Bug 1** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ `parse_output` now raises `ValueError` with a descriptive message
  when called without any valid template-locating argument (previously the
  `None` returned by `get_template` was silently forwarded to the TTP
  constructor, causing confusing downstream errors).
- **Bug 2** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ Fixed path-traversal vulnerability (OWASP A01) in `get_template`.
  The resolved template filename is now verified with `os.path.realpath` to
  confirm it falls inside the package directory before the file is opened;
  crafted paths such as `path="../../etc/passwd"` now raise `ValueError`.
- **Bug 3** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ Fixed `list_templates` crashing with `AttributeError` when a
  template file is placed directly inside the `misc/` root directory (rather
  than in a subdirectory). The leaf-assignment logic now checks whether the
  target key already holds a dict; if it does, the files are stored under the
  empty-string sub-key instead of overwriting the dict with a list.
- **Bug 4** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ `list_templates` now returns file lists in sorted alphabetical
  order. Previously `os.walk` / `os.listdir` produced non-deterministic
  ordering across operating systems and filesystems, making the output
  unreliable for callers and difficult to test reliably.
- **Bug 5** ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ Fixed prefix-ambiguity in `short_interface_names` (`ttp_vars.py`).
  The `2GE` patterns `'^Tw'` and `'^Two'` were broad enough to also match
  `TwoHundredGigabitEthernet*` (200GE) names because `2GE` appeared before
  `200GE` in the dict. Negative look-ahead anchors
  (`r'^Tw(?!entyFive|oHundred)'` and `r'^Two(?!Hundred)'`) were added so
  only genuine 2GE interface names are matched.

### Changes

- Python minimum version bumped to 3.10.
- Improved logging throughout all public API functions.
- Improved type hint annotations and converted docstrings to Google format.
- Improved inline comments for clarity.
- Enhancing tests suite

---

## v0.3.2

### Templates

- Added `misc/Netbox` folder with templates for Junos, IOS-XR, and Arista devices configuration.

---

## v0.3.1

### Templates

- Added `ttp://misc/N2G/cli_ip_data/arista_eos.txt` template to parse Arista EOS IP details for N2G L3 diagrams.

---

## v0.3.0

### Features

- Added `list_templates` method to list available templates.

### Bugs

- Fixed Cisco IOS `show running-configuration` to correct command: `show running-config`.
- Updated N2G IOS-XR `cli_ip_data` template to match `ipv4 address 1.1.1.1/32` style config.

### Templates

- Updated all N2G templates to have default input with required commands and platform attributes.

---

## v0.2.0

### Changes

- Moved to Poetry for dependency management.

### Templates

Added templates:

- `ttp://platform/juniper_junos_show_isis_database_verbose_pipe_no_more.txt`
- `ttp://misc/N2G/cli_l2_data/juniper.txt`
- `ttp://misc/N2G/cli_isis_data/juniper.txt`
- `ttp://platform/arista_eos_show_hostname.txt`

Modified templates:

- `ttp://platform/cisco_xr_show_isis_database_verbose.txt` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“ updated produced data structure to key LSPs by hostname.

---

## v0.1.3

### Bugs

- Fixed TTP Templates docs example path formation: the correct path is `ttp://misc/Netmiko/cisco.ios.arp.txt`, not `ttp://misc.Netmiko.cisco.ios.arp.txt`.

### New Templates

- Added N2G templates.

---

## v0.1.2

### Minor Features

- Added support for `get_template` to source a template by path using the `ttp://` URI scheme.
- Added `ttp_vars.py` to repository to store common TTP variables.
- Added `short_interface_names` dictionary in `ttp_vars.py` for use with `resuball` to normalize interface names to shorter abbreviations.

### New Templates

- `misc/Netmiko/cisco.ios.arp.txt`
- `misc/Netmiko/cisco.ios.cfg.ip.txt`
- `misc/Netmiko/cisco.iosxr.arp.txt`
- `misc/Netmiko/huawei.vrp.cfg.ip.txt`
- `yang/openconfig-lldp_cisco_ios.txt`
- `yang/openconfig-lldp_cisco_nxos.txt`
- `yang/openconfig-lldp_cisco_xr.txt`
- `misc/Netmiko/cisco.iosxr.cfg.ip.txt`
- `platform/arista_eos_show_hostname.txt`
