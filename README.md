# LotusCom Janus

**More reach. Less lock-in**

LotusCom Janus version 10.0 2027 is the unified mobile core from LotusCom for public operator networks and private networks. One product covers 4G EPC, 5G Core and IMS, built on 3GPP Release 17 and Release 18, so an operator runs one core platform with one lifecycle instead of separate platforms for each generation.

## One product, five installation profiles

At installation, the guided wizard and the license select the profile the customer needs:

1. 4G EPC, Release 17 and 18
2. 4G EPC + 5GC, Release 17 and 18
3. 4G EPC + 5GC + IMS, Release 17 and 18
4. 5G, Release 17 and 18
5. 5G + IMS, Release 17 and 18

The IMS profile provides VoLTE on 4G, VoNR on 5G and WiFi Calling, with SMS, RCS connection readiness and mission critical communication integration through LotusCom Angelos.

## Release 18 services

LotusCom Janus carries the full 5G service set: eMBB, URLLC, mMTC, network slicing, RedCap, eRedCap, NTN, MBS, 5G LAN, ATSSS, positioning, AKMA and NWDAF analytics. NTN satellite access extends coverage to offshore platforms, remote industrial sites, transport routes and disaster areas where no tower stands. Roaming is supported inside the operator network across 4G, 5G and WiFi access, and between operators with 4G and 5G technology diversity, with SEPP protection on the 5G roaming border. Multi-PLMN operation is supported, with up to four PLMN included and additional PLMN by license.

## Demo package

Download the demo package from the release assets:

[LotusCom_Janus_version-10.0_2027_Demo_PDF.zip](https://github.com/Houmanskaji/Janus/releases/download/v10.0-2027-demo/LotusCom_Janus_version-10.0_2027_Demo_PDF.zip)

The package contains the compiled LotusCom Janus daemon and guided installation wizard for Linux x86, a demo configuration, a limited demo license, software bill of materials files, and the product book, slides and document set in PDF form, including the NISR, the customer test document and the customer inception questionnaire.

Demo limits:

- Profile: 5G + IMS, 3GPP Release 18
- Maximum subscribers: 10
- Maximum eNB: 2
- Maximum gNB: 2
- PLMN limit: 4
- Demo license expiry: 9 March 2027
- Evaluation use only. Production use requires a production license from LotusCom.

## Install

1. Unzip the package on a Linux x86 server.
2. Open a terminal in the unzipped folder.
3. Run the guided wizard: `./janus-setup`
4. Start the daemon: `./janus -config janus.json`
5. Open the console in a browser: `http://127.0.0.1:8080/`
6. Health and status: `http://127.0.0.1:8080/status`

Keep `janus.licence` beside `janus.json`. Change the first management password at first login when prompted. The deployment and installation guide in the package documents covers profiles, network addresses, ports and integration in detail.

## Contact

- info@lotuscom.net
- sales@lotuscom.net

For a production license, a larger evaluation, or project inception, complete the inception questionnaire in the package documents and contact LotusCom.

2027 Lotus Communication Systems Inc.
