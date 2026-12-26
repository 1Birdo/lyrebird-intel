# Samples

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

146 hashes in 118 families; 118 archives. 2 archive(s) carry text with this sensor's own address rewritten to `[sensor]`; 0 hash(es) are listed without their bytes.

## Opening an archive

```
unzip -P infected <sha256>.zip     # in an isolated environment only
7z x -pinfected <sha256>.zip
```

Each archive holds one file named `<sha256>.bin` -- or `<sha256>.redacted.bin` when the sample was redacted, whose own digest is in `redacted_sha256`. The `.bin` suffix is deliberate: nothing here should be one double-click from running.

One archive per variant family: near-identical samples (the same dropper staged under random filenames) are all listed, and `variant_of` names the hash whose archive carries the family's bytes.

## Families

| family | members | type | arch | first seen | last seen | VirusTotal | archive |
|---|---|---|---|---|---|---|---|
| [`b158932412a1d51e`](families/b158932412a1d51e/README.md) | 17 | unknown binary | — | 2026-12-11 | 2026-12-26 | not looked up | [`19b33ecbcc8d4c2d…`](19b33ecbcc8d4c2da2689c4796309107515d8e8d29cc1a5a3b3a2b46778e8746.zip) |
| [`8fe96b7912660da3`](families/8fe96b7912660da3/README.md) | 9 | ASCII text, unidentified | — | 2026-12-14 | 2026-12-25 | not looked up | [`c124b9215eb1a47d…`](c124b9215eb1a47de6174521c99c834ccf284de75210d995bde9a35a118c8bc7.zip) |
| [`a2dd65d277188638`](families/a2dd65d277188638/README.md) | 2 | ELF 32-bit executable (Linux/Unix) | arm | 2026-11-17 | 2026-12-26 | not looked up | [`981c28fcd7d23759…`](981c28fcd7d23759770eb64c177d48ee5dc43967478a998402f338138bb5e60c.zip) |
| [`a549a8c3165845bf`](families/a549a8c3165845bf/README.md) | 2 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`1d7f7e4718519e37…`](1d7f7e4718519e3741469be7814207d4d4d898da883be4548c0073ed8419483e.zip) |
| [`ccae37c712ae6e23`](families/ccae37c712ae6e23/README.md) | 2 | ELF 32-bit executable (Linux/Unix) | arm | 2026-12-13 | 2026-12-13 | not looked up | [`3938bbc8f295620a…`](3938bbc8f295620a4af18c31749f61545fdb70a03d0f7748d2275b8b5326fefc.zip) |
| [`d2e4ef96f87ca19b`](families/d2e4ef96f87ca19b/README.md) | 2 | unknown binary | — | 2026-12-13 | 2026-12-13 | not looked up | [`28dc1ee52638a40b…`](28dc1ee52638a40bc0e2c54f1aa1162e7f443805b21ad338116e39201345477c.zip) |
| [`01e7d0fb1fae1d32`](families/01e7d0fb1fae1d32/README.md) | 1 | ASCII text, unidentified | — | 2026-12-16 | 2026-12-16 | not looked up | [`fe4b4a687c7dbbeb…`](fe4b4a687c7dbbeb1ff9e762f4ba2cf1b13c61ca2677523e75fb37ead320f714.zip) |
| [`02a2a1f6e847dbfc`](families/02a2a1f6e847dbfc/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | mips | 2026-11-17 | 2026-12-25 | not looked up | [`243e2c9fad71045d…`](243e2c9fad71045dd0bcc48493fe019f5ac2d07fdde8b38e6706aaa2a229d4b2.zip) |
| [`04f8e17c1e306d68`](families/04f8e17c1e306d68/README.md) | 1 | unknown binary | — | 2026-12-15 | 2026-12-15 | not looked up | [`357404a1bed74378…`](357404a1bed7437826fe2b516a8b6bab071c99fc1c687957aa00130f62c5248e.zip) |
| [`0851ce69e3fbad62`](families/0851ce69e3fbad62/README.md) | 1 | unknown binary | — | 2026-12-15 | 2026-12-15 | not looked up | [`94b6fbcfbe391640…`](94b6fbcfbe391640c9604e682b49bd02d288bc62a0ac83772f4b95fcdb08c3a4.zip) |
| [`0a4a4f8a6702dfd3`](families/0a4a4f8a6702dfd3/README.md) | 1 | unknown binary | — | 2026-12-15 | 2026-12-15 | not looked up | [`4b5fe07dff8b5e17…`](4b5fe07dff8b5e17c45f929f43ae86a26a02b2820c18d701ae8677a163cfd722.zip) |
| [`0d48050e5658ceb7`](families/0d48050e5658ceb7/README.md) | 1 | ASCII text, unidentified | — | 2026-12-13 | 2026-12-13 | not looked up | [`ec03a56a3cbe5954…`](ec03a56a3cbe5954b542d7d576d72cea809a69e3e002c41ab14086efcf8e71ca.zip) |
| [`0d7b3de0509956bb`](families/0d7b3de0509956bb/README.md) | 1 | ASCII text, unidentified | — | 2026-12-13 | 2026-12-13 | not looked up | [`9b05082d1d5b6048…`](9b05082d1d5b6048d73a5f3c699fd219b170fff0c4c2a04ef17c50fa1af28c48.zip) |
| [`0f130f2af8a83925`](families/0f130f2af8a83925/README.md) | 1 | unknown binary | — | 2026-12-12 | 2026-12-26 | not looked up | [`e34396228024a949…`](e34396228024a94990d5a41ed7ab0f8e60972b7186fecf594eede40b7b4ff1f5.zip) |
| [`1caaf2ca7f6b05b2`](families/1caaf2ca7f6b05b2/README.md) | 1 | unknown binary | — | 2026-12-24 | 2026-12-25 | not looked up | [`82b65514028d5a91…`](82b65514028d5a91a603bb0566f180ee5f816f4b4ebd786e6054f4021e8062c0.zip) |
| [`1d93e877f0e0f3f8`](families/1d93e877f0e0f3f8/README.md) | 1 | ASCII text, unidentified | — | 2026-12-24 | 2026-12-24 | not looked up | [`47ef8f3266fda48f…`](47ef8f3266fda48fdd9c346aa438ecb52583deef5cabdddaf52e675eef0254d9.zip) |
| [`1da2fe1bc52e4e67`](families/1da2fe1bc52e4e67/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | mips | 2026-12-03 | 2026-12-25 | not looked up | [`6586d8f06a628474…`](6586d8f06a628474496487dc337b3babe54b6209275cc390a9d3b46921a53210.zip) |
| [`21cadd3ff364c387`](families/21cadd3ff364c387/README.md) | 1 | ELF 64-bit executable (Linux/Unix) | x86_64 | 2026-09-23 | 2026-12-25 | 0/74 engines | [`e374a7ad447d2cf7…`](e374a7ad447d2cf791ecae122894a51ba723901ea132e7fa16cd47c44e4a1769.zip) |
| [`228d400c71c67cb1`](families/228d400c71c67cb1/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`f8884012f825f656…`](f8884012f825f6562771dff3899687d759eae8937167729ce8a124c65de1be17.zip) |
| [`22b5fe6bd82e807b`](families/22b5fe6bd82e807b/README.md) | 1 | unknown binary | — | 2026-12-17 | 2026-12-17 | not looked up | [`b7542d1d3f166479…`](b7542d1d3f1664799e599e1bf5f1caa3a23436b3d91a8eecd86deb955d98189a.zip) |
| [`2617c2c5b7a3a157`](families/2617c2c5b7a3a157/README.md) | 1 | unknown binary | — | 2026-12-19 | 2026-12-19 | not looked up | [`28f0230e820d295e…`](28f0230e820d295efb925484eb3f0f953e216d174781370e77a6d85637fe930a.zip) |
| [`2b4b79f855da9ae5`](families/2b4b79f855da9ae5/README.md) | 1 | ASCII text, unidentified | — | 2026-12-12 | 2026-12-12 | not looked up | [`a9cb4cdd450ec23f…`](a9cb4cdd450ec23fd5c230914c333b0ecdc2ae2bfadefc58109d1ebbe2618efc.zip) |
| [`2d11c405b262340c`](families/2d11c405b262340c/README.md) | 1 | ELF 64-bit executable (Linux/Unix) | x86_64 | 2026-12-14 | 2026-12-18 | not looked up | [`3d46c32c22fb7e45…`](3d46c32c22fb7e45d03f5b84bc17a15a930ee6cc1983a23166769cc10de4b277.zip) |
| [`3632652a45406eac`](families/3632652a45406eac/README.md) | 1 | ASCII text, unidentified | — | 2026-12-13 | 2026-12-13 | not looked up | [`cf3fc5b171e38258…`](cf3fc5b171e382583973e07f6e5d944bd9f7439163db4ff32c23ceb7f742d340.zip) |
| [`365a4358b8dd80e6`](families/365a4358b8dd80e6/README.md) | 1 | ASCII text, unidentified | — | 2026-12-23 | 2026-12-23 | not looked up | [`61307def836c818c…`](61307def836c818c372d00da0cc45eff186e899e16fe76bc39e1991bddc60ef5.zip) |
| [`377b741d3c42aae9`](families/377b741d3c42aae9/README.md) | 1 | ASCII text, unidentified | — | 2026-12-19 | 2026-12-19 | not looked up | [`7eb914b0cf06ee36…`](7eb914b0cf06ee362c81e031503e3a7103082bc0a6d3dca04aa0a3008221215c.zip) |
| [`386250cd4b0dcdbe`](families/386250cd4b0dcdbe/README.md) | 1 | unknown binary | — | 2026-12-13 | 2026-12-13 | not looked up | [`98c1444d3e839e95…`](98c1444d3e839e95d28008b7444de893e30ca3420040b8d8857f901541bb9485.zip) |
| [`3a036384aebe6bf8`](families/3a036384aebe6bf8/README.md) | 1 | unknown binary | — | 2026-12-12 | 2026-12-12 | not looked up | [`5d0cf1a6aa74e699…`](5d0cf1a6aa74e6990ded53578098b62184d17ad0d1b74c9af92fb9740c74374f.zip) |
| [`3a66642a2aa44c03`](families/3a66642a2aa44c03/README.md) | 1 | unknown binary | — | 2026-12-17 | 2026-12-17 | not looked up | [`6a844deacadccb61…`](6a844deacadccb61a4a9da3ee1d047c9fe059c3f415f0f8ae299da5310f59470.zip) |
| [`3cf700cfdc3af202`](families/3cf700cfdc3af202/README.md) | 1 | ASCII text, unidentified | — | 2026-12-12 | 2026-12-26 | not looked up | [`486d9affb60dbb00…`](486d9affb60dbb0063b03d8e23a6ccf6364ce203dc3a9f56f20e750eb41ecade.zip) |
| [`3ece48bef966c026`](families/3ece48bef966c026/README.md) | 1 | unknown binary | — | 2026-12-17 | 2026-12-17 | not looked up | [`5f06080762687afb…`](5f06080762687afbac93c4751abf6af8d9d38b927c4a25d729ccca25ee556fea.zip) |
| [`408a582153236514`](families/408a582153236514/README.md) | 1 | ASCII text, unidentified | — | 2026-12-13 | 2026-12-13 | not looked up | [`e323be79602a7bff…`](e323be79602a7bffe34aaef1b2ab024a82029dca131d58698b9f8beb3834cf1e.zip) |
| [`44f690ff72c9a95f`](families/44f690ff72c9a95f/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`d0d09ea0a2515cbd…`](d0d09ea0a2515cbdd0c18527b108e28e23edf8420f9c0d3ab303f597bec9e89e.zip) |
| [`4a316ffc56ce967e`](families/4a316ffc56ce967e/README.md) | 1 | unknown binary | — | 2026-12-14 | 2026-12-14 | not looked up | [`5bafbeb242830560…`](5bafbeb2428305601fcfc9f28f2c61fd29f182166c2a790a2702cac37bc4038a.zip) |
| [`4abcc64098062771`](families/4abcc64098062771/README.md) | 1 | unknown binary | — | 2026-12-20 | 2026-12-20 | not looked up | [`d8afe526ea0bde4c…`](d8afe526ea0bde4c969ba18d1788eceebe5bd3a8df91b1a84de0d19c7f0c76ae.zip) |
| [`4bb852d55808401f`](families/4bb852d55808401f/README.md) | 1 | unknown binary | — | 2026-12-12 | 2026-12-12 | not looked up | [`f0b875641de3f0d1…`](f0b875641de3f0d1a13de02dfe2f8701843d43e5994236ca01f0afa153e68724.zip) |
| [`4ca2c3606afbb38d`](families/4ca2c3606afbb38d/README.md) | 1 | unknown binary | — | 2026-12-17 | 2026-12-25 | not looked up | [`bc7141f010d0434e…`](bc7141f010d0434e6282801062695b3ec31da8e34f18a0a117effc3c1133c62f.zip) |
| [`4e4d4a2e3791ef87`](families/4e4d4a2e3791ef87/README.md) | 1 | unknown binary | — | 2026-12-18 | 2026-12-23 | not looked up | [`8d43407158818d7f…`](8d43407158818d7f3e03cc0a6ae6d789e9e393467ba847a998214eb4e292b989.zip) |
| [`505ba63f8554723c`](families/505ba63f8554723c/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`bc73576322b1d4f5…`](bc73576322b1d4f58abd2103b814b6c3235f060344df21100fbe95ee80b0f4f2.zip) |
| [`53d47f56f9385d13`](families/53d47f56f9385d13/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-16 | not looked up | [`f7b249f16769acd6…`](f7b249f16769acd6b444d3ea9e9058b6c15d69c8c05d1300ff3ed6fd567e4a97.zip) |
| [`58a62720d90f046f`](families/58a62720d90f046f/README.md) | 1 | unknown binary | — | 2026-12-22 | 2026-12-22 | not looked up | [`67f151d92766b47d…`](67f151d92766b47dd34c4e563fed9b560d1ccdc4315377df147b576d6e57cf42.zip) |
| [`5b9a396de05d5a9b`](families/5b9a396de05d5a9b/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | arm | 2026-12-03 | 2026-12-25 | not looked up | [`381b0255fab72feb…`](381b0255fab72feb258eec5b0efb22554e739d1018a2ee8f01039a81793e0532.zip) |
| [`5bc8272df4d8c4ec`](families/5bc8272df4d8c4ec/README.md) | 1 | ASCII text, unidentified | — | 2026-12-13 | 2026-12-13 | not looked up | [`ce5c3a261863e49b…`](ce5c3a261863e49b9e195c0e8a52e1b0047026f740d621a9a712318ae7eacb62.zip) |
| [`5dab02e7e9f06bf2`](families/5dab02e7e9f06bf2/README.md) | 1 | ELF 64-bit executable (Linux/Unix) | x86_64 | 2026-12-09 | 2026-12-18 | not looked up | [`d515b78dcc76a034…`](d515b78dcc76a0345a7d56b68e147baa62cd25c8a08413c3d3d9d9f33f643e25.zip) |
| [`5e58ce29facc10b6`](families/5e58ce29facc10b6/README.md) | 1 | ASCII text, unidentified | — | 2026-12-09 | 2026-12-13 | not looked up | [`83db3c9fccd35780…`](83db3c9fccd35780dda8f30ea780aefb24af2f3ebdeecb0692549c5e89268ff7.zip) |
| [`5fec12fe8cf772c2`](families/5fec12fe8cf772c2/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`5ca587dd3263f0f0…`](5ca587dd3263f0f00987eef00603015e8e8f53f94f7e253f55538dda921d53e1.zip) |
| [`624f7448aabf2297`](families/624f7448aabf2297/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`9b6ddf88cfaaf52c…`](9b6ddf88cfaaf52c9ea5d19213c6a210ee377e3d1ab6f0b7ca042a59f2dd9697.zip) |
| [`640ed5deb02b0a57`](families/640ed5deb02b0a57/README.md) | 1 | ELF 64-bit executable (Linux/Unix) | x86_64 | 2026-12-06 | 2026-12-15 | not looked up | [`bc23ee7926d48e32…`](bc23ee7926d48e32b366c2168a339c7748fc893db2fd355c93afa6fce12d4e32.zip) |
| [`665f0b36fb169b55`](families/665f0b36fb169b55/README.md) | 1 | ASCII text, unidentified | — | 2026-12-16 | 2026-12-16 | not looked up | [`fba75a1723dbae86…`](fba75a1723dbae8624e1ca613dd89a6aaa1e348417aa1259ca73f5e9f59992fc.zip) |
| [`69b755b998d2c745`](families/69b755b998d2c745/README.md) | 1 | ASCII text, unidentified | — | 2026-12-16 | 2026-12-16 | not looked up | [`4d11786cb24f8d82…`](4d11786cb24f8d822dc3ba4746547d0065fc7a04d206870f5fa223fbf5d083f9.zip) |
| [`6ba597da00c94609`](families/6ba597da00c94609/README.md) | 1 | ASCII text, unidentified | — | 2026-12-16 | 2026-12-16 | not looked up | [`1b8fc3253a0fab0e…`](1b8fc3253a0fab0ee07c926c5108776f93d7fe0e697688683c5c41d5d4258c01.zip) |
| [`6c65657d6e5b326a`](families/6c65657d6e5b326a/README.md) | 1 | ELF 64-bit executable (Linux/Unix) | x86_64 | 2026-12-18 | 2026-12-18 | not looked up | [`1b32237e16c58323…`](1b32237e16c5832313a0bde570d622f8f95030f20990d3804f598eb4391f40fc.zip) |
| [`6fb9eeffd9fd1383`](families/6fb9eeffd9fd1383/README.md) | 1 | ASCII text, unidentified | — | 2026-12-12 | 2026-12-12 | not looked up | [`7b915f96d672a265…`](7b915f96d672a265ef0ec0a8f8ab971815611142152d26d959fb7f546b46e4bf.zip) |
| [`715efe6280ae2231`](families/715efe6280ae2231/README.md) | 1 | unknown binary | — | 2026-12-18 | 2026-12-24 | not looked up | [`83ddfa1fc2f03c60…`](83ddfa1fc2f03c60538498d73de3d5f90abf92983b3a3d2137c408baf4cca2a3.zip) |
| [`735aefc018c97da4`](families/735aefc018c97da4/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`df0a88248a994c79…`](df0a88248a994c7975a3b8f7a9810dbcfc68cf3531ad24b87c9a11660a502571.zip) |
| [`735ec9351a318579`](families/735ec9351a318579/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`3fa97f06be3231a1…`](3fa97f06be3231a1f92db7d40fdaf487c79d515f48c3c14a3a3bf204ea6bff7e.zip) |
| [`76b4968ee87c8668`](families/76b4968ee87c8668/README.md) | 1 | unknown binary | — | 2026-12-15 | 2026-12-15 | not looked up | [`c09a55d6aaa65b78…`](c09a55d6aaa65b7841b11820782806ab3281de8ca897afb5c92c0f4765fd742e.zip) |
| [`7a2595b94f1f7e03`](families/7a2595b94f1f7e03/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`22eee88823b349d8…`](22eee88823b349d87a75272478d7706aff4312ff9fe6cf8fad43cbf6c5f348e2.zip) |
| [`7dff16e1acdde05e`](families/7dff16e1acdde05e/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | arm | 2026-11-17 | 2026-12-26 | not looked up | [`d44a31fd775f06f1…`](d44a31fd775f06f1de1fdb3e384df4e31cc3d69ccf45134411d428b5c1cb48e7.zip) |
| [`81c7785279c7f3d1`](families/81c7785279c7f3d1/README.md) | 1 | script (#!/bin/bash) | bash | 2026-12-18 | 2026-12-20 | 40/74 engines, `trojan.ircbot/shell` | [`6d1fe6ab3cd04ca5…`](6d1fe6ab3cd04ca5d1ab790339ee2b6577553bc042af3b7587ece0c195267c9b.zip) |
| [`81fad34960b5200e`](families/81fad34960b5200e/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`c59922f107189d50…`](c59922f107189d501e1efb5578dedf0d1cbd5538a6f4a50a4bb986327fb5e94f.zip) |
| [`8284beec80babf48`](families/8284beec80babf48/README.md) | 1 | ASCII text, unidentified | — | 2026-12-25 | 2026-12-25 | not looked up | [`1a7323b8d999216e…`](1a7323b8d999216e3718d4e2fd6ff65720eebdd9cb3fa30f7877daf4a37b59fe.zip) |
| [`847cc3b6372a81d2`](families/847cc3b6372a81d2/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`598c8340ad264876…`](598c8340ad264876989deab0492af1f023718092cfbc9ce2ce8b59ed05400181.zip) |
| [`851a07504ab520ba`](families/851a07504ab520ba/README.md) | 1 | script (#!/bin/sh) | sh | 2026-12-12 | 2026-12-12 | not looked up | [`a674ae2c3e74945f…`](a674ae2c3e74945f047be0884ef0ab4ff52a530746bfed9b0637a0eaf603cada.zip) |
| [`85e81c30dda34f1b`](families/85e81c30dda34f1b/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`897e9df996c43ddb…`](897e9df996c43ddbb6bac9df97cae47f707a532a24a0b916f814feade9d31548.zip) |
| [`8f9367407da91286`](families/8f9367407da91286/README.md) | 1 | unknown binary | — | 2026-12-17 | 2026-12-17 | not looked up | [`cb5727b68351fdd2…`](cb5727b68351fdd28e820c81f17bd9f8ba3d3add62d7fbe2d760f76a2cd11488.zip) |
| [`92cff0f17a76a4fb`](families/92cff0f17a76a4fb/README.md) | 1 | unknown binary | — | 2026-12-19 | 2026-12-19 | not looked up | [`2dbe66e2c60dc218…`](2dbe66e2c60dc21874d9260e8d53e2a5e7011982af2e32ba75421f4c485298fd.zip) |
| [`93a8c8a79847f692`](families/93a8c8a79847f692/README.md) | 1 | ASCII text, unidentified | — | 2026-12-16 | 2026-12-16 | not looked up | [`1088df7265898e91…`](1088df7265898e910f475c427ae93799ce709805075dc9d2dcfdc54703ab7c89.zip) |
| [`9562c2861cf51982`](families/9562c2861cf51982/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | ppc | 2026-12-25 | 2026-12-25 | not looked up | [`4b5c4977328a0702…`](4b5c4977328a070240fb8173604538b4d93ea44d7a9a12fc23b3daba5d2669eb.zip) |
| [`982d9363aeec369c`](families/982d9363aeec369c/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | arm | 2026-11-17 | 2026-12-25 | not looked up | [`c7ec2097970b5198…`](c7ec2097970b5198fdcfaea3f81e7736e1136d95f0281c36c5055bf560493d25.zip) |
| [`9a9a09d3fd0aaafb`](families/9a9a09d3fd0aaafb/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`239ac9b0ba981f07…`](239ac9b0ba981f07efdcb596b229626b71f62ae09a265500330bd3dd44899e0f.zip) |
| [`a04e28051a42e464`](families/a04e28051a42e464/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`de0a92e6bebd9b84…`](de0a92e6bebd9b84f9619b65a9899c779fe6bfd2df0ead7a2d3573c34ca5a609.zip) |
| [`a09c64dc7bb093f6`](families/a09c64dc7bb093f6/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`b876934af3a989d1…`](b876934af3a989d1c20c5512a05b95b8f19dcc6b0e7540a3be59fbd1c16f87b9.zip) |
| [`a268aae83280dd7e`](families/a268aae83280dd7e/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | sparc | 2026-12-22 | 2026-12-25 | not looked up | [`b28ba2fa2db4bd3d…`](b28ba2fa2db4bd3dd1743568144e92b229b6dde9ab23e82086ac9d79ae2d2235.zip) |
| [`a293b8a619adf635`](families/a293b8a619adf635/README.md) | 1 | PHP source (likely webshell) | — | 2026-12-25 | 2026-12-25 | not looked up | [`ab9169e6a856bb87…`](ab9169e6a856bb878e7d371cb94ea1e370a68f08b3da9d5756528a9e5a3bd764.zip) |
| [`a7cc1c8f57fe4077`](families/a7cc1c8f57fe4077/README.md) | 1 | unknown binary | — | 2026-12-17 | 2026-12-17 | not looked up | [`35c3517e2f7dd8af…`](35c3517e2f7dd8af5ed5f2a12c00fa377d5324042bad1165bb88c4162c047bff.zip) |
| [`a89d9711495cf0ad`](families/a89d9711495cf0ad/README.md) | 1 | ASCII text, unidentified | — | 2026-12-16 | 2026-12-16 | not looked up | [`915689c4e1e160b4…`](915689c4e1e160b46c6b6c1d450a2e30cda27622f862c7ce0600ae0669cacc9c.zip) |
| [`a8c25f9b390c1678`](families/a8c25f9b390c1678/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`ff997edd1d9e587a…`](ff997edd1d9e587a1e67052e07e2f949a20050c0c93681648b8eb7b2492073ae.zip) |
| [`aaaaf9d8960be0a8`](families/aaaaf9d8960be0a8/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | mips | 2026-12-03 | 2026-12-25 | not looked up | [`867d2a032befc38e…`](867d2a032befc38edd8f38a67635011c586d4a21eacf29fe0ce9bc17edbee028.zip) |
| [`ad674ef5f5cfa1dd`](families/ad674ef5f5cfa1dd/README.md) | 1 | ASCII text, unidentified | — | 2026-12-14 | 2026-12-14 | not looked up | [`a5465edd7d25ec45…`](a5465edd7d25ec455cfc82ce90cd3970420e4b4e273e516b7baf98110043489e.zip) |
| [`ae9c475d3271d4e9`](families/ae9c475d3271d4e9/README.md) | 1 | ASCII text, unidentified | — | 2026-12-14 | 2026-12-14 | not looked up | [`4ececd3dbb1d4457…`](4ececd3dbb1d445788f3b859da9a5e61ee183413fdb005ffd4d38270f4282252.zip) |
| [`b0120b5af70e23c9`](families/b0120b5af70e23c9/README.md) | 1 | PHP source (likely webshell) | — | 2026-12-06 | 2026-12-13 | not looked up | [`76ac14ec459aa423…`](76ac14ec459aa4237f67fe23f8e970ee37569412fa624ab9094aee3a006cb83a.zip) |
| [`b60fb75515745fa5`](families/b60fb75515745fa5/README.md) | 1 | ASCII text, unidentified | — | 2026-12-14 | 2026-12-14 | not looked up | [`606c2d9019f86d0e…`](606c2d9019f86d0efd22766fe7cd3c1e3702be5d886283d7514ef4939c7cff4d.zip) |
| [`b799abbdfc97a146`](families/b799abbdfc97a146/README.md) | 1 | PHP source (likely webshell) | — | 2026-12-23 | 2026-12-23 | not looked up | [`d50a81fb392ddd2e…`](d50a81fb392ddd2e520b08856fb4e07e9feae81fe12c7971d48bd9f32a8898f8.zip) |
| [`b9875cf56154d6a2`](families/b9875cf56154d6a2/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`315b93706bc1db3f…`](315b93706bc1db3f5bd5d97b336e3af4dcc64aaef006a5fa371f645061f89154.zip) |
| [`bfa2de1fbef05972`](families/bfa2de1fbef05972/README.md) | 1 | ELF 64-bit executable (Linux/Unix) | x86_64 | 2026-12-18 | 2026-12-18 | not looked up | [`d0c504191cdf4fcb…`](d0c504191cdf4fcbcde7d4afb9ca887520da519d99fc9e7ca3cebf4a53085d7f.zip) |
| [`bfad84e4bf4151b6`](families/bfad84e4bf4151b6/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | x86 | 2026-12-03 | 2026-12-25 | not looked up | [`a491bde0b5aff9ae…`](a491bde0b5aff9ae04e18eee968bca3aa21fba1a438d1b1635f27d33f7340b6d.zip) |
| [`c04798a8554d5411`](families/c04798a8554d5411/README.md) | 1 | script (#!/usr/bin/env bash) | bash | 2026-11-25 | 2026-12-18 | 0/76 engines | [`bc36e729c6463e71…`](bc36e729c6463e7120677c0d59b9d793401b320520201043048577d4d94cee28.zip) |
| [`c0c180cecdccdbe6`](families/c0c180cecdccdbe6/README.md) | 1 | unknown binary | — | 2026-12-14 | 2026-12-14 | not looked up | [`9df863922943954e…`](9df863922943954e722c6b76d04896b6b94228cc6fa8aeab0999c0ca5aea1488.zip) |
| [`c11748c4a7293cfd`](families/c11748c4a7293cfd/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | sparc | 2026-12-22 | 2026-12-25 | not looked up | [`23aabfcd9499c384…`](23aabfcd9499c384366f5e88311125ed4894b6c7db237956773d5d5631a04ebe.zip) |
| [`c11783b632743722`](families/c11783b632743722/README.md) | 1 | unknown binary | — | 2026-12-18 | 2026-12-18 | not looked up | [`3c66d352ee2e1b70…`](3c66d352ee2e1b70722c154d99d43fa57682e292c15bf3edce8c682cf6b0b1ac.zip) |
| [`c494fff37d83810d`](families/c494fff37d83810d/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`83a805bdb7a60f01…`](83a805bdb7a60f01d3daa3d655ce4c2c5fcd40afc98266dca604a3387be0dd3a.zip) |
| [`c8a0a90e66b3bc7b`](families/c8a0a90e66b3bc7b/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | x86 | 2026-09-23 | 2026-12-25 | 0/75 engines | [`f74a8b06db4f8f48…`](f74a8b06db4f8f48f4a19ea5c01bade2a0dfb9290c4ed04a3f1a3eaa298a843d.zip) |
| [`cb88722f301f3d89`](families/cb88722f301f3d89/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`943b3745282a3b4b…`](943b3745282a3b4b84e646030bf1108e1c03f20e528cc58d683e4eb0e515eaf3.zip) |
| [`cbcfb117ca3ab504`](families/cbcfb117ca3ab504/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`da92de894423a8b3…`](da92de894423a8b380df77de166fba7fcb6714eb0ed588fcbb983488b549b50e.zip) |
| [`cc61c56437670de0`](families/cc61c56437670de0/README.md) | 1 | ASCII text, unidentified | — | 2026-12-13 | 2026-12-16 | not looked up | [`ea66986c22b11851…`](ea66986c22b11851d150829053c4b9d8d62c55a8c68d3d2aaff3b45526527579.zip) |
| [`cf518139f4f7ce41`](families/cf518139f4f7ce41/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | x86 | 2026-12-03 | 2026-12-25 | not looked up | [`c4283306a7b20aa6…`](c4283306a7b20aa6a32ba39c8246653aac5f4ff0fb536ec9471c35f277ee8b00.zip) |
| [`d15c5ab371fcdd18`](families/d15c5ab371fcdd18/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`031443f0c0d7c9aa…`](031443f0c0d7c9aaf10b55ca2efdeb5b6d3790d6985bc0a3e23cb95c564df6a9.zip) |
| [`d1be8081c113e4aa`](families/d1be8081c113e4aa/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`bfdec15691a292e9…`](bfdec15691a292e9dbbe482b0d5287522ed75f79f17bd09c47df1dfb1e4412b5.zip) |
| [`d2b63630cd0acbd5`](families/d2b63630cd0acbd5/README.md) | 1 | ASCII text, unidentified | — | 2026-12-18 | 2026-12-18 | not looked up | [`8ee78dd29bbd2150…`](8ee78dd29bbd2150c6fb81369141cf6d9cb7192851de4fb772780240c2d37f94.zip) |
| [`d30ba02f99111ae4`](families/d30ba02f99111ae4/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-15 | not looked up | [`5bd043545ae87427…`](5bd043545ae8742738386c54ce7b4221441648d7dbfa219a1da15cc065305ca1.zip) |
| [`d927b606182823ba`](families/d927b606182823ba/README.md) | 1 | unknown binary | — | 2026-12-13 | 2026-12-13 | not looked up | [`6fdd5c57e36b0959…`](6fdd5c57e36b095992e5a89c240b51dcff262132f3f188740b16c598184f4a1f.zip) |
| [`dbf0f8a0b8bf27ae`](families/dbf0f8a0b8bf27ae/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | ppc | 2026-12-25 | 2026-12-25 | not looked up | [`6b3de3c6598cfe89…`](6b3de3c6598cfe89a92184380f4cfcd789c33459932b372658d94e3ee37ef6d4.zip) |
| [`dbf87b7398ff82ff`](families/dbf87b7398ff82ff/README.md) | 1 | ASCII text, unidentified | — | 2026-12-16 | 2026-12-16 | not looked up | [`d009c2eb868808fb…`](d009c2eb868808fbb355b4aa98079fef6120b4772659e7d7a5f72ac84782e2b6.zip) |
| [`de5656842a7634b7`](families/de5656842a7634b7/README.md) | 1 | ASCII text, unidentified | — | 2026-12-24 | 2026-12-24 | not looked up | [`da622de2e93e97e6…`](da622de2e93e97e6a4f72b0f0dc12f33ae71ff1c4bcfbae2885a802e381a799b.zip) |
| [`df8355b445cfa97a`](families/df8355b445cfa97a/README.md) | 1 | PHP source (likely webshell) | — | 2026-12-21 | 2026-12-23 | not looked up | [`ee637c722293880e…`](ee637c722293880ee8fe966f8470af4c6df61bc3b026a8cc78b58b3c75e7add3.zip) |
| [`e58d6d7c2c67ba0e`](families/e58d6d7c2c67ba0e/README.md) | 1 | ELF 32-bit executable (Linux/Unix) | mips | 2026-11-17 | 2026-12-25 | not looked up | [`285b35caf0c53463…`](285b35caf0c53463cea0ab7d26864515554274e1288651de37bcc00c0e19e4f6.zip) |
| [`ecc36e66a671b8f5`](families/ecc36e66a671b8f5/README.md) | 1 | ELF 64-bit executable (Linux/Unix) | x86_64 | 2026-12-12 | 2026-12-12 | not looked up | [`834c994cd6a3ced2…`](834c994cd6a3ced2a46617a3f4a6d5fbebd309b77cef515585673840363ae503.zip) |
| [`ed1ceadbf913bbff`](families/ed1ceadbf913bbff/README.md) | 1 | ASCII text, unidentified | — | 2026-12-25 | 2026-12-25 | not looked up | [`db5943bc22cafe13…`](db5943bc22cafe13c665f0d14e8f6e1805d4a3e788a210d775aef6985a8fee01.zip) |
| [`ee3c2fcfbb83c984`](families/ee3c2fcfbb83c984/README.md) | 1 | unknown binary | — | 2026-12-13 | 2026-12-13 | not looked up | [`777129d2d82ad768…`](777129d2d82ad768f4f3929ba07070b279c4018ecd99b7e6f6fa2773ba89b3c8.zip) |
| [`efe55d9e75088bc5`](families/efe55d9e75088bc5/README.md) | 1 | ASCII text, unidentified | — | 2026-12-15 | 2026-12-16 | not looked up | [`5d9851ce9a1f5ff6…`](5d9851ce9a1f5ff6a051e6aea003d8324af6e6b28752df5234560f40f920f7a8.zip) |
| [`f22243ff9dc718ca`](families/f22243ff9dc718ca/README.md) | 1 | unknown binary | — | 2026-12-16 | 2026-12-16 | not looked up | [`11e1795301b52524…`](11e1795301b52524c322d93f542f1e4dcecb549981fc13c598052e19ba14c860.zip) |
| [`f386a35331fe9cb1`](families/f386a35331fe9cb1/README.md) | 1 | ASCII text, unidentified | — | 2026-12-26 | 2026-12-26 | not looked up | [`c973ffe5f4418eb4…`](c973ffe5f4418eb4d477355dddee85cf0090c06e1d9aabe13d389c61c78a19e1.zip) |
| [`f3dc8b7c480e7efa`](families/f3dc8b7c480e7efa/README.md) | 1 | unknown binary | — | 2026-12-15 | 2026-12-15 | not looked up | [`374937d947d96f73…`](374937d947d96f73cdd0f2a81dc9f12e0304c6dcb46664c9f57223e2dfc85f5d.zip) |
| [`f944b976470adeab`](families/f944b976470adeab/README.md) | 1 | ASCII text, unidentified | — | 2026-12-12 | 2026-12-12 | not looked up | [`03020da191e12bf5…`](03020da191e12bf57efdf02b0b4e59f2c2ce47342768057b424149bdb7ba654d.zip) |
| [`fccfd3c7fa1d0725`](families/fccfd3c7fa1d0725/README.md) | 1 | ASCII text, unidentified | — | 2026-12-25 | 2026-12-25 | not looked up | [`9d9e00ddc01121e2…`](9d9e00ddc01121e25d6240a833f543b7768d10be474c147a44714230bd7f5baa.zip) |
| [`fee9ad8e79adfca4`](families/fee9ad8e79adfca4/README.md) | 1 | ASCII text, unidentified | — | 2026-12-16 | 2026-12-16 | not looked up | [`ab314e835d4a3327…`](ab314e835d4a33272351bab25793ea3983437dab42348823da7568db7c3ce3ec.zip) |
| [`ff92376bad624744`](families/ff92376bad624744/README.md) | 1 | unknown binary | — | 2026-12-17 | 2026-12-17 | not looked up | [`ed57441c62aea5ff…`](ed57441c62aea5ffc37c9f184eef249a9e236ddd3bad9fe6ec7d5db8a794ce7c.zip) |

## INDEX.csv

One row per hash, RFC 4180 with a header row. Multi-valued fields are separated by `|`. Times are UTC. Every attacker-supplied field is reproduced verbatim except that private keys become fingerprints and this sensor's own address and hostname become `[sensor]`.

| column | meaning |
|---|---|
| `sha256` | SHA-256 of the sample as captured. The identity of the sample, and the name of its archive when it carries one. |
| `size` | Size in bytes, as captured. |
| `type` | File type, identified from the leading bytes (never by running it). |
| `delivered_by` | The address that first delivered it, of those published in iocs/source-ips.csv. |
| `last_seen` | Last time a published source delivered it, UTC. |
| `variant_key` | Variant family key: the SHA-256 of the sample with the parts a loader randomises normalised (filenames, addresses, ports, tokens). Samples sharing a key are one family. |
| `variant_of` | Blank if this hash's own archive is published; otherwise the hash whose archive carries this family's bytes. |
| `md5` | MD5 of the sample as captured, for correlating with other feeds. |
| `sha1` | SHA-1 of the sample as captured, for correlating with other feeds. |
| `arch` | Target architecture from the ELF or PE header (arm, mips, x86_64, ...); blank for scripts and anything else. |
| `bits` | Word size from the header: 32 or 64. |
| `endian` | Byte order from the header: little or big. |
| `linkage` | ELF only: static, or dynamic if it requests an interpreter. Blank when the program headers were not captured in full. |
| `packer` | UPX when the UPX marker is present; blank otherwise. Absence is not proof of no packing. |
| `interpreter` | Scripts only: the program the shebang line names (sh, bash, perl, python3, ...). |
| `family` | Short family id: the first 16 characters of variant_key. Each family has a page at samples/families/&lt;family>/README.md. |
| `family_size` | How many published hashes share this family. |
| `archive` | The archive that carries this sample's bytes, relative to samples/. Blank when withheld. |
| `archive_status` | published: the archive holds the bytes as captured. redacted: a text sample whose bytes named this sensor's own address or hostname, published with each occurrence rewritten to [sensor]; the archive entry is named &lt;sha256>.redacted.bin. withheld: the bytes are not published (private key material, or an internal string that cannot be rewritten); the hash is still an indicator. |
| `redacted_sha256` | For a redacted sample, the SHA-256 of the bytes actually in the archive. Blank otherwise. |
| `redactions` | For a redacted sample, how many occurrences were rewritten. |
| `first_seen` | First time a published source delivered it, UTC. |
| `sources` | How many published source addresses delivered it. |
| `delivery` | How it arrived, from a fixed list: download, scp upload, ssh channel stream, shell redirect, shell appends, piped to an interpreter, adb push, http &lt;METHOD> body, redis &lt;COMMAND>, or &lt;service> capture. |
| `delivery_service` | The emulated service it arrived over (telnet, ssh, http, redis, adb, ...). |
| `delivery_url` | For a download, the URL it was fetched from, intact (as in iocs/payload-urls.csv). Live malware: do not open it. |
| `delivery_path` | Where the attacker wrote it, or the request path that carried it. |
| `delivery_command` | The delivering source's own command that fetched or wrote it, verbatim and truncated to 200 characters. Hostile input: never run it. |
| `signatures` | Detections that fired for the delivering source(s), separated by \|. They describe the session that delivered the file, not the file itself. |
| `attack` | MITRE ATT&CK techniques, separated by \|: those the detections above map to, plus T1105 (Ingress Tool Transfer) for any transfer or T1059 for a script piped to an interpreter. |
| `vt_malicious` | VirusTotal engines that flagged the hash. Blank when it was never looked up, which is not the same claim as 0. |
| `vt_total` | VirusTotal engines that reported on it. |
| `vt_label` | VirusTotal's suggested threat label. |
| `vt_family` | VirusTotal's popular threat names, separated by \|. |
| `vt_type` | VirusTotal's file type. |
| `vt_first_seen` | When VirusTotal first received the file, UTC date. Blank when unknown to VirusTotal or never looked up. |
| `vt_status` | looked up (VirusTotal knows it), unknown to VirusTotal, or blank if never looked up. Only the hash is ever sent; never the file. |
| `mb_status` | MalwareBazaar: shared, already known, withheld (key material), or blank if not shared. |

---

Captured by a Lyrebird honeypot. Services are emulated and nothing captured here was ever run. Hostile by definition -- handle accordingly.
