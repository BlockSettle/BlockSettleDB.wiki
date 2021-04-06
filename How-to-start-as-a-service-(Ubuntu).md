mainnet service:
`systemctl --user start armory-mainnet.service`

testnet service:
`systemctl --user start armory-testnet.service`

Other user services:

```
cctracker-mainnet.service
cctracker-testnet.service
bitcoind-mainnet.service
bitcoind-testnet.service
```

To deploy new version:

```
~/build/configs/armorydb/deploy.sh -h 2958e4d3b9d42282193d7424d2c277ff4264762e -m -t
```

Use `-m`/`-t` to deploy mainnet/testnet.