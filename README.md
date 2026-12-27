# Install OAI-CN5G-UPF(eBPF/XDP UPF) on Host

This briefly describes the steps and configuration to build and install [OAI-CN5G-UPF](https://github.com/openairinterface/oai-cn5g-upf).
**It is intended to be prepared for use with [Open5GS](https://github.com/open5gs/open5gs) and [free5GC](https://github.com/free5gc/free5gc).**

**Note. According to [this](https://github.com/orgs/openairinterface/discussions/3), OAI CN codebase has reportedly migrated from [GitLab](https://gitlab.eurecom.fr/oai/cn5g) to [GitHub](https://github.com/openairinterface).**

**In my environment,** when try to make OAI-CN5G-UPF work with Open5GS or free5GC C-Plane, the results of a simple operation confirmation were as follows.
| UPF mode | Generation | Open5GS [[2](#open5gs)] | free5GC |
| --- | --- | --- | --- |
| Simple Switch | 4G | OK | N/A |
| | 5G | OK | NG |
| eBPF/XDP **[1]** | 5G | OK | OK |
1. The eBPF/XDP-based OAI-CN5G-UPF requires the QFI in PDU session container within GTP-U extension header for uplink packets. Therefore, it does not support 4G.

---

### [Sample Configurations and Miscellaneous for Mobile Network](https://github.com/s5uishida/sample_config_misc_for_mobile_network)

---

<a id="toc"></a>

## Table of Contents

- [Simple Overview of OAI-CN5G-UPF and Data Network Gateway](#overview)
- [Build OAI-CN5G-UPF on VM-UP](#build)
  - [Confirmed Version List](#ver_list)
  - [Configuration information for each software component](#config_info)
  - [Install required packages](#install_pkg)
  - [Get patches](#get_patch)
  - [Clone OAI-CN5G-UPF](#clone)
  - [Apply the patches required for operation with Open5GS SMF](#apply_patch_open5gs)
  - [Build and Install OAI-CN5G-UPF](#build_install)
- [Setup OAI-CN5G-UPF on VM-UP](#setup_up)
  - [Create configuration file](#conf)
    - [Enable Framed Routing in eBPF/XDP or Simple Switch mode](#fr)
    - [Change to Simple Switch mode](#ss_conf)
    - [Prevent performance degradation in Simple Switch mode](#performance)
- [Run OAI-CN5G-UPF on VM-UP](#run)
- [Setup Data Network Gateway on VM-DN](#setup_dn)
- [Notes](#notes)
  - [Temporary workaround for connecting with Open5GS](#open5gs)
- [How to capture packets on DPDK ports](#pcap)
- [Sample Configurations](#sample_conf)
  - [For 5G](#5g_conf)
  - [For 4G](#4g_conf)
- [Changelog (summary)](#changelog)

---

<a id="overview"></a>

## Simple Overview of OAI-CN5G-UPF and Data Network Gateway

This describes a simple configuration of OAI-CN5G-UPF and Data Network Gateway, focusing on U-Plane.
**Note that this configuration is implemented with Proxmox VE VMs.**

The following minimum configuration was set as a condition.
- One UPF and Data Network Gateway

The built simulation environment is as follows.

<img src="./images/network-overview.png" title="./images/network-overview.png" width=800px></img>

The eBPF/XDP UPF used is as follows.
- eBPF/XDP UPF - OAI-CN5G-UPF v2.2.1 (2026.12.21) - https://github.com/openairinterface/oai-cn5g-upf

Each VMs are as follows.  
| VM | SW & Role | IP address | OS | CPU<br>(Min) | Mem<br>(Min) | HDD<br>(Min) |
| --- | --- | --- | --- | --- | --- | --- |
| VM-UP | OAI-CN5G-UPF U-Plane | 192.168.0.151/24 | Ubuntu 24.04 | 1 | 6GB | 20GB |
| VM-DN | Data Network Gateway  | 192.168.0.152/24 | Ubuntu 26.04 | 1 | 1GB | 10GB |

The network interfaces of each VM are as follows.
| VM | Device | Model | Linux Bridge | IP address | Interface | XDP |
| --- | --- | --- | --- | --- | --- | --- |
| VM-UP | ~~ens18~~ | ~~VirtIO~~ | ~~vmbr1~~ | ~~10.0.0.151/24~~ | ~~(NAPT NW)~~ ***down*** | -- |
| | ens19 | VirtIO | mgbr0 | 192.168.0.151/24 | (Mgmt NW) | -- |
| | ens20 | VirtIO | vmbr3 | 192.168.13.151/24 | N3 | x |
| | ens21 | VirtIO | vmbr4 | 192.168.14.151/24 | N4 | -- |
| | ens22 | VirtIO | vmbr6 | 192.168.16.151/24 | N6 | x |
| VM-DN | ens18 | VirtIO | vmbr1 | 10.0.0.152/24 | (NAPT NW) | -- |
| | ens19 | VirtIO | mgbr0 | 192.168.0.152/24 | (Mgmt NW) | -- |
| | ens20 | VirtIO | vmbr6 | 192.168.16.152/24 | N6 | -- |

Linux Bridges of Proxmox VE are as follows.
| Linux Bridge | Network CIDR | Interface |
| --- | --- | --- |
| vmbr1 | 10.0.0.0/24 | NAPT NW |
| mgbr0 | 192.168.0.0/24 | Mgmt NW |
| vmbr3 | 192.168.13.0/24 | N3 |
| vmbr4 | 192.168.14.0/24 | N4 |
| vmbr6 | 192.168.16.0/24 | N6 |

The Network Instance, DNN and S-NSSAI are configured as follows.
| Network Instance | DNN | SST | SD |
| --- | --- | --- | --- |
| internet | internet | 1 | -- |

<a id="build"></a>

## Build and Install OAI-CN5G-UPF on VM-UP

<a id="ver_list"></a>

<details><summary><h3>Confirmed Version List</h3></summary>

I simply confirmed the operation of the following versions.
  
| Version | Commit | Date |
| --- | --- | --- |
| 2.2.1+ | `ed7ffc9573946b923feaccac9b81ec759fd9b16c` | 2026.12.21 |
| 2.2.1+ | `617264e3213a8ca1659fd1fb059fad0fb58c1c19` | 2026.12.01 |
| 2.2.1+ | `974452087bd9878b4c9df43cd08bcaf83f21ae59` | 2026.11.27 |
| 2.2.1+ | `7a028b7bef5a8d7a96e0f4b9d7d2fe6e9db726a0` | 2026.10.07 |
| 2.2.1+ | `3ceb6942452a985af47e39007ebf82fb601fb9e0` | 2026.10.02 |
| 2.2.1+ | `4a8d40580b78047f6a2bde8508f7d35354834602` | 2026.09.09 |
| 2.2.1+ | `4b9190a4e1bf9d6d8fa2d8d9c593ce22f6f0b264` | 2026.09.09 |
| 2.2.1+ | `97e4c4cf0d52c1065b9a5814cb84832635684931` | 2026.08.19 |
| 2.2.1+ | `4be56e96acbcc80e5c222bf5fdac04fddb016f0d` | 2026.08.13 |
| 2.2.1+ | `2872d4903f35bf522f14680f45bb7fbef66cbf2f` | 2026.08.04 |
| 2.2.1+ | `cfc346c7dd11fd422e90e094ed75d8eb123f90ed` | 2026.06.05 |
| 2.2.0+ | `486acc3b38acc4e17449b29a52fc7581a4af7653` | 2026.03.26 |
| 2.2.0 | `e025cdfb3a9c18a228f2efe36bd06b9de998554c` | 2025.12.13 |

</details>

<a id="config_info"></a>

### Configuration information for each software component

| Repository / Branch | Commit & Date | Title |
| --- | --- | --- |
| oai-cn5g-upf / develop | `ed7ffc9573946b923feaccac9b81ec759fd9b16c`<br>2026.12.21 | [feat(paging): add paging procedure support](https://github.com/openairinterface/oai-cn5g-upf/commit/ed7ffc9573946b923feaccac9b81ec759fd9b16c) |
| common-build / develop | `4b6721fefdd6805855ea66e4435fa248f0426051`<br>2026.11.23 | [Merge pull request #6 from openairinterface/nghttp2_v1.68.1](https://github.com/openairinterface/oai-cn5g-common-build/commit/4b6721fefdd6805855ea66e4435fa248f0426051) |
| common-src / develop | `7c23b5e068cf19672d1e354a13cf97d42004f7d4`<br>2026.12.23 | [Merge pull request #30 from openairinterface/fix/qos-rule-decode-precedence-qfi](https://github.com/openairinterface/oai-cn5g-common-src/commit/7c23b5e068cf19672d1e354a13cf97d42004f7d4) |

<a id="install_pkg"></a>

### Install required packages

```
# apt install arping
```
If you want to use `xdpdump` command, install `xdp-tools` package.
```
# apt install xdp-tools
```

<a id="get_patch"></a>

### Get patches

First, fix to set QFI for downlink PDR and support GTP-U/UDP/IP(6) value for Outer Header Removal.

- [feat: support GTP-U/UDP/IP(6) value for Outer Header Removal](https://github.com/s5uishida/install_oai_upf/blob/main/patches/feat_ohr_gtpu_udp_ip.patch)
  ```
  # wget https://raw.githubusercontent.com/s5uishida/install_oai_upf/refs/heads/main/patches/feat_ohr_gtpu_udp_ip.patch
  ```

Then, get a patch that assumes that `qer_tc_kern.c.o` is in the same directory as `upf`.
`qer_tc_user.cpp` assumes that `qer_tc_kern.c.o` is installed in unique `/openair-upf/bin`, so this patch will change the assumption.

- [Change the installation location of `qer_tc_kern.c.o`](https://github.com/s5uishida/install_oai_upf/blob/main/patches/install_qer_tc_kern_c_o.patch)
  ```
  # wget https://raw.githubusercontent.com/s5uishida/install_oai_upf/refs/heads/main/patches/install_qer_tc_kern_c_o.patch
  ```

Finally, get the patch to use the PFCP request source port to the same local port used for receiving PFCP requests from the SMF.

- [Fix same UDP port for both PFCP request and response](https://github.com/s5uishida/install_oai_upf/blob/main/patches/fix_same_port_for_pfcp_req_res.patch)
  ```
  # wget https://raw.githubusercontent.com/s5uishida/install_oai_upf/refs/heads/main/patches/fix_same_port_for_pfcp_req_res.patch
  ```

<a id="clone"></a>

### Clone OAI-CN5G-UPF

```
# cd ~
# git clone https://github.com/openairinterface/oai-cn5g-upf
# cd oai-cn5g-upf
# git checkout develop
# git reset --hard ed7ffc9573946b923feaccac9b81ec759fd9b16c
# git submodule update --init --recursive
# cd ~/oai-cn5g-upf/build/common-build
# git checkout develop
# git reset --hard 4b6721fefdd6805855ea66e4435fa248f0426051
# cd ~/oai-cn5g-upf/src/common-src
# git checkout develop
# git reset --hard 7c23b5e068cf19672d1e354a13cf97d42004f7d4
```

<a id="apply_patch_open5gs"></a>

### Apply the patches required for operation with Open5GS SMF

```
# cd ~/oai-cn5g-upf
# patch -p1 < ~/feat_ohr_gtpu_udp_ip.patch
# patch -p1 < ~/install_qer_tc_kern_c_o.patch
# patch -p1 < ~/fix_same_port_for_pfcp_req_res.patch
```

<a id="build_install"></a>

### Build and Install OAI-CN5G-UPF

First, check installed software necessary to build and run UPF. Then, build and Install OAI-CN5G-UPF.
```
# cd ~/oai-cn5g-upf/build/scripts
# ./build_upf -I -f
# ./build_upf -c -V -b Release -j
# cp ~/oai-cn5g-upf/etc/config.yaml /usr/local/etc/oai/config.yaml.orig
# echo "/usr/lib64" >> /etc/ld.so.conf.d/libbpf.conf
# ldconfig
```
If you modify the source codes and rebuild after running the build script once, do the following.
```
# cd ~/oai-cn5g-upf/build/upf/build
# make
[  1%] Built target UDP
...
[100%] Built target upf
# ls upf ./upf_app/kernel/CMakeFiles/qer_tc.dir/tc/qer_tc_kern.c.o
upf  ./upf_app/kernel/CMakeFiles/qer_tc.dir/tc/qer_tc_kern.c.o
```

<a id="setup_up"></a>

## Setup OAI-CN5G-UPF on VM-UP

First, enable IPv4/IPv6 forwarding. Create `99-ip-forward.conf` file in `/etc/sysctl.d` directory as follows.
```
# cat << 'EOF' > /etc/sysctl.d/99-ip-forward.conf
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
EOF
```
Next, apply the changes.
```
# sysctl -p /etc/sysctl.d/99-ip-forward.conf
```

Then, down the default gateway interface `ens18` of the VM-UP and set the VM-DN IP address to default GW on the N6 interface`ens22`.
```
# ip link set dev ens18 down
# ip route add default via 192.168.16.152 dev ens22
```

<a id="conf"></a>

### Create configuration file

First, create a configuration file `config.yaml` in the directory `openair-upf` as follows.
Please refer `/usr/local/etc/oai/config.yaml.orig` for the configuration.

`openair-upf/config.yaml`
```yaml
log_level:
  general: info

register_nf:
  general: no

http_version: 2

nfs:
  nrf:
    host: 192.168.14.111
    sbi:
      port: 8080
      api_version: v1
      interface_name: ens21
  smf:
    host: 192.168.14.111
    sbi:
      port: 8080
      api_version: v1
      interface_name: ens21
    n4:
      interface_name: ens21
      port: 8805
  upf:
    host: 192.168.14.151
    sbi:
      port: 8080
      api_version: v1
      interface_name: ens21
    n3:
      interface_name: ens20
      port: 2152
      nwi: "internet"
    n4:
      interface_name: ens21
      port: 8805
    n6:
      interface_name: ens22
      nwi: "internet"
    n9:
      interface_name: ens20
      port: 2152

snssais:
  - &slice1
    sst: 1

upf:
  support_features:
    enable_bpf_datapath: yes
    enable_qos: yes
    enable_urr: no
    enable_bar: no
    enable_mar: no
    enable_snat: no
    enable_fr: no
    enable_eth_pdu: no
  remote_n6_gw: 192.168.16.152
  upf_info:
    sNssaiUpfInfoList:
      - sNssai: *slice1
        dnnUpfInfoList:
          - dnn: "internet"
  datapath_configuration:
    max_pdu_sessions: 100
    max_pdrs_per_pdu_session: 8
    max_fars_per_pdu_session: 8
    max_qers_per_pdu_session: 8
    max_urrs_per_pdu_session: 4
    max_bars_per_pdu_session: 2
    max_sdf_filters_per_pdu_session: 8
    max_sdf_filter_string_length: 512
    max_upf_interfaces: 4
    n3_rx_threads: 1
    dl_rx_queues: 1
    tun_backpressure: no
    max_upf_redirect_interfaces: 2
    max_arp_entries: 256
    max_application_ids_per_session: 8
    max_traffic_endpoints_per_session: 2
    max_ethernet_packet_filters_per_session: 4
    max_redundant_transmission_params_per_session: 0

dnns:
  - dnn: "internet"
    pdu_session_type: "IPV4"
    ipv4_subnet: "10.45.0.0/16"
```
Of these, the following settings will not be used, but they are set for the purpose of running UPF.
```yaml
nfs:
  nrf:
    host: 192.168.14.111
    sbi:
      port: 8080
      api_version: v1
      interface_name: ens21
  smf:
    host: 192.168.14.111
    sbi:
      port: 8080
      api_version: v1
      interface_name: ens21
    n4:
      interface_name: ens21
      port: 8805
  upf:
    ...
    sbi:
      port: 8080
      api_version: v1
      interface_name: ens21
```

<a id="fr"></a>

#### Enable Framed Routing in eBPF/XDP or Simple Switch mode

To enable Framed Routing in eBPF/XDP or Simple Switch mode, change the configuration file as follows.
```diff
--- config.yaml.orig    2026-03-29 11:05:01.752349449 +0900
+++ config.yaml 2026-03-29 11:15:55.363887200 +0900
@@ -54,7 +54,7 @@
     enable_bar: no
     enable_mar: no
     enable_snat: no
-    enable_fr: no
+    enable_fr: yes
     enable_eth_pdu: no
   remote_n6_gw: 192.168.16.152
   upf_info:
```

<a id="ss_conf"></a>

#### Change to Simple Switch mode

When running UPF in Simple Switch mode instead of eBPF/XDP mode, change the configuration file as follows.
```diff
--- config.yaml.orig    2026-03-29 11:05:01.752349449 +0900
+++ config.yaml 2026-03-29 11:14:34.508818868 +0900
@@ -48,7 +48,7 @@
 
 upf:
   support_features:
-    enable_bpf_datapath: yes
+    enable_bpf_datapath: no
     enable_qos: yes
     enable_urr: no
     enable_bar: no
```

<a id="performance"></a>

#### Prevent performance degradation in Simple Switch mode

To prevent performance degradation in Simple Switch mode, reduce log output by changing the log level as follows.

`openair-upf/config.yaml`
```yaml
log_level:
  general: warning
```

<a id="run"></a>

## Run OAI-CN5G-UPF on VM-UP

First, if there are any XDP programs attached to N3(ens20) and N6(ens22), detach them.
```
# ip link set dev ens20 xdp off
# ip link set dev ens22 xdp off
```
Then, in traffic control, clear the current queuing discipline (qdisc) set on N3(ens20).
```
# tc qdisc delete dev ens20 root
```
Then run UPF.
```
# cd ~/openair-upf
# upf -c config.yaml -o

                  ▓▓▓▓▓▓╗  ▓▓▓▓▓╗ ▓▓╗  ▓▓  ▓▓  ▓▓▓▓▓▓  ▓▓▓▓▓▓▓▓
                 ▓▓╔═══▓▓╗▓▓╔══▓▓╗▓▓║  ▓▓  ▓▓  ▓▓  ▓▓  ▓▓      
                 ▓▓║   ▓▓║▓▓▓▓▓▓▓║▓▓║  ▓▓  ▓▓  ▓▓▓▓▓▓  ▓▓▓▓▓▓  
                 ▓▓║   ▓▓║▓▓╔══▓▓║▓▓║  ▓▓  ▓▓  ▓▓      ▓▓      
                 ╚▓▓▓▓▓▓╔╝▓▓║  ▓▓║▓▓║  ▓▓▓▓▓▓  ▓▓      ▓▓  v3.0
                  ╚═════╝ ╚═╝  ╚═╝╚═╝
                 ───────────────────────────────────────────────────────────────
                 OpenAirInterface  ·  User Plane Function  ·  5G Core · N4
                 3GPP TS 29.244  ·  PFCP V17.10.0  ·  Release 17
                 © OpenAirInterface Software Alliance

Trying to read .yaml configuration file: config.yaml
LTTNG Tracing disabled at build-time!
[2026-12-27 22:16:44.845] [upf_app] [start] ==============================================================================
[2026-12-27 22:16:44.845] [upf_app] [start]                      5G User Plane Function (UPF)
[2026-12-27 22:16:44.845] [upf_app] [start]                         OpenAirInterface
[2026-12-27 22:16:44.845] [upf_app] [start]                       3GPP Rel-17 Compliant
[2026-12-27 22:16:44.845] [upf_app] [start] ==============================================================================
[2026-12-27 22:16:44.845] [upf_app] [start] 
[2026-12-27 22:16:44.845] [upf_app] [start] ┌─────────────────────────────────────────────────────────────────────────────┐
[2026-12-27 22:16:44.845] [upf_app] [start] │                           VERSION INFORMATION                               │
[2026-12-27 22:16:44.845] [upf_app] [start] ├──────────────────────────────┬──────────────────────────────────────────────┤
[2026-12-27 22:16:44.845] [upf_app] [start] │ Git Branch                   │ develop                                      │
[2026-12-27 22:16:44.845] [upf_app] [start] │ Git Commit Hash              │ ed7ffc9                                      │
[2026-12-27 22:16:44.845] [upf_app] [start] │ Git Commit Date              │ Mon Dec 21 09:55:42 2026 +0100               │
[2026-12-27 22:16:44.845] [upf_app] [start] │ Build Time                   │ 2026-12-27 18:42:30                          │
[2026-12-27 22:16:44.845] [upf_app] [start] │ 3GPP Release                 │ Rel-17                                       │
[2026-12-27 22:16:44.845] [upf_app] [start] ├──────────────────────────────┼──────────────────────────────────────────────┤
[2026-12-27 22:16:44.845] [upf_app] [start] │ Kernel Version               │ 6.8.0-163-generic                            │
[2026-12-27 22:16:44.845] [upf_app] [start] │ libbpf Version               │ 1.5                                          │
[2026-12-27 22:16:44.845] [upf_app] [start] │ Compiler                     │ GCC 13.3.0                                   │
[2026-12-27 22:16:44.845] [upf_app] [start] │ Architecture                 │ x86_64                                       │
[2026-12-27 22:16:44.845] [upf_app] [start] │ System Uptime                │ 0d 0h 7m                                     │
[2026-12-27 22:16:44.845] [upf_app] [start] │ UPF Process Uptime           │ 0d 0h 0m                                     │
[2026-12-27 22:16:44.845] [upf_app] [start] ├──────────────────────────────┼──────────────────────────────────────────────┤
[2026-12-27 22:16:44.845] [upf_app] [start] │ Bug Reports                  │ openaircn-user@lists.eurecom.fr              │
[2026-12-27 22:16:44.845] [upf_app] [start] └──────────────────────────────┴──────────────────────────────────────────────┘
[2026-12-27 22:16:44.845] [upf_app] [start] 
[2026-12-27 22:16:44.845] [upf_app] [start] Options parsed
[2026-12-27 22:16:44.845] [config ] [info] Reading NF configuration from config.yaml
[2026-12-27 22:16:44.849] [config ] [debug] Validating configuration of log_level
[2026-12-27 22:16:44.851] [config ] [info] Validating UPF datapath configuration...
[2026-12-27 22:16:44.851] [config ] [info] Estimated BPF map memory usage: 0 MB
[2026-12-27 22:16:44.851] [config ] [info] UPF configuration validation successful
[2026-12-27 22:16:44.852] [config ] [info] Datapath configuration transferred: max_pdu_sessions=100, max_upf_interfaces=4, max_arp_entries=256, n3_rx_threads=1, dl_rx_queues=1, qos_burst_ms=400, qos_shape_ms=0, qos_shape_ul_ms=0
[2026-12-27 22:16:44.852] [config ] [info] ==== OPENAIRINTERFACE upf vBranch: develop Abrev. Hash: ed7ffc9 Date: Mon Dec 21 09:55:42 2026 +0100 ====
[2026-12-27 22:16:44.852] [config ] [info] Basic Configuration:
[2026-12-27 22:16:44.852] [config ] [info]   - log_level..................................: info
[2026-12-27 22:16:44.852] [config ] [info]   - register_nf................................: No
[2026-12-27 22:16:44.852] [config ] [info]   - http_version...............................: 2
[2026-12-27 22:16:44.852] [config ] [info]   TLS:
[2026-12-27 22:16:44.852] [config ] [info]     - Enable TLS.................................: No
[2026-12-27 22:16:44.852] [config ] [info]   - HTTP Request Timeout.......................: 3000 (ms)
[2026-12-27 22:16:44.852] [config ] [info] UPF Configuration:
[2026-12-27 22:16:44.852] [config ] [info]   - host.......................................: 192.168.14.151
[2026-12-27 22:16:44.852] [config ] [info]   - SBI
[2026-12-27 22:16:44.852] [config ] [info]     + URL......................................: 192.168.14.151:8080
[2026-12-27 22:16:44.852] [config ] [info]     + API Version..............................: v1
[2026-12-27 22:16:44.852] [config ] [info]     + IPv4 Address ............................: 192.168.14.151
[2026-12-27 22:16:44.852] [config ] [info]   - N3:
[2026-12-27 22:16:44.852] [config ] [info]     + Port.....................................: 2152
[2026-12-27 22:16:44.852] [config ] [info]     + IPv4 Address ............................: 192.168.13.151
[2026-12-27 22:16:44.852] [config ] [info]     + MTU......................................: 1500
[2026-12-27 22:16:44.852] [config ] [info]     + Interface name: .........................: ens20
[2026-12-27 22:16:44.852] [config ] [info]     + Network Instance.........................: internet
[2026-12-27 22:16:44.852] [config ] [info]   - N4:
[2026-12-27 22:16:44.852] [config ] [info]     + Port.....................................: 8805
[2026-12-27 22:16:44.852] [config ] [info]     + IPv4 Address ............................: 192.168.14.151
[2026-12-27 22:16:44.852] [config ] [info]     + MTU......................................: 1500
[2026-12-27 22:16:44.852] [config ] [info]     + Interface name: .........................: ens21
[2026-12-27 22:16:44.852] [config ] [info]   - N6:
[2026-12-27 22:16:44.852] [config ] [info]     + Port.....................................: 2152
[2026-12-27 22:16:44.852] [config ] [info]     + IPv4 Address ............................: 192.168.16.151
[2026-12-27 22:16:44.852] [config ] [info]     + MTU......................................: 1500
[2026-12-27 22:16:44.852] [config ] [info]     + Interface name: .........................: ens22
[2026-12-27 22:16:44.852] [config ] [info]     + Network Instance.........................: internet
[2026-12-27 22:16:44.852] [config ] [info]   - Instance ID................................: 0
[2026-12-27 22:16:44.852] [config ] [info]   - Remote N6 Gateway..........................: 192.168.16.152
[2026-12-27 22:16:44.852] [config ] [info]   - Support Features:
[2026-12-27 22:16:44.852] [config ] [info]     + Enable BPF Datapath......................: Yes
[2026-12-27 22:16:44.852] [config ] [info]     + Enable QoS Enforcement  (QER)............: Yes
[2026-12-27 22:16:44.852] [config ] [info]     + Enable Usage Reporting  (URR)............: No
[2026-12-27 22:16:44.852] [config ] [info]     + Enable Buffering Action (BAR)............: No
[2026-12-27 22:16:44.852] [config ] [info]     + Enable Multi Access     (MAR)............: No
[2026-12-27 22:16:44.852] [config ] [info]     + Enable SNAT..............................: No
[2026-12-27 22:16:44.852] [config ] [info]     + Enable Framed Routing....................: No
[2026-12-27 22:16:44.852] [config ] [info]     + Enable Ethernet PDU Sessions.............: No
[2026-12-27 22:16:44.852] [config ] [info]   + upf_info:
[2026-12-27 22:16:44.852] [config ] [info]     - snssai_upf_info_item:
[2026-12-27 22:16:44.852] [config ] [info]       + snssai:
[2026-12-27 22:16:44.852] [config ] [info]         - sst..................................: 1
[2026-12-27 22:16:44.852] [config ] [info]         - sd...................................: FFFFFF
[2026-12-27 22:16:44.852] [config ] [info]       + dnns:
[2026-12-27 22:16:44.852] [config ] [info]         - dnn..................................: internet
[2026-12-27 22:16:44.852] [config ] [info] Peer NF Configuration:
[2026-12-27 22:16:44.852] [config ] [info]   NRF:
[2026-12-27 22:16:44.852] [config ] [info]     - host.....................................: 192.168.14.111
[2026-12-27 22:16:44.852] [config ] [info]     - SBI
[2026-12-27 22:16:44.852] [config ] [info]       + URL....................................: 192.168.14.111:8080
[2026-12-27 22:16:44.852] [config ] [info]       + API Version............................: v1
[2026-12-27 22:16:44.852] [config ] [info]   SMF:
[2026-12-27 22:16:44.852] [config ] [info]     - host.....................................: 192.168.14.111
[2026-12-27 22:16:44.852] [config ] [info]     - SBI
[2026-12-27 22:16:44.852] [config ] [info]       + URL....................................: 192.168.14.111:8080
[2026-12-27 22:16:44.852] [config ] [info]       + API Version............................: v1
[2026-12-27 22:16:44.852] [config ] [info] DNNs:
[2026-12-27 22:16:44.852] [config ] [info] - DNN:
[2026-12-27 22:16:44.852] [config ] [info]     + DNN......................................: internet
[2026-12-27 22:16:44.852] [config ] [info]     + PDU session type.........................: IPV4
[2026-12-27 22:16:44.852] [config ] [info]     + IPv4 subnet..............................: 10.45.0.0/16
[2026-12-27 22:16:44.852] [config ] [info]     + DNS Settings:
[2026-12-27 22:16:44.852] [config ] [info]       - primary_dns_ipv4.......................: 8.8.8.8
[2026-12-27 22:16:44.852] [config ] [info]       - secondary_dns_ipv4.....................: 1.1.1.1
[2026-12-27 22:16:44.852] [upf_app] [info] HTTP Client successfully initiated on interface ens21 with timeout 3000 ms, HTTP version 2
[2026-12-27 22:16:44.852] [common] [start] Starting...
[2026-12-27 22:16:44.852] [common] [start] Started
[2026-12-27 22:16:44.852] [asc_cmd] [start] Starting...
[2026-12-27 22:16:44.852] [common] [info] Starting timer_manager_task
[2026-12-27 22:16:44.853] [asc_cmd] [start] Started
[2026-12-27 22:16:44.853] [upf_app] [start] UPF initialization started
[2026-12-27 22:16:44.855] [pfcp   ] [info] pfcp_l4_stack created listening to 192.168.14.151:8805
[2026-12-27 22:16:44.855] [udp    ] [info] udp_server on port 8805: 1 receive thread(s), 1 socket(s)
[2026-12-27 22:16:44.855] [udp    ] [info] udp_server on port 0: 1 receive thread(s), 1 socket(s)
[2026-12-27 22:16:44.855] [upf_n4 ] [start] Starting...
[2026-12-27 22:16:44.856] [upf_n4 ] [start] Started
[2026-12-27 22:16:44.856] [upf_app] [info] GTP interface: ens20
[2026-12-27 22:16:44.856] [upf_app] [info] Non-GTP interface: ens22
[2026-12-27 22:16:44.856] [upf_app] [info] Setting up User Plane Component
[2026-12-27 22:16:44.856] [upf_app] [info] UPF_XDPProgram initialized
[2026-12-27 22:16:44.856] [upf_app] [info] PDU Session type: IP
[2026-12-27 22:16:44.856] [upf_app] [info] 
[2026-12-27 22:16:44.856] [upf_app] [info]  Interface attachment (XDP hook)
[2026-12-27 22:16:44.856] [upf_app] [info]   ├─ N3EntryProgram:            created  (iface=ens20, dir=UL, XDP)
[2026-12-27 22:16:44.856] [upf_app] [info]   └─ N6EntryProgram:            created  (iface=ens22, dir=DL, XDP)
[2026-12-27 22:16:44.856] [upf_app] [info] 
[2026-12-27 22:16:44.856] [upf_app] [info]  Tail-call pipeline (shared prog_array)
[2026-12-27 22:16:44.856] [upf_app] [info]   ├─ SessionLookupIPProgram:    created  (session-lkp, XDP, slot=0)
[2026-12-27 22:16:44.856] [upf_app] [info]   ├─ PdrMatchProgram:           created  (rule-match,  XDP, slot=2)
[2026-12-27 22:16:44.856] [upf_app] [info]   ├─ FARProgram:                created  (rule-apply,  XDP, slot=3)
[2026-12-27 22:16:44.856] [upf_app] [info]   └─ QERProgram:                created  (rule-apply,  XDP, slot=4)
[2026-12-27 22:16:44.856] [upf_app] [info]       └─ QERTCProgram:          created  (qos-enforce, TC,  per-session)
[2026-12-27 22:16:44.856] [upf_app] [info] 
[2026-12-27 22:16:44.871] [upf_app] [info] [N6EntryProgram] XDP 'xdp_n6_entry' attached to ens22 (ifindex=6, mode=native (driver mode))
[2026-12-27 22:16:44.878] [upf_app] [info] 
[2026-12-27 22:16:44.878] [upf_app] [info]  Interface attachment (XDP hook)
[2026-12-27 22:16:44.878] [upf_app] [info]   ├─ N3EntryProgram:              loaded ✓  (3 maps, iface=ens20)
[2026-12-27 22:16:44.878] [upf_app] [info]   └─ N6EntryProgram:              loaded ✓  (3 maps, iface=ens22)
[2026-12-27 22:16:44.878] [upf_app] [info] 
[2026-12-27 22:16:44.878] [upf_app] [info]  Tail-call pipeline (shared prog_array)
[2026-12-27 22:16:44.878] [upf_app] [info]   ├─ SessionLookupIPProgram:      loaded ✓  (5 maps)
[2026-12-27 22:16:44.878] [upf_app] [info]   ├─ PdrMatchProgram:             loaded ✓  (5 maps)
[2026-12-27 22:16:44.878] [upf_app] [info]   ├─ FARProgram:                  loaded ✓  (8 maps)
[2026-12-27 22:16:44.878] [upf_app] [info]   └─ QERProgram:                  loaded ✓  (3 maps)
[2026-12-27 22:16:44.878] [upf_app] [info]       └─ QERTCProgram:            loaded ✓  (TC-BPF, per-session)
[2026-12-27 22:16:44.878] [upf_app] [info] 
[2026-12-27 22:16:44.878] [upf_app] [info] UPF_XDPProgram: all programs loaded
[2026-12-27 22:16:44.878] [upf_app] [info] UPF_XDPProgram: Maps initialization completed
[2026-12-27 22:16:44.878] [upf_app] [info] UPF_XDPProgram: attaching IP PDU primary (n3_entry)
[2026-12-27 22:16:44.882] [upf_app] [info] [N3EntryProgram] XDP 'xdp_n3_entry' attached to ens20 (ifindex=4, mode=native (driver mode))
[2026-12-27 22:16:44.882] [upf_app] [info] redirect_interfaces_map populated: DOWNLINK[0]=ifindex(ens20)=4  UPLINK[1]=ifindex(ens22)=6
[2026-12-27 22:16:44.882] [upf_app] [info] UPF_XDPProgram::Setup complete
[2026-12-27 22:16:44.882] [upf_app] [info] Session Manager initialized
[2026-12-27 22:16:44.882] [upf_app] [info] 
[2026-12-27 22:16:44.882] [upf_app] [info]  Data Plane setup complete
[2026-12-27 22:16:44.882] [upf_app] [info]   ├─ PDU Session Type  :  IP
[2026-12-27 22:16:44.882] [upf_app] [info]   ├─ QoS Enforcement   :  ✓ on
[2026-12-27 22:16:44.882] [upf_app] [info]   ├─ URR Reporting     :  ✗ off
[2026-12-27 22:16:44.882] [upf_app] [info]   ├─ BAR Buffering     :  ✗ off
[2026-12-27 22:16:44.882] [upf_app] [info]   ├─ MAR Steering      :  ✗ off
[2026-12-27 22:16:44.882] [upf_app] [info]   ├─ Framed Routing    :  ✗ off
[2026-12-27 22:16:44.882] [upf_app] [info]   └─ Pipeline slots    :  4
[2026-12-27 22:16:44.882] [upf_app] [info] 
[2026-12-27 22:16:44.882] [upf_app] [start] ┌─────────────────────────────────────────────────────────────────────────────┐
[2026-12-27 22:16:44.882] [upf_app] [start] │                    Data-Path CONFIGURATION SUMMARY                          │
[2026-12-27 22:16:44.882] [upf_app] [start] └─────────────────────────────────────────────────────────────────────────────┘
[2026-12-27 22:16:44.882] [upf_app] [start] 
[2026-12-27 22:16:44.882] [upf_app] [start] ┌─────────────────────────────────────────────────────────────────────────────┐
[2026-12-27 22:16:44.882] [upf_app] [start] │                      NETWORK INTERFACE CONFIGURATION                        │
[2026-12-27 22:16:44.882] [upf_app] [start] ├──────────────────┬──────────────────────┬───────────────────┬───────────────┤
[2026-12-27 22:16:44.882] [upf_app] [start] │ 3GPP Ref Point   │ Interface            │ IP Address        │ ifindex       │
[2026-12-27 22:16:44.882] [upf_app] [start] ├──────────────────┼──────────────────────┼───────────────────┼───────────────┤
[2026-12-27 22:16:44.882] [upf_app] [start] │ N3 (GTP-U)       │ ens20                │ 192.168.13.151    │ 4             │
[2026-12-27 22:16:44.882] [upf_app] [start] │ N4 (PFCP)        │ ens21                │ 192.168.14.151    │ 5             │
[2026-12-27 22:16:44.882] [upf_app] [start] │ N6 (Data Network)│ ens22                │ 192.168.16.151    │ 6             │
[2026-12-27 22:16:44.882] [upf_app] [start] └──────────────────┴──────────────────────┴───────────────────┴───────────────┘
[2026-12-27 22:16:44.882] [upf_app] [start] 
[2026-12-27 22:16:44.882] [upf_app] [start] ┌─────────────────────────────────────────────────────────────────────────────┐
[2026-12-27 22:16:44.882] [upf_app] [start] │                         FEATURE CONFIGURATION                               │
[2026-12-27 22:16:44.882] [upf_app] [start] ├──────────────────────────────────────┬──────────────────────────────────────┤
[2026-12-27 22:16:44.882] [upf_app] [start] │ Feature                              │ Status                               │
[2026-12-27 22:16:44.882] [upf_app] [start] ├──────────────────────────────────────┼──────────────────────────────────────┤
[2026-12-27 22:16:44.882] [upf_app] [start] │ eBPF/XDP Data Plane                  │ ✓ Enabled                            │
[2026-12-27 22:16:44.882] [upf_app] [start] │ QoS Enforcement (TC-BPF)             │ ✓ Enabled                            │
[2026-12-27 22:16:44.882] [upf_app] [start] │ Framed Routing                       │ ✗ Disabled                           │
[2026-12-27 22:16:44.882] [upf_app] [start] │ Usage Reporting (URR)                │ ✗ Disabled                           │
[2026-12-27 22:16:44.882] [upf_app] [start] │ Packet Buffering (BAR)               │ ✗ Disabled                           │
[2026-12-27 22:16:44.882] [upf_app] [start] │ Multi-Access Steering (MAR)          │ ✗ Disabled                           │
[2026-12-27 22:16:44.882] [upf_app] [start] │ Ethernet PDU Sessions                │ ✗ Disabled                           │
[2026-12-27 22:16:44.882] [upf_app] [start] └──────────────────────────────────────┴──────────────────────────────────────┘
[2026-12-27 22:16:44.882] [upf_app] [start] 
[2026-12-27 22:16:44.882] [upf_app] [start] ┌─────────────────────────────────────────────────────────────────────────────┐
[2026-12-27 22:16:44.882] [upf_app] [start] │                       BPF MAP CAPACITY CONFIGURATION                        │
[2026-12-27 22:16:44.882] [upf_app] [start] ├──────────────────────────────────────┬──────────────────────────────────────┤
[2026-12-27 22:16:44.882] [upf_app] [start] │ Map Name                             │ Max Entries                          │
[2026-12-27 22:16:44.882] [upf_app] [start] ├──────────────────────────────────────┼──────────────────────────────────────┤
[2026-12-27 22:16:44.882] [upf_app] [start] │ session_by_ue_ip_map                 │ 100                                  │
[2026-12-27 22:16:44.882] [upf_app] [start] │ session_rules_enabled_map            │ 100                                  │
[2026-12-27 22:16:44.882] [upf_app] [start] │ pdrs_per_session_map                 │ 8                                    │
[2026-12-27 22:16:44.882] [upf_app] [start] │ rules_match_pdr_map                  │ 800                                  │
[2026-12-27 22:16:44.882] [upf_app] [start] │ sdf_filters_map                      │ 800                                  │
[2026-12-27 22:16:44.882] [upf_app] [start] │ upf_interface_map                    │ 4                                    │
[2026-12-27 22:16:44.882] [upf_app] [start] │ redirect_interfaces_map              │ 2                                    │
[2026-12-27 22:16:44.882] [upf_app] [start] │ arp_table_map                        │ 256                                  │
[2026-12-27 22:16:44.882] [upf_app] [start] │ egress_ifindex                       │ 4                                    │
[2026-12-27 22:16:44.883] [upf_app] [start] └──────────────────────────────────────┴──────────────────────────────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start] 
[2026-12-27 22:16:44.883] [upf_app] [start] ┌──────────────────────────────────────┬────────────┬────────────┬────────────┐
[2026-12-27 22:16:44.883] [upf_app] [start] │ Program                              │ Dispatch   │ Slot       │ Status     │
[2026-12-27 22:16:44.883] [upf_app] [start] ├──────────────────────────────────────┴────────────┴────────────┴────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │        PDU Session : IP            N3 = ens20            N6 = ens22         │
[2026-12-27 22:16:44.883] [upf_app] [start] ├──────────────────────────────────────┬────────────┬────────────┬────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │ N3EntryProgram                       │ XDP hook   │ -          │ ✓ loaded   │
[2026-12-27 22:16:44.883] [upf_app] [start] │ N6EntryProgram                       │ XDP hook   │ -          │ ✓ loaded   │
[2026-12-27 22:16:44.883] [upf_app] [start] ├─────────────────────────────────────────────────────────────────────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │        Tail-call pipeline  (shared prog_array, XDP driver context)          │
[2026-12-27 22:16:44.883] [upf_app] [start] ├──────────────────────────────────────┬────────────┬────────────┬────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │ SessionLookupIPProgram               │ tail-call  │ 0          │ ✓ loaded   │
[2026-12-27 22:16:44.883] [upf_app] [start] │ PdrMatchProgram                      │ tail-call  │ 2          │ ✓ loaded   │
[2026-12-27 22:16:44.883] [upf_app] [start] │ FARProgram                           │ tail-call  │ 3          │ ✓ loaded   │
[2026-12-27 22:16:44.883] [upf_app] [start] │ QERProgram                           │ tail-call  │ 4          │ ✓ loaded   │
[2026-12-27 22:16:44.883] [upf_app] [start] │ QERTCProgram                         │ TC hook    │ TC         │ ✓ loaded   │
[2026-12-27 22:16:44.883] [upf_app] [start] │ URRProgram                           │ tail-call  │ 5          │ — skipped  │
[2026-12-27 22:16:44.883] [upf_app] [start] │ BARProgram                           │ tail-call  │ 6          │ — skipped  │
[2026-12-27 22:16:44.883] [upf_app] [start] │ MARProgram                           │ tail-call  │ 7          │ — skipped  │
[2026-12-27 22:16:44.883] [upf_app] [start] └──────────────────────────────────────┴────────────┴────────────┴────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start] 
[2026-12-27 22:16:44.883] [upf_app] [start] ┌───────────────────────────┬────┬────┬────┬────┬────┬────┬────┐
[2026-12-27 22:16:44.883] [upf_app] [start] │ BPF Map                   │ N3 │ N6 │SLk │PDR │FAR │QER │QTC │
[2026-12-27 22:16:44.883] [upf_app] [start] ├───────────────────────────┴────┴────┴────┴────┴────┴────┴────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │  shared infrastructure                                       │
[2026-12-27 22:16:44.883] [upf_app] [start] ├───────────────────────────┬────┬────┬────┬────┬────┬────┬────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │ tail_call_progs_map       │ ✓  │ ✓  │ ✓  │    │    │    │    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ packet_context_map        │ ✓  │ ✓  │ ✓  │ ✓  │ ✓  │ ✓  │    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ mc_stats_map              │ ✓  │ ✓  │ ✓  │ ✓  │ ✓  │ ✓  │    │
[2026-12-27 22:16:44.883] [upf_app] [start] ├───────────────────────────┴────┴────┴────┴────┴────┴────┴────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │  session / pipeline                                          │
[2026-12-27 22:16:44.883] [upf_app] [start] ├───────────────────────────┬────┬────┬────┬────┬────┬────┬────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │ session_by_ue_ip_map      │    │    │ ✓  │    │    │    │    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ session_rules_enabled_map │    │    │ ✓  │    │    │    │    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ pdrs_per_session_map      │    │    │    │ ✓  │    │    │    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ sdf_filters_map           │    │    │    │ ✓  │    │    │    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ rules_match_pdr_map       │    │    │    │    │ ✓  │ ✓  │    │
[2026-12-27 22:16:44.883] [upf_app] [start] ├───────────────────────────┴────┴────┴────┴────┴────┴────┴────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │  interface / ARP                                             │
[2026-12-27 22:16:44.883] [upf_app] [start] ├───────────────────────────┬────┬────┬────┬────┬────┬────┬────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │ upf_interface_map         │    │    │    │    │ ✓  │    │    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ redirect_interfaces_map   │    │    │    │    │ ✓  │    │    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ arp_table_map             │    │    │    │    │ ✓  │    │    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ egress_ifindex            │    │    │    │    │    │    │ ✓  │
[2026-12-27 22:16:44.883] [upf_app] [start] └───────────────────────────┴────┴────┴────┴────┴────┴────┴────┘
[2026-12-27 22:16:44.883] [upf_app] [start] 
[2026-12-27 22:16:44.883] [upf_app] [start] 
[2026-12-27 22:16:44.883] [upf_app] [start]                                    OnNewPacket ●
[2026-12-27 22:16:44.883] [upf_app] [start]                                          │
[2026-12-27 22:16:44.883] [upf_app] [start]                                          ▼
[2026-12-27 22:16:44.883] [upf_app] [start]   ┌─────────────────────────────────────────────────────────────────────────────┐
[2026-12-27 22:16:44.883] [upf_app] [start]   │ N3EntryProgram  (GTP-U → DN)                             [entry-point  XDP] │
[2026-12-27 22:16:44.883] [upf_app] [start]   │ N6EntryProgram  (DN → GTP-U)                             [entry-point  XDP] │
[2026-12-27 22:16:44.883] [upf_app] [start]   ├─────────────────────────────────────────────────────────────────────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start]   │  Parse direction (GTP-U / UDP)                                              │
[2026-12-27 22:16:44.883] [upf_app] [start]   │  Session lookup (TEID / UE-IP)  ◄──── [session_by_ue_ip_map]                │
[2026-12-27 22:16:44.883] [upf_app] [start]   └─────────────────────────────────────────────────────────────────────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start]                                          │
[2026-12-27 22:16:44.883] [upf_app] [start]                   ┌──────────────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start]                   ▼
[2026-12-27 22:16:44.883] [upf_app] [start]   ┌──────────────────────────────┐               ┌──────────────────────────────┐
[2026-12-27 22:16:44.883] [upf_app] [start]   │ SessionLookupIPProgram       │               │ PdrMatchProgram              │
[2026-12-27 22:16:44.883] [upf_app] [start]   │  [session-lkp  XDP]          │               │  [rule-match   XDP]          │
[2026-12-27 22:16:44.883] [upf_app] [start]   ├──────────────────────────────┤─ tail-call ──►├──────────────────────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start]   │  Get SEID + PDR list         │               │  Match PDR (TEID/UE-IP/SDF)  │
[2026-12-27 22:16:44.883] [upf_app] [start]   │  Get rules enabled flags     │               │  Get matched 3GPP rules      │
[2026-12-27 22:16:44.883] [upf_app] [start]   └──────────────────────────────┘               └──────────────────────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start]                                                                  │
[2026-12-27 22:16:44.883] [upf_app] [start]                                          ┌───────────────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start]                                          ▼
[2026-12-27 22:16:44.883] [upf_app] [start]   ┌─────────────────────────────────────────────────────────────────────────────┐
[2026-12-27 22:16:44.883] [upf_app] [start]   │ FARProgram                                               [rule-apply   XDP] │
[2026-12-27 22:16:44.883] [upf_app] [start]   ├─────────────────────────────────────────────────────────────────────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start]   │  FAR action (FORW / BUFF / DROP)                                            │
[2026-12-27 22:16:44.883] [upf_app] [start]   │  GTP-U outer header creation    ◄──── [upf_interface_map]                   │
[2026-12-27 22:16:44.883] [upf_app] [start]   │  L2 rewrite (ARP resolution)    ◄──── [arp_table_map]                       │
[2026-12-27 22:16:44.883] [upf_app] [start]   │  Redirect to N3/N6              ◄──── [redirect_interfaces_map]             │
[2026-12-27 22:16:44.883] [upf_app] [start]   └─────────────────────────────────────────────────────────────────────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start]   [QER enabled]                          │
[2026-12-27 22:16:44.883] [upf_app] [start]                   ┌──────────────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start]                   ▼
[2026-12-27 22:16:44.883] [upf_app] [start]   ┌──────────────────────────────┐
[2026-12-27 22:16:44.883] [upf_app] [start]   │ QERProgram                   │
[2026-12-27 22:16:44.883] [upf_app] [start]   │  [rule-apply   XDP]          │
[2026-12-27 22:16:44.883] [upf_app] [start]   ├──────────────────────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start]   │  Gate check (UL/DL open)     │
[2026-12-27 22:16:44.883] [upf_app] [start]   │  QFI flow classification     │
[2026-12-27 22:16:44.883] [upf_app] [start]   └──────────────────────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start]               [QER-TC: TC egress, downlink only] │
[2026-12-27 22:16:44.883] [upf_app] [start]                   └──────────────────────┐
[2026-12-27 22:16:44.883] [upf_app] [start]                                          ▼
[2026-12-27 22:16:44.883] [upf_app] [start]   ┌─────────────────────────────────────────────────────────────────────────────┐
[2026-12-27 22:16:44.883] [upf_app] [start]   │ QERTCProgram                                             [qos-enforce   TC] │
[2026-12-27 22:16:44.883] [upf_app] [start]   ├─────────────────────────────────────────────────────────────────────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start]   │  HTB: per-session MBR/GBR per QFI                                           │
[2026-12-27 22:16:44.883] [upf_app] [start]   │  TC classifier redirect         ◄──── [egress_ifindex_map]                  │
[2026-12-27 22:16:44.883] [upf_app] [start]   │  ● XDP_REDIRECT → N3 (GTP-U encap) → gNB                                    │
[2026-12-27 22:16:44.883] [upf_app] [start]   └─────────────────────────────────────────────────────────────────────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start] 
[2026-12-27 22:16:44.883] [upf_app] [start] ┌─────────────────────────────────────────────────────────────────────────────┐
[2026-12-27 22:16:44.883] [upf_app] [start] │                    eBPF/XDP RUNTIME CONFIGURATION                           │
[2026-12-27 22:16:44.883] [upf_app] [start] ├──────────────────────────────────────┬──────────────────────────────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │ Component                            │ Status                               │
[2026-12-27 22:16:44.883] [upf_app] [start] ├──────────────────────────────────────┼──────────────────────────────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │ N3 XDP Mode                          │ Native (Hardware)                    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ N6 XDP Mode                          │ Native (Hardware)                    │
[2026-12-27 22:16:44.883] [upf_app] [start] │ QoS Enforcement (TC-BPF)             │ ✓ Enabled                            │
[2026-12-27 22:16:44.883] [upf_app] [start] │ Total BPF Maps Loaded                │ 61                                   │
[2026-12-27 22:16:44.883] [upf_app] [start] ├──────────────────────────────────────┼──────────────────────────────────────┤
[2026-12-27 22:16:44.883] [upf_app] [start] │ Expected Throughput                  │ ~10+ Gbps (Native XDP)               │
[2026-12-27 22:16:44.883] [upf_app] [start] │ Hardware Acceleration                │ ✓ Enabled (Native XDP)               │
[2026-12-27 22:16:44.883] [upf_app] [start] └──────────────────────────────────────┴──────────────────────────────────────┘
[2026-12-27 22:16:44.883] [upf_app] [start] 
[2026-12-27 22:16:49.883] [upf_app] [start] ==============================================================================
[2026-12-27 22:16:49.883] [upf_app] [start]                    UPF DATA-PATH INITIALIZATION COMPLETE - READY
[2026-12-27 22:16:49.883] [upf_app] [start]          Waiting for PFCP Session Establishment requests on N4...
[2026-12-27 22:16:49.883] [upf_app] [start] ==============================================================================
[2026-12-27 22:16:49.883] [upf_app] [start] 
[2026-12-27 22:16:49.883] [upf_app] [info] BAR disabled -- DDN ring-buffer consumer not started
```
The link status of the network interfaces N3(ens20) and N6(ens22) is as follows.
```
# ip link show
...
4: ens20: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 xdp qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether bc:24:11:2f:1c:33 brd ff:ff:ff:ff:ff:ff
    prog/xdp id 26 name xdp_n3_entry tag 8be35e2925e5a424 jited 
    altname enp0s20
...
6: ens22: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 xdp qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether bc:24:11:7d:b0:0f brd ff:ff:ff:ff:ff:ff
    prog/xdp id 33 name xdp_n6_entry tag a423aca1a22df04c jited 
    altname enp0s22
...
```

<a id="notes"></a>

## Notes

<a id="open5gs"></a>

### Temporary workaround for connecting with Open5GS

The Flow Description of the SDF Filter in OAI-CN5G-UPF currently does not support IPv6. Therefore, to interoperate with Open5GS SMF, I built Open5GS with the following temporary workarounds.
```diff
diff -ur open5gs.orig/src/smf/gx-handler.c open5gs/src/smf/gx-handler.c
--- open5gs.orig/src/smf/gx-handler.c   2026-09-28 21:35:32.000000000 +0900
+++ open5gs/src/smf/gx-handler.c        2026-10-03 19:04:31.624742704 +0900
@@ -282,7 +282,7 @@
     /* Set UE-to-CP Flow-Description and Outer-Header-Creation */
     up2cp_pdr->flow[up2cp_pdr->num_of_flow].fd = 1;
     up2cp_pdr->flow[up2cp_pdr->num_of_flow].description =
-        (char *)"permit out 58 from ff02::2/128 to assigned";
+        (char *)"permit out 58 from any to assigned";
     up2cp_pdr->num_of_flow++;
 
     ogs_assert(OGS_OK ==
diff -ur open5gs.orig/src/smf/npcf-handler.c open5gs/src/smf/npcf-handler.c
--- open5gs.orig/src/smf/npcf-handler.c 2026-09-28 21:35:32.000000000 +0900
+++ open5gs/src/smf/npcf-handler.c      2026-10-03 19:04:45.699879211 +0900
@@ -728,7 +728,7 @@
     /* Set UE-to-CP Flow-Description and Outer-Header-Creation */
     up2cp_pdr->flow[up2cp_pdr->num_of_flow].fd = 1;
     up2cp_pdr->flow[up2cp_pdr->num_of_flow].description =
-        (char *)"permit out 58 from ff02::2/128 to assigned";
+        (char *)"permit out 58 from any to assigned";
     up2cp_pdr->num_of_flow++;
 
     ogs_assert(OGS_OK ==
```

<a id="setup_dn"></a>

## Setup Data Network Gateway on VM-DN

First, enable IPv4/IPv6 forwarding.
Create `99-ip-forward.conf` file in `/etc/sysctl.d` directory as follows.
```
# cat << 'EOF' > /etc/sysctl.d/99-ip-forward.conf
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
EOF
```
Next, apply the changes.
```
# sysctl -p /etc/sysctl.d/99-ip-forward.conf
```
Then, configure NAPT and routing to N6 IP address of OAI-CN5G-UPF.
```
# iptables -t nat -A POSTROUTING -s <DN> -j MASQUERADE
# ip route add <DN> via 192.168.16.151 dev ens20
```
**Note. Set `<DN>` according to the core network.  
ex) `10.45.0.0/16`**


<a id="pcap"></a>

## How to capture packets on XDP ports

There are two ways to do this.

1. [How to run `xdpdump`](https://github.com/xdp-project/xdp-tools/tree/main/xdp-dump)
2. [How to run `tcpdump` or `tshark` on another VM by configuring a bridge interface linked to a network interface for XDP](https://github.com/s5uishida/proxmox_ve_tips#enable_promisc)

---
With the above steps, OAI-CN5G-UPF(eBPF/XDP UPF) has been constructed.
You will be able to work OAI-CN5G-UPF with Open5GS and free5GC.
I would like to thank the excellent developers and all the contributors of OAI-CN5G-UPF.

<a id="sample_conf"></a>

## Sample Configurations

<a id="5g_conf"></a>

### For 5G

- [Open5GS 5GC & UERANSIM UE / RAN Sample Configuration - OAI-CN5G-UPF(eBPF/XDP UPF)](https://github.com/s5uishida/open5gs_5gc_ueransim_oai_upf_sample_config)
- [Open5GS 5GC & UERANSIM UE / RAN Sample Configuration - Framed Routing with OAI-CN5G-UPF](https://github.com/s5uishida/open5gs_5gc_ueransim_oai_upf_framed_routing_sample_config)
- [free5GC 5GC & UERANSIM UE / RAN Sample Configuration - OAI-CN5G-UPF(eBPF/XDP UPF)](https://github.com/s5uishida/free5gc_ueransim_oai_upf_sample_config)

<a id="4g_conf"></a>

### For 4G

- [Open5GS EPC & srsRAN_4G with ZeroMQ UE / RAN Sample Configuration - OAI-CN5G-UPF(PGW-U)](https://github.com/s5uishida/open5gs_epc_srsran_oai_upf_sample_config)
- [Open5GS EPC & srsRAN_4G with ZeroMQ UE / RAN Sample Configuration - Framed Routing with OAI-CN5G-UPF(PGW-U)](https://github.com/s5uishida/open5gs_epc_srsran_oai_upf_framed_routing_sample_config)

<a id="changelog"></a>

## Changelog (summary)

- [2026.12.27] Updated OAI-CN5G-UPF and OAI-CN5G-COMMON-SRC.
- [2026.12.25] Added IPv4/IPv6 forwarding configuration in `/etc/sysctl.d` directory.
- [2026.12.03] Updated OAI-CN5G-UPF.
- [2026.11.29] Updated as follows.
  - Updated OAI-CN5G-UPF, OAI-CN5G-COMMON-BUILD and OAI-CN5G-COMMON-SRC.
  - Switched to using `feature-framed-routing` branch of OAI-CN5G-UPF, and removed `23_mod.patch` for framed routing accordingly.
- [2026.10.09] Updated OAI-CN5G-UPF and OAI-CN5G-COMMON-SRC.
- [2026.10.03] Updated as follows.
  - Updated OAI-CN5G-UPF and OAI-CN5G-COMMON-SRC.
  - [Updated patch](https://github.com/s5uishida/install_oai_upf/blob/main/patches/23_mod.patch) based on [Feat: add framed routing feature. Initial contribution](https://github.com/openairinterface/oai-cn5g-upf/pull/23)
  - Deleted `Fix some build errors` patch and `Build on Ubuntu 24.04` patch.
  - Added [Temporary workaround for connecting with Open5GS](#open5gs).
- [2026.09.19] Updated as follows.
  - Updated OAI-CN5G-UPF, OAI-CN5G-COMMON-BUILD and OAI-CN5G-COMMON-SRC.
  - Added [Feat: add framed routing feature. Initial contribution](https://github.com/openairinterface/oai-cn5g-upf/pull/23) patch to to enable Framed Routing in eBPF/XDP mode.
  - Created [Fix some build errors](https://github.com/s5uishida/install_oai_upf/blob/main/patches/fix_build_error.patch) patch. This patch includes [this file](https://github.com/openairinterface/oai-cn5g-common-build/blob/ubuntu_24_support_test/installation/build_helper.fb_folly).
- [2026.09.12] Updated as follows.
  - Updated OAI-CN5G-UPF and OAI-CN5G-COMMON-BUILD.
  - Added [Fix same UDP port for both PFCP request and response](https://github.com/s5uishida/install_oai_upf/blob/main/patches/fix_same_port_for_pfcp_req_res.patch) patch.
  - Deleted `Fix some build errors` patch.
- [2026.09.12] Updated as follows.
  - Updated OAI-CN5G-UPF and OAI-CN5G-COMMON-SRC.
  - Updated to use [u24-support-develop](https://github.com/openairinterface/oai-cn5g-common-src/tree/u24-support-develop) branch of OAI-CN5G-COMMON-SRC, as a patch almost identical to [Fixing issues when building with U24.04](https://github.com/openairinterface/oai-cn5g-common-src/commit/79f2d37025df06b6a974c5301aa6affc81014a61) has been merged into it.
- [2026.08.22] Updated OAI-CN5G-UPF and OAI-CN5G-COMMON-SRC.
- [2026.08.15] Updated as follows.
  - Changed to use OAI-CN5G-UPF [upf_common_src](https://github.com/openairinterface/oai-cn5g-upf/tree/upf_common_src) branch.
  - Changed to use OAI-CN5G-COMMON-BUILD [ubuntu_24_support_test](https://github.com/openairinterface/oai-cn5g-common-build/tree/ubuntu_24_support_test) branch.
  - Changed to use OAI-CN5G-COMMON-SRC [pfcp_rel_17_10](https://github.com/openairinterface/oai-cn5g-common-src/tree/pfcp_rel_17_10) branch.
  - Deleted the code that was no longer needed in [feat: support GTP-U/UDP/IP(6) value for Outer Header Removal](https://github.com/s5uishida/install_oai_upf/blob/main/patches/feat_ohr_gtpu_udp_ip.patch) patch.
  - Deleted the code that was no longer needed in [Fix some build errors](https://github.com/s5uishida/install_oai_upf/blob/main/patches/fix_build_error.patch) patch.
- [2026.08.11] Updated as follows.
  - Changed to use OAI-CN5G-COMMON-SRC [upf-github-migration](https://github.com/openairinterface/oai-cn5g-common-src/tree/upf-github-migration) branch into which [Fix: fix interoperability with 3rd parties SMFs](https://github.com/openairinterface/oai-cn5g-common-src/commit/77633d77ade173f667cea33efa579a9c42424f6d) was merged.
  - Added [Fixing issues when building with U24.04](https://github.com/openairinterface/oai-cn5g-common-src/commit/79f2d37025df06b6a974c5301aa6affc81014a61) patch to build OAI-CN5G-COMMON-SRC on Ubuntu 24.04.
  - [Updated patch](https://github.com/s5uishida/install_oai_upf/blob/main/patches/build_u24.patch) based on [Add support for Ubuntu 24.04 in UPF](https://github.com/openairinterface/oai-cn5g-upf/commit/3dab3dcde9a559cd76042a4809c14505b7b50f48)
  - Updated [Fix some build errors](https://github.com/s5uishida/install_oai_upf/blob/main/patches/fix_build_error.patch) patch.
  - Deleted `Fix some runtime errors` patch.
- [2026.06.06] Updated as follows.
  - The updated version of [UPF Refactoring & Multi-CN Interoperability](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-upf/-/merge_requests/97) has been merged into `develop` branch, so changed to use that.
  - [Updated patch](https://github.com/s5uishida/install_oai_upf/blob/main/patches/93_mod.patch) based on [Add support for Ubuntu 24.04 in UPF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-upf/-/merge_requests/93)
  - Updated [Fix some build errors](https://github.com/s5uishida/install_oai_upf/blob/main/patches/fix_build_error.patch) patch.
  - Created [Fix some runtime errors](https://github.com/s5uishida/install_oai_upf/blob/main/patches/fix_runtime_error.patch) patch.
- [2026.05.10] Updated as follows.
  - Applied the latest [UPF Refactoring & Multi-CN Interoperability](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-upf/-/merge_requests/97).
  - Changed from [Fix: fix interoperability with 3rd party SMFs](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-common-src/-/merge_requests/134) to [Fix: fix interoperability with 3rd parties SMFs](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-common-src/-/merge_requests/148).
  - Adopted [ubuntu_24_support](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-common-build/-/tree/ubuntu_24_support) branch for [oai-cn5g-common-build](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-common-build).
  - Adopted [ubuntu24-support](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-common-src/-/tree/ubuntu24-support) branch for [oai-cn5g-common-src](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-common-src).
  - Recreated [Fix some build errors](https://github.com/s5uishida/install_oai_upf/blob/main/patches/fix_build_error.patch) patch to be consistent with these changes.
- [2026.03.29] Changed the main patch to [UPF Refactoring & Multi-CN Interoperability](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-upf/-/merge_requests/97) and updated the build procedure.
- [2026.03.27] Applied [Fix: fix interoperability with 3rd party SMFs](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-common-src/-/merge_requests/134) instead of [measurement-ie.patch](https://gitlab.eurecom.fr/-/project/5331/uploads/a477009219a1535fa1f4ab85aaba422a/measurement-ie.patch) and [Fix: fix missing ie for QoS](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-common-src/-/commit/bc761a86ad5e22ecaac74498e36114dc59698798).
- [2026.02.11] Added support for GTP-U/UDP/IP(6) values ​​for Outer Header Removal. This makes OAI-CN5G-UPF in Simple Switch mode to work with Open5GS SMF. But, in N3 downlink packets from OAI-CN5G-UPF to gNodeB, the QFI of PDU session container in GTP-U extension header may be 0.
- [2026.02.11] Added how to use Simple Switch mode and Framed Routing.
- [2026.02.11] Added applying `fix: Prevent UPF crash during session modification with complete rule replacement` and `fix: Resolve UPF crash after 8 concurrent sessions due to incorrect BPF map sizing`.
- [2026.02.08] Added a patch to install `qer_tc_kernel.c.o` in the same directory as `upf`. `qer_tc_user.cpp` assumes that `qer_tc_kernel.c.o` is installed in unique `/openair-upf/bin`, so this patch changes the assumption.
- [2026.01.31] Fixed to set QFI for downlink PDR.
- [2026.01.23] Updated the OS from Ubuntu 22.04 to 24.04.
- [2026.01.22] Instead of my `common-src_3gpp_interface_type.patch`, changed to apply the patch that was already committed to `fix_upf_qos_missing_ie` branch.
- [2026.01.18] Initial release.
