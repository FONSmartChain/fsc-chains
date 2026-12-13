# FON Smart Chain — EVM Chain Registry (`fsc-chains`)

Chain metadata registry following the [CAIP-2](https://github.com/ChainAgnostic/CAIPs/blob/master/CAIPs/caip-2.md) and [EIP-155](https://eips.ethereum.org/EIPS/eip-155) chain specification, maintained by **FON Smart Chain (`FSC`)**.

## FON Smart Chain Mainnet Entry

Defined in [`_data/chains/eip155-201022.json`](./_data/chains/eip155-201022.json) with icon metadata in [`_data/icons/fon.json`](./_data/icons/fon.json):

```json
{
  "name": "FON Smart Chain",
  "chain": "FSC",
  "rpc": [
    "https://fsc-dataseed1.fonscan.io",
    "https://fsc-dataseed2.fonscan.io",
    "https://fsc-dataseed3.fonscan.io",
    "https://fsc-dataseed4.fonscan.io"
  ],
  "faucets": [],
  "nativeCurrency": {
    "name": "FON",
    "symbol": "FON",
    "decimals": 18
  },
  "infoURL": "https://fonchain.io/",
  "shortName": "FON",
  "chainId": 201022,
  "networkId": 201022,
  "icon": "fon",
  "explorers": [
    {
      "name": "FON Smart Chain Explorer",
      "url": "https://fonscan.io",
      "standard": "none"
    }
  ]
}
```

## Validation

Chain definitions live under `_data/chains/` and icon definitions live under `_data/icons/`. To validate all JSON schemas locally:

```bash
./gradlew run
```

## License

Released under the MIT License. See [`LICENSE`](./LICENSE) for details.
