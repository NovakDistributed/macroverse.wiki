The [components of the macroverse system](https://github.com/NovakDistributed/macroverse/tree/master/contracts) are deployed at the following addresses on the specified Ethereum networks.

These lists can be extracted with variations on:
```
cat build/contracts/*.json | jq -c 'select( .networks."4".address) | [.contractName, .networks."4".address]' | tr -d '"' | tr '[],' '|||' | sort
```

## Rinkeby (Network ID 4)

|Contract|Address|
|---|---|
|Macroverse|0x4aC71cD03A5DBab0A3E40b471404604BD1E14F88|
|MacroverseExistenceChecker|0xdA30B6f933171E28a1077fDc4e064feFab6Dc338|
|MacroverseMoonGenerator|0xa3049d3713495a4a2C0b6577FaEeA5Ae21AF93dE|
|MacroverseNFTUtils|0x1Be04b58E750D380A0393d1F69958B659B5755C7|
|MacroverseRealEstate|0x2B5CDc25018642d8049F3f7D7FD2Fd030B9541d6|
|MacroverseStarGenerator|0xCFC8Ba6d51D17C2d47F524986ad3c133492a968B|
|MacroverseStarGeneratorPatch1|0xad13432E15B1E04C042011018bcc4DE50610adeD|
|MacroverseStarRegistry|0xd6a6a7001f23C953D7492d36D48d30673E3577fA|
|MacroverseSystemGenerator|0xAcD39EF323F377B6A5562653280db8a0B8fcd122|
|MacroverseSystemGeneratorPart1|0xA4D2143c33681cC0ECe435CFBBa51Ce498Ef49C0|
|MacroverseSystemGeneratorPart2|0x09e9100FDb7DaCC5237B627276B303fc1c291b3e|
|MacroverseUniversalRegistry|0xf1E8fEB3FEcA4F0B34f06718A3fcA527dBfb7ce3|
|Migrations|0x6CB69ce7CdAD559543E4946D2E2F1CD99c54c24e|
|MinimumBalanceAccessControl|0xAe2A65B5a167a5948479B31Ef41533EB1Bdc6124|
|OrbitalMechanics|0x90674F2421712D06c4642614f126DA8c760Cee33|
|RealMath|0x2Bf937842321A3F44deaA00C4cFe68502F39132c|
|RNG|0x6A0dd4741054DbF2d3b27F383d7ac7cf39E8a25C|
|TestnetMRVToken|0x87669FEC14088890F3C8939774C88833D6c4Ad3b|
|UnrestrictedAccessControl|0xB72949842ecf22e2E8b9EF76d9F0a1a4c229e6e8|



## Mainnet (Network ID 1)

|Contract|Address|
|---|---|
|Macroverse|0xE0c2271B6A0Bdab28753EA9b3515871fB1cac977|
|MacroverseExistenceChecker|0xeca76cF8d402D89E80746dBa23ffdc1700e31cc3|
|MacroverseMoonGenerator|0xC77191B17FA5cF27b1545e1F754dA36b85aD8202|
|MacroverseNFTUtils|0xf88399ee90CD8742d8Fae871dE9D01F362e39564|
|MacroverseRealEstate|0xE72f7a7d339A9d4B729dEa0549D39645d51FAaF7|
|MacroverseStarGenerator|0xc9650c155Bb268A1667B5F9c68701638cAE93d3f|
|MacroverseStarGeneratorPatch1|0x144331A4Bdc294b010ad4D0D4d01099c24C1b6F5|
|MacroverseStarRegistry|0x6c00556f471cbe518007d62bc4aced6d8e537c9d|
|MacroverseSystemGenerator|0x1e191609C635bBf27cC337763E3dEdc4E0ED3BB0|
|MacroverseSystemGeneratorPart1|0xc99ad0dd6440b4Be1B0D283Fa7aB044eC974f4Af|
|MacroverseSystemGeneratorPart2|0x6f3De5CeD6bdaF2CBE08B86BC0Bc9118CB935E53|
|MacroverseUniversalRegistry|0x67391801E7564994bdAa80544Ff916A7bCBFCB60|
|Migrations|0x1B9F998fDD2211E8db0a809576004f0F50B4EDe4|
|MinimumBalanceAccessControl|0x74e43a8b712fef9f3387bfc2f7c5017b51fd8813|
|MRVToken|0xab6cf87a50f17d7f5e1feaf81b6fe9ffbe8ebf84|
|OrbitalMechanics|0x0759E3133Df82D9458993286c2BD4c40a24828fc|
|RealMath|0x547aBdDbC2cA50edd8832B8BB1FE1b6Ee2d6cAD7|
|RNG|0x670a7b074b629e36c2fee2cd2d3683aaa6aa801a|
|UnrestrictedAccessControl|0xd85ca484f03c686b8a85b195f4f5fc1753b7c826|
