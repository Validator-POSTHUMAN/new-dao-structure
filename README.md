# POSTHUMAN DAO Structure

This repository documents the current POSTHUMAN DAO and SubDAO structure after
the 2026 PHMN migration to Cosmos Hub TokenFactory.

The previous SubDAO registry is archived here:

- https://github.com/Validator-POSTHUMAN/SubDAOs

## Current Structure

### POSTHUMAN DAS

- DAO DAO page:
  https://daodao.zone/dao/cosmos1lj6knrgumqr5a9jxmkqeag476gmzgn24mv0w3548tyw6a5ryr7ms6xl599
- Role: main POSTHUMAN DAS governance space.
- Governance token: new PHMN on Cosmos Hub TokenFactory.
- PHMN denom:
  `factory/cosmos146s5j3t7gh2g37ywm47dp8avhesu2htvjjaxq7z55e7xj0rq0k8q5qnjjy/PHMN`

### Strategic Treasury SubDAO

- DAO DAO page:
  https://daodao.zone/dao/cosmos146s5j3t7gh2g37ywm47dp8avhesu2htvjjaxq7z55e7xj0rq0k8q5qnjjy
- Role: strategic treasury and new PHMN release authority.
- Initial responsibility: hold and release new PHMN for the migration and future
  stakedrops.
- Governance rule: 5 members, 3 of 5 votes required for a proposal to pass.
- TokenFactory role: creator/admin of the new PHMN denom.
- New PHMN denom:
  `factory/cosmos146s5j3t7gh2g37ywm47dp8avhesu2htvjjaxq7z55e7xj0rq0k8q5qnjjy/PHMN`

### Liquidity SubDAO

- DAO DAO page:
  https://daodao.zone/dao/cosmos1pu90e2gm2kq9lvheqzrh0tl9dw5aqg6v5gr9jug2eqdel0vzuxkqvg72nn
- Role: liquidity management for the new PHMN after the migration flow.
- Liquidity timing: liquidity is added after the weekly new-PHMN DAS lock window
  closes.

### Reputation SubDAO

- DAO DAO page:
  https://daodao.zone/dao/cosmos1nxxz937qd6zqxllwplydy6hts97c4amaqj8jxa57nsme3dmckk4s3mqujr
- Role: reputation treasury and RESP TokenFactory authority for the RESP
  migration.
- RESP denom:
  `factory/cosmos1nxxz937qd6zqxllwplydy6hts97c4amaqj8jxa57nsme3dmckk4s3mqujr/RESP`
- RESP migration data:
  https://github.com/Validator-POSTHUMAN/new-resp

## New PHMN

The new PHMN token was created on Cosmos Hub through TokenFactory.

- Chain: Cosmos Hub
- Chain ID: `cosmoshub-4`
- Type: TokenFactory SDK coin
- Denom:
  `factory/cosmos146s5j3t7gh2g37ywm47dp8avhesu2htvjjaxq7z55e7xj0rq0k8q5qnjjy/PHMN`
- Display denom: `phmn`
- Symbol: `PHMN`
- Exponent: `6`
- TokenFactory creator/admin:
  `cosmos146s5j3t7gh2g37ywm47dp8avhesu2htvjjaxq7z55e7xj0rq0k8q5qnjjy`
- Logo PNG:
  [assets/phmn-new-logo-big.png](assets/phmn-new-logo-big.png)
- Logo SVG:
  [assets/phmn.svg](assets/phmn.svg)

## New RESP

The new RESP token is planned on Cosmos Hub through TokenFactory under the new
Reputation SubDAO.

- Chain: Cosmos Hub
- Chain ID: `cosmoshub-4`
- Type: TokenFactory SDK coin
- Planned denom:
  `factory/cosmos1nxxz937qd6zqxllwplydy6hts97c4amaqj8jxa57nsme3dmckk4s3mqujr/RESP`
- Display denom: `resp`
- Symbol: `RESP`
- Exponent: `6`
- TokenFactory creator/admin:
  `cosmos1nxxz937qd6zqxllwplydy6hts97c4amaqj8jxa57nsme3dmckk4s3mqujr`
- Migration repository:
  https://github.com/Validator-POSTHUMAN/new-resp

## Migration Flow

1. New PHMN is held in the Strategic Treasury SubDAO.
2. On 2026-06-22, new PHMN is distributed to holders of old PHMN according to
   the snapshot and rules published in:
   https://github.com/Validator-POSTHUMAN/new-phmn
3. After distribution, a one-week window opens for holders to lock new PHMN in
   the new POSTHUMAN DAS.
4. After the weekly lock window closes, liquidity with the new PHMN is added to
   liquidity pools.
5. RESP migration data is published in
   https://github.com/Validator-POSTHUMAN/new-resp. Old Reputation SubDAO RESP
   and incident/Olim-linked RESP are routed to the new Reputation SubDAO
   treasury.

## Related Repositories

- Official PHMN migration statement:
  ./docs/official-phmn-migration-statement.md
- New PHMN migration data:
  https://github.com/Validator-POSTHUMAN/new-phmn
- New RESP migration data:
  https://github.com/Validator-POSTHUMAN/new-resp
- Archived previous SubDAO registry:
  https://github.com/Validator-POSTHUMAN/SubDAOs
- POSTHUMAN website:
  https://www.posthuman.digital/
