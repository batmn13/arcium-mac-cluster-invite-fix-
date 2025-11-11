# arcium-mac-cluster-invite-fix-
cluster mac invite fix


## ON EACH NODE MAC RUN THIS 


```
solana config set --url https://api.devnet.solana.com

mkdir -p ~/arx && cd ~/arx

solana-keygen new --outfile node-kp.json --no-bip39-passphrase
solana-keygen new --outfile callback-kp.json --no-bip39-passphrase
openssl genpkey -algorithm Ed25519 -out identity.pem

solana airdrop 2 $(solana address -k node-kp.json)
solana airdrop 2 $(solana address -k callback-kp.json)
```


## Replace <NODE_ID> with your number (example: 1000005432)
## Replace <IP> with that Mac’s LAN IP

```
arcium init-arx-accs \
  --keypair-path node-kp.json \
  --callback-keypair-path callback-kp.json \
  --peer-keypair-path identity.pem \
  --node-offset <NODE_ID> \
  --ip-address <IP> \
  --rpc-url https://api.devnet.solana.com
```

This must be done once per Mac.


## ON THE CLUSTER CONTROLLER MAC (ONLY ONE MACHINE)

Invite nodes after each has run init-arx-accs


```
arcium propose-join-cluster \
  --keypair-path cluster-owner-keypair.json \
  --cluster-offset 10021010 \
  --node-offset <NODE_ID> \
  --rpc-url https://api.devnet.solana.com
```



## BACK ON EACH NODE MAC (AFTER INVITE)


```
arcium join-cluster true \
  --keypair-path node-kp.json \
  --node-offset <NODE_ID> \
  --cluster-offset 10021010 \
  --rpc-url https://api.devnet.solana.com
```


THIS IS THE FINAL FIX 


```
Node Mac:   init-arx-accs
Cluster Mac: propose-join-cluster
Node Mac:   join-cluster
```
