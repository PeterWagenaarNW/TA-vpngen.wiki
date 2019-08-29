# TA-vpngen
VPN Lookup generator for Splunk

This app works a lot like the great [TA-asngen](https://github.com/doksu/TA-asngen) by [@doksu](https://github.com/doksu)(@doksu). It provides a generating command `vpngen`, which downloads the list of VPN/datacenter IP's from https://github.com/ejrv/VPNs/ and then generates a table from the list which can be used as a lookup. As with TA-asngen, IPv6 is not supported.

TA-vpngen has a scheduled search which automatically updates the 'vpn' lookup daily. It's a standard csv lookup and can be used like so:

    ... | lookup vpn ip AS <your_ip_field>

N.B. A custom search command was used rather than a scripted input so as to work better with search head clustering and scripted lookup was not used to prevent users from piping search results to the lookup and DoSing the provider.

---

### INSTALLATION AND CONFIGURATION

- Requirements
- Installation
- Configuration

### USAGE

---

## INSTALLATION AND CONFIGURATION

### Requirements

#### Hardware requirements

- None

#### Software requirements

To function properly, TA-vpngen requires the following software:

- Splunk Enterprise 6.3+

### Installation

As of publication of this document, TA-vpngen is not in Splunkbase. Installing the app, however, is quite easy. In a terminal, go to the folder where Splunk is installed, then go to `etc/apps/`. For instance, in the case of a local OSX install:

    $ cd /Applications/Splunk/etc/apps

Then clone the TA-vpngen repository using:

    $ git clone https://github.com/PeterWagenaarNW/TA-vpngen.git

Restart Splunk afterwards and the app is installed.

### Configuration

#### Lookup size limit

If the maximum size of static lookup files has not yet been increased from the default in your environment, you will need to do so by adding a stanza such as this to limits.conf on your search head/s:

    [lookup]
    max_memtable_bytes=30000000

#### Proxy

If use of a proxy is required, please click 'Manage Apps' under the app menu, find TA-vpnlookup and click 'Set up', then fill in the details. e.g: https://proxy.example.com:3128

#### Create lookup

Run the following search to initially populate the vpn lookup:

    | vpngen | table ip vpn | outputlookup vpn

The lookup will automatically update itself each morning.

### USAGE

The 'vpn' lookup matches the longest CIDR mask for a given IPv4 address and can be used in the same way as any other lookup, however we recommend use of the local=t argument:

    ... | lookup local=t vpn ip AS <your_ip_field>
