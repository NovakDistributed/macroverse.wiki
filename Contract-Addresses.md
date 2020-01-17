The [components of the macroverse system](https://github.com/NovakDistributed/macroverse/tree/master/contracts) are deployed at the following addresses on the specified Ethereum networks.

These lists can be extracted with variations on:
```
cat build/contracts/*.json | jq -c 'select( .networks."4".address) | [.contractName, .networks."4".address]' | tr -d '"' | tr '[],' '|||' | sort
```

## Rinkeby (Network ID 4)

|Contract|Address|
|---|---|
|MacroverseExistenceChecker|0xa6eE2Efa5c46955Ad7DfD44BD0DE726ff72d1390|
|MacroverseMoonGenerator|0x8858a8ABcc651d32736599B7B26D407c58cB0B08|
|MacroverseNFTUtils|0x2F0c4FFEc269812996820898AAAC1000B4c4642E|
|MacroverseRealEstate|0xcBcF565DA94e0a15eadbFb1Cca3981c6762bB2B3|
|MacroverseStarGeneratorPatch1|0xC410F55A2eB500140635DFFb3068f0F1886D3c96|
|MacroverseStarGenerator|0xff5CeebbB3B0963bbA37d4c8C8fab8d71C1A7323|
|MacroverseStarRegistry|0xbD2cb42e3D44a503A55525B8e88D9844884A2a5b|
|MacroverseSystemGeneratorPart1|0xACe2F7EcE256d8b9aB2Aa1CE9F1628A9ea839CEe|
|MacroverseSystemGeneratorPart2|0x82c9607B8C94b01245F569e77621cDaF972D3f26|
|MacroverseSystemGenerator|0x8eEcD31130bB90c9f46743Ad2575467a3f87C5f5|
|MacroverseUniversalRegistry|0x720e54089441930c84f3Ca65F1F639CDB07A5c53|
|Macroverse|0xB6FB97DD5eEE2f93b2d22240805555cF44d0563E|
|Migrations|0x79DBd74af52809C6169DADD2A356d747E1B745D3|
|MinimumBalanceAccessControl|0x9038f95b3E6AEAcF973DC41374Da58538aa88624|
|OrbitalMechanics|0x0990136EB58d2d8c9a427116B818620B66b3316d|
|RNG|0xAFE89bAe65c8257A60dEB22617BB10D31e4019c4|
|RealMath|0xc7426A1Ec7051E0D9b7Fa874C6d9d1b95FbFf871|
|TestnetMRVToken|0xBaa4229B8f2F25A8Ef55EA9Cfd1aD4a753AD0132|
|UnrestrictedAccessControl|0x002a7141bDd1078F82CB17954cff4225e78a3271|

## Mainnet (Network ID 1)

|Contract|Address|
|---|---|
|MRVToken|0xab6cf87a50f17d7f5e1feaf81b6fe9ffbe8ebf84|
|MacroverseStarGenerator|0xc9650c155Bb268A1667B5F9c68701638cAE93d3f|
|MacroverseStarRegistry|0x6c00556f471cbe518007d62bc4aced6d8e537c9d|
|Migrations|0x1B9F998fDD2211E8db0a809576004f0F50B4EDe4|
|MinimumBalanceAccessControl|0x74e43a8b712fef9f3387bfc2f7c5017b51fd8813|
|RNG|0x670a7b074b629e36c2fee2cd2d3683aaa6aa801a|
|RealMath|0x3c018100533af417f286331e0ba3b65a288fa848|
|UnrestrictedAccessControl|0xd85ca484f03c686b8a85b195f4f5fc1753b7c826|