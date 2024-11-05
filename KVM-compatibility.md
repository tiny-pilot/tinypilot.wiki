It's possible to "chain" TinyPilot together with another KVM. Some TinyPilot users do this so that their TinyPilot can manage many devices at once.

## Full compatibility

| Manufacturer | Model | Keyboard Works | Mouse Works | Hotkey Switching Works | Notes | Verified by TinyPilot |
|--------------|-------|----------------|-------------|------------------------|-------|-----------------------|
| E-SDS        | [8-Port HDMI KVM Switch 4K MT0801HK](https://www.newegg.com/p/1DJ-00NX-00002) | Yes | Yes | Yes | TinyPilot's USB output must plug into the KVM's keyboard/mouse input. Connecting to other USB ports on the KVM won't work. | No |
| Greathtek    | [4-Port HDMI KVM - GHT-S7412H-U2](https://smile.amazon.com/gp/product/B08J3W2JYZ/) | Yes | Yes | Not offered in KVM | [Discussion](https://forum.tinypilotkvm.com/-216/list-of-items-that-work-with-tinypilot#post-1) | No |
| MT-VIKI      | 4-Port HDMI KVM - MT-VIKI HK401 | Yes | Yes | Yes | [Discussion](https://forum.tinypilotkvm.com/-221/tinypilot-voyager-1-2-working-kvm) | No |
| AOOCOO      | [4-Port HDMI KVM Switch KVMB41KA-ACO](https://www.amazon.com/gp/product/B09TDLP6R1/) | Yes | Yes | Yes |  | No |

## Limited compatibility

| Manufacturer | Model | Keyboard Works | Mouse Works | Hotkey Switching Works | Notes | Verified by TinyPilot |
|--------------|-------|----------------|-------------|------------------------|-------|-----------------------|
| TESmart      | HKS0801A1U [8-port HMDI KVM 4k@60](https://www.amazon.com/gp/product/B06XKXTV5T/) | Yes | Yes | Switching via IP/RS232 | Keyboard/mouse works when plugged into USB hub KVM port. KVM switching via IP works. (Didn't see any video lag.) Tested with and without [powered splitter](https://www.amazon.com/gp/product/B005HXFARS/?pldnSite=1) between TinyPilot and KVM (with splitter set to EDID "copy"). Was able to see BIOS/boot screens. [Switching app (8x1-HDMI-KVM-Control-panel) download link 1](https://support.tesmart.com/hc/en-us/articles/10271501164953-Download-Software), [Switching app download link 2](https://buytesmart.com/pages/downloads), [Bash script for switching](https://github.com/bbeaudoin/bash/tree/master/tesmart), [forum discussion](https://forum.tinypilotkvm.com/-442/mouse-not-working-through-kvm) | No |
| AIMOS | [4-Port HDMI KVM](https://www.amazon.com/dp/B0817YFJKW/) | Yes | Yes | Only on older revisions* | TinyPilot can't boot while connected to the KVM because the KVM handles power strangely, but it works if you connect TinyPilot after it's already booted. If you put a [powered HDMI splitter](https://smile.amazon.com/gp/product/B005HXFARS/) between the TinyPilot and the KVM, everything works. See this [demo video](https://www.youtube.com/watch?v=wBMGGnwWmqI) by YouTuber DBTech.| Yes |
| AIMOS | [2-Port HDMI KVM](https://www.amazon.com/gp/product/B07SX1BZGT/) | Yes | Yes | Yes* | TinyPilot can't boot while connected to the KVM because the KVM handles power strangely, but it works if you connect TinyPilot after it's already booted. If you put a [powered HDMI splitter](https://smile.amazon.com/gp/product/B005HXFARS/) between the TinyPilot and the KVM, everything works. | No |
| Avocent | DSR 4020 16-port | Yes | No | ??? | | No |
| CKLau        | [4-Port HDMI KVM](https://www.amazon.com/dp/B08K4BNH24/) | Yes | Yes | No | Doesn't show boot screens | [Yes](https://github.com/mtlynch/tinypilot/issues/78#issuecomment-783755302) |
| FJGear       | [4-port USB 2.0 HDMI](https://www.amazon.com/dp/B075KBCPKZ) | Yes | ??? | For some users |  | No |
| Vertiv       | MPU2016 | Yes | No | N/A |  | No |
| Vertiv       | MPU8032 | Yes | No | N/A |  | No |
| Vertiv       | AutoView 2020 | Yes | No | N/A |  | No |
|SANWA |[SW-KVM4LUN](https://www.sanwa.co.jp/product/syohin.asp?code=SW-KVM4LUN)| Yes | Yes | Yes | KB works when Pi4 connects to USB port of KB, Mouse works when Pi4 connects to USB port of Mouse. | No |
| PWAY        | [4-Port HDMI KVM Switch - PW-SH0401B](https://www.amazon.com/dp/B07VK3STG5?psc=1&ref=ppx_yo2ov_dt_b_product_details) | Yes | Yes | Yes | The TinyPilot is not booting up when plugging to KVM-switch.  Boot the TinyPilot first and plug the KVM-switch. Further testing will be carried. NOTE: looking alike Greathtek's product. | No |
| IOGEAR     | 4-Port KVM - GCS1794 | Yes | Yes | Yes* | Hotkey switching works with a physical keyboard but may require a workaround if using the on-screen keyboard: [Discussion](https://forum.tinypilotkvm.com/-411/sending-ctrl-sequence-via-on-screen-keyboard) | No |
| Belkin  | F1DC1XXH Pro3 | Yes | Yes | No | Virtual Media doesn't seem to work. [Discussion](https://forum.tinypilotkvm.com/-1075/belkin-f1dc1xxh-pro3-kvm-keyboard-control) | No |

## Incompatible

| Manufacturer | Model | Keyboard Works | Mouse Works | Hotkey Switching Works | Notes | Verified by TinyPilot |
|--------------|-------|----------------|-------------|------------------------|-------|-----------------------|
| TRENDnet | TK-803R - 8-port USB/PS2 Rack Mount | No | No | No | | No |