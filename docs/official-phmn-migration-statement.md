# Official POSTHUMAN Statement: PHMN Migration

Date: 2026-06-22

POSTHUMAN is migrating PHMN from the old Juno CW20 token to a new Cosmos Hub
TokenFactory token.

## Old PHMN

The old PHMN token is deprecated and no longer represents the current POSTHUMAN
PHMN governance token.

Old PHMN contract address:

`juno1rws84uz7969aaa7pej303udhlkt3j9ca0l3egpcae98jwak9quzq8szn2l`

Old PHMN chain-registry entries are being removed from Cosmos chain-registry,
including the previous Juno CW20 entry and IBC representations that pointed to
that old contract.

Liquidity with the old PHMN has been withdrawn. The old PHMN should not be
treated as the active POSTHUMAN PHMN token.

## New PHMN

The new PHMN token has been created on Cosmos Hub using TokenFactory.

New PHMN denom:

`factory/cosmos146s5j3t7gh2g37ywm47dp8avhesu2htvjjaxq7z55e7xj0rq0k8q5qnjjy/PHMN`

The new PHMN is held by the New Strategic Treasury SubDAO:

https://daodao.zone/dao/cosmos146s5j3t7gh2g37ywm47dp8avhesu2htvjjaxq7z55e7xj0rq0k8q5qnjjy

The new PHMN will be added to Cosmos chain-registry as the active PHMN asset.

## Distribution

New PHMN will be distributed to holders of old PHMN according to the published
snapshot and migration rules:

https://github.com/Validator-POSTHUMAN/new-phmn

After distribution, a weekly window will open for holders to lock the new PHMN
in the new POSTHUMAN DAS.

New POSTHUMAN DAS:

https://daodao.zone/dao/cosmos1lj6knrgumqr5a9jxmkqeag476gmzgn24mv0w3548tyw6a5ryr7ms6xl599

## Liquidity

Liquidity with the old PHMN has been withdrawn.

Liquidity with the new PHMN will be added in the near future after the
distribution and DAS lock-window flow.

## References

- New PHMN migration data and rules:
  https://github.com/Validator-POSTHUMAN/new-phmn
- New POSTHUMAN DAO structure:
  https://github.com/Validator-POSTHUMAN/new-dao-structure
- Archived previous SubDAO registry:
  https://github.com/Validator-POSTHUMAN/SubDAOs
- Cosmos chain-registry branch:
  https://github.com/Validator-POSTHUMAN/chain-registry/tree/add-cosmoshub-phmn-tokenfactory

