It's possible to "chain" TinyPilot together with another KVM. Some TinyPilot users do this so that their TinyPilot can manage many devices at once.

## Full compatibility

| Manufacturer | Model | Keyboard Works | Mouse Works | Hotkey Switching Works | Notes | Verified by TinyPilot |
|--------------|-------|----------------|-------------|------------------------|-------|-----------------------|
| AIMOS | [4-Port HDMI KVM](https://www.amazon.com/dp/B0817YFJKW/) | Yes | Yes | Yes (*with old TinyPilot software version) | TinyPilot can't boot while connected to the KVM because the KVM handles power strangely, but it works if you connect TinyPilot after it's already booted. If you put a [powered HDMI splitter](https://smile.amazon.com/gp/product/B005HXFARS/) between the TinyPilot and the KVM, everything works. See this [demo video](https://www.youtube.com/watch?v=wBMGGnwWmqI) by YouTuber DBTech. [*Update 9/28/2021*] The latest TinyPilot Pro software can no longer do hotkey switching that is compatible with this KVM. | Yes |
| AIMOS | [2-Port HDMI KVM](https://www.amazon.com/gp/product/B07SX1BZGT/) | Yes | Yes | Yes | TinyPilot can't boot while connected to the KVM because the KVM handles power strangely, but it works if you connect TinyPilot after it's already booted. If you put a [powered HDMI splitter](https://smile.amazon.com/gp/product/B005HXFARS/) between the TinyPilot and the KVM, everything works. | No |
| E-SDS        | [8-Port HDMI KVM Switch 4K](https://www.amazon.com/gp/product/B01CJJXPII/) | Yes | Yes | Yes | TinyPilot's USB output must plug into the KVM's keyboard/mouse input. Connecting to other USB ports on the KVM won't work. | No |

## Limited compatibility

| Manufacturer | Model | Keyboard Works | Mouse Works | Hotkey Switching Works | Notes | Verified by TinyPilot |
|--------------|-------|----------------|-------------|------------------------|-------|-----------------------|
| Avocent | DSR 4020 16-port | Yes | No | ??? | | No |
| CKLau        | [4-Port HDMI KVM](https://www.amazon.com/dp/B08K4BNH24/) | Yes | Yes | No | Doesn't show boot screens | [Yes](https://github.com/mtlynch/tinypilot/issues/78#issuecomment-783755302) |
| TESmart      | [8-Port HDMI KVM](https://www.amazon.com/gp/product/B06XKXTV5T/) | Yes | Yes | No | Video lag, doesn’t recognize keyboard/mouse input, keyboard/mouse works when plugged into usb hub, but lose hotkey switching | No |
| TESmart      | HKS0801A1U [8-port HMDI KVM 4k@60](https://www.amazon.com/gp/product/B06XKXTV5T/) | Yes | Yes | Switching via IP/RS232 | Keyboard/mouse works when plugged into USB hub KVM port. KVM switching via IP works. (Didn't see any video lag.) Tested with [powered splitter](https://www.amazon.com/gp/product/B005HXFARS/?pldnSite=1) between TinyPilot and KVM (with splitter set to EDID "copy"), but I don't know if this is required. Was able to see BIOS/boot screens. [Switching app download link 1](https://www.tesmart.com/pages/download-1), [Switching app download link 2](https://buytesmart.com/pages/downloads), [Bash script for switching](https://github.com/bbeaudoin/bash/tree/master/tesmart) | No |
| FJGear       | [4-port USB 2.0 HDMI](https://www.amazon.com/dp/B075KBCPKZ) | Yes | ??? | For some users |  | No |
| Vertiv       | MPU2016 | Yes | No | N/A |  | No |
| Vertiv       | MPU8032 | Yes | No | N/A |  | No |
| Vertiv       | AutoView 2020 | Yes | No | N/A |  | No |
|SANWA |[SW-KVM4LUN](https://www.sanwa.co.jp/product/syohin.asp?code=SW-KVM4LUN)| Yes | Yes | Yes | KB works when Pi4 connects to USB port of KB, Mouse works when Pi4 connects to USB port of Mouse. | No |

## Incompatible

| Manufacturer | Model | Keyboard Works | Mouse Works | Hotkey Switching Works | Notes | Verified by TinyPilot |
|--------------|-------|----------------|-------------|------------------------|-------|-----------------------|
| TRENDnet | TK-803R - 8-port USB/PS2 Rack Mount | No | No | No | | No |