The [components of the macroverse system](https://github.com/NovakDistributed/macroverse/tree/master/contracts) are deployed at the following addresses on the specified Ethereum networks.

These lists can be extracted with variations on:
```
cat build/contracts/*.json | jq -c 'select( .networks."4".address) | [.contractName, .networks."4".address]' | tr -d '"' | tr '[],' '|||' | sort
```

## Rinkeby (Network ID 4)

|Contract|Address|
|---|---|
|Macroverse|0xB9dcCFc4a2814CD4b8dCc75fccD59E8E873e526e|
|MacroverseExistenceChecker|0x0b757Bf9b2A52C6994385559506b2B537873647a|
|MacroverseMoonGenerator|0x29670dd9df0075572178Fd137BE631557cF4c45E|
|MacroverseNFTUtils|0xbd3fb8Ae1822689a6338298BF407F794d209a9c6|
|MacroverseRealEstate|0x9D0D8B145efe0cbBCf723E7529Dd34336bBb42d6|
|MacroverseStarGenerator|0x1BDe132E8887d2369D96bA642C0770AD3C0DDa3e|
|MacroverseStarGeneratorPatch1|0x069c83Add25e3a65958206Fff661DaabEEC6cbcA|
|MacroverseStarRegistry|0x10b060471341A80886755854695133DEE05c85FA|
|MacroverseSystemGenerator|0x9f27389b1a40Db4B5f0781457143DD16a204964b|
|MacroverseSystemGeneratorPart1|0xcCDA49D04f3334b1742c9fC55A8630B64570D486|
|MacroverseSystemGeneratorPart2|0x156C3Bb1d84B8697647c6B164c4d7CD0Dfcb9ae7|
|MacroverseUniversalRegistry|0xd7b615Bc29276CdE417A47eE011e41A8d756030f|
|Migrations|0xc30f9b89D22b8429BeF4631f13C0Bb41f7f16027|
|MinimumBalanceAccessControl|0xd38232b3a765B5fF6f59948B4303aa58026Fb2aA|
|OrbitalMechanics|0x89241156892C54f0A42dd960726C533707EEf006|
|RealMath|0x7a5B1a0Ce60c0Bb7eA228c265CD526bbF5Bbdb32|
|RNG|0x998d8eea9750e8a98cdbA0B2AE35374418E13A1c|
|TestnetMRVToken|0x45fADE0eF81524c32B129D8dcb8da205fE729A2F|
|UnrestrictedAccessControl|0xB7eF25266908b65B0e01fE0C2Cc185EEEDe4A072|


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