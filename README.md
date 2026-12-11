# LotusCom JanusPlus 2027 Lab, 10 users

LotusCom Janus is a cloud-native packet core for mobile operators,
private 5G, and MEC: 4G EPC and 5G Core in one integrated system,
built on 3GPP Release 18, under one licence.

LotusCom Janus carries data. LotusCom JanusPlus is Janus with IMS added,
so it also carries voice: VoNR over 5G, VoLTE over 4G, and WiFi
Calling over WiFi, with SIP and RTP media. This package is the
JanusPlus 2027 lab build.

This build is 3GPP R-18-based and includes the full Release 18 scope:
NWDAF, NSACF and SCP, MB-SMF and MB-UPF for multicast broadcast,
NTN satellite access, RedCap and eRedCap devices, AKMA, XR PDU set
QoS, ATSSS phase 3 steering, 5G LAN and ProSe, per slice and MBS
charging, dynamic QoS from the NEF, edge exposure, positioning
through the AMF, energy efficiency coordination, and the completed
NSSF slice catalogue, plus the IMS R18 voice profile, data channel
calls, SIP messaging, voice continuity between 5G and WiFi, and N26
interworking. The 2026 dual line (EPC plus 5GC plus IMS) still runs
in parallel, and the build passed its full conformance set before
release: 231 tests, 0 failures, across 44 packages.

The build contains AMF, SMF, UPF, AUSF, UDM, UDR, NRF, PCF, NSSF,
NEF, CHF, NWDAF, NSACF and SCP for 5G; MME, SGW, PGW, and HSS for
4G; MB-SMF and MB-UPF for multicast; N3IWF and ePDG for WiFi offload;
P-CSCF, I-CSCF, S-CSCF, and MRF for IMS; and the NOC console with a
Release 18 view.

This is the Janus Real build, version 1.0.0-real. Compared with the
2026 lab build, it adds the Release 18 functions above, the CHF
served on its own SBI, the single console Release 18 view, and the
licence signature algorithm field (Ed25519). The installation guide
in this package is written for JanusPlus 2027, with the new ports,
the console login, the persistent store, the demo scenarios and the
limits.

## Limits

This lab build is locked by licence to 10 subscribers, 2 eNB and
2 gNB, and expires on 2027-03-09. The store is file-backed and
survives a restart. The subscriber data lives in janus-store.json
next to the binary. The console default login is
LotusComSuperAdmin; change the password at first login. The
/status endpoint stays open for the Panoptes polling point.

SCTP is the real deployment transport for NGAP and S1AP; this lab
build runs those protocols over TCP. A real deployment supplies
the SCTP stack. Production user plane sizing is given in the
JanusPlus 2027 datasheet.

## Contact

For installation and licence requests, contact LotusCom at
Syed.Shakeeb@lotuscom.net.

LotusCom Janus is a product of Lotus Communication Systems Inc.
