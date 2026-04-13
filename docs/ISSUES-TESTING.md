# VestFlow - Testing Issues

## Testing Overview

VestFlow requires comprehensive testing for all contracts including vToken mechanics, AMM operations, liquidity management, and oracle integration.

---

## VToken Contract Tests (Issues 1-30)

### TEST-VT-001: Test vToken initialization
Write test verifying vToken initializes with correct parameters.

**Labels**: `testing`, `vtoken`, `initialization`

---

### TEST-VT-002: Test mint vToken
Write test for minting vTokens by locking underlying.

**Labels**: `testing`, `vtoken`, `minting`

---

### TEST-VT-003: Test mint authorization
Verify only authorized AMM can mint vTokens.

**Labels**: `testing`, `vtoken`, `authorization`

---

### TEST-VT-004: Test burn vToken
Write test for burning vTokens to release underlying.

**Labels**: `testing`, `vtoken`, `burning`

---

### TEST-VT-005: Test burn with no vested amount
Verify burn fails when nothing is vested yet.

**Labels**: `testing`, `vtoken`, `validation`

---

### TEST-VT-006: Test burn with partial vesting
Write test for burning when only partial underlying is vested.

**Labels**: `testing`, `vtoken`, `partial`

---

### TEST-VT-007: Test burn after full vesting
Write test for complete burn after vesting period.

**Labels**: `testing`, `vtoken`, `vesting`

---

### TEST-VT-008: Test linear vesting release
Verify linear release calculation at different timestamps.

**Labels**: `testing`, `vtoken`, `vesting`

---

### TEST-VT-009: Test cliff vesting
Verify no release before cliff timestamp.

**Labels**: `testing`, `vtoken`, `vesting`

---

### TEST-VT-010: Test claimable calculation
Write test for claimable amount at various timestamps.

**Labels**: `testing`, `vtoken`, `calculation`

---

### TEST-VT-011: Test transfer
Write test for vToken transfer between addresses.

**Labels**: `testing`, `vtoken`, `transfer`

---

### TEST-VT-012: Test transfer insufficient balance
Verify transfer fails with insufficient balance.

**Labels**: `testing`, `vtoken`, `validation`

---

### TEST-VT-013: Test approve
Write test for approving spender for vTokens.

**Labels**: `testing`, `vtoken`, `approval`

---

### TEST-VT-014: Test transferFrom
Write test for approved spender transfer.

**Labels**: `testing`, `vtoken`, `transfer`

---

### TEST-VT-015: Test transferFrom exceeds allowance
Verify transferFrom fails when exceeding allowance.

**Labels**: `testing`, `vtoken`, `validation`

---

### TEST-VT-016: Test total supply query
Write test for total_supply function.

**Labels**: `testing`, `vtoken`, `query`

---

### TEST-VT-017: Test balance query
Write test for balance_of function.

**Labels**: `testing`, `vtoken`, `query`

---

### TEST-VT-018: Test allowance query
Write test for allowance function.

**Labels**: `testing`, `vtoken`, `query`

---

### TEST-VT-019: Test theoretical value calculation
Write test for vToken value based on time and underlying.

**Labels**: `testing`, `vtoken`, `valuation`

---

### TEST-VT-020: Test vesting progress percentage
Write test for progress percentage calculation.

**Labels**: `testing`, `vtoken`, `calculation`

---

### TEST-VT-021: Test time to full vest
Write test for remaining time calculation.

**Labels**: `testing`, `vtoken`, `calculation`

---

### TEST-VT-022: Test emergency pause
Write test for pausing and unpausing transfers.

**Labels**: `testing`, `vtoken`, `security`

---

### TEST-VT-023: Test mint event emission
Verify mint events are emitted correctly.

**Labels**: `testing`, `vtoken`, `events`

---

### TEST-VT-024: Test burn event emission
Verify burn events are emitted correctly.

**Labels**: `testing`, `vtoken`, `events`

---

### TEST-VT-025: Test transfer event emission
Verify transfer events are emitted correctly.

**Labels**: `testing`, `vtoken`, `events`

---

### TEST-VT-026: Test batch mint
Write test for minting multiple positions at once.

**Labels**: `testing`, `vtoken`, `batch`

---

### TEST-VT-027: Test TWAP tracking
Write test for time-weighted average price updates.

**Labels**: `testing`, `vtoken`, `analytics`

---

### TEST-VT-028: Test metadata functions
Write tests for name, symbol, decimals.

**Labels**: `testing`, `vtoken`, `metadata`

---

### TEST-VT-029: Test underlying balance check
Verify contract tracks underlying correctly.

**Labels**: `testing`, `vtoken`, `verification`

---

### TEST-VT-030: Test vToken upgrade
Write test for WASM upgrade functionality.

**Labels**: `testing`, `vtoken`, `upgrade`

---

## AMM Contract Tests (Issues 31-60)

### TEST-AMM-031: Test AMM initialization
Write test for AMM contract initialization.

**Labels**: `testing`, `amm`, `initialization`

---

### TEST-AMM-032: Test create vToken
Write test for creating new vToken from vesting deposit.

**Labels**: `testing`, `amm`, `creation`

---

### TEST-AMM-033: Test add liquidity
Write test for adding liquidity to pool.

**Labels**: `testing`, `amm`, `liquidity`

---

### TEST-AMM-034: Test add liquidity mint LP tokens
Verify correct LP token amount minted.

**Labels**: `testing`, `amm`, `liquidity`

---

### TEST-AMM-035: Test remove liquidity
Write test for removing liquidity from pool.

**Labels**: `testing`, `amm`, `liquidity`

---

### TEST-AMM-036: Test remove liquidity burns LP tokens
Verify correct LP token amount burned.

**Labels**: `testing`, `amm`, `liquidity`

---

### TEST-AMM-037: Test buy vToken swap
Write test for swapping underlying to vToken.

**Labels**: `testing`, `amm`, `swapping`

---

### TEST-AMM-038: Test sell vToken swap
Write test for swapping vToken to underlying.

**Labels**: `testing`, `amm`, `swapping`

---

### TEST-AMM-039: Test swap calculation
Verify constant product formula output calculation.

**Labels**: `testing`, `amm`, `calculation`

---

### TEST-AMM-040: Test time-based discount
Verify vToken price adjusts with vesting time.

**Labels**: `testing`, `amm`, `pricing`

---

### TEST-AMM-041: Test fee collection
Write test for fee collection on swaps.

**Labels**: `testing`, `amm`, `fees`

---

### TEST-AMM-042: Test fee distribution to LPs
Verify fees are properly distributed.

**Labels**: `testing`, `amm`, `fees`

---

### TEST-AMM-043: Test slippage protection
Verify swap fails when output below minimum.

**Labels**: `testing`, `amm`, `protection`

---

### TEST-AMM-044: Test deadline protection
Verify swap fails after deadline timestamp.

**Labels**: `testing`, `amm`, `protection`

---

### TEST-AMM-045: Test insufficient liquidity error
Verify swap fails when pool lacks liquidity.

**Labels**: `testing`, `amm`, `validation`

---

### TEST-AMM-046: Test get reserves query
Write test for pool reserves query.

**Labels**: `testing`, `amm`, `query`

---

### TEST-AMM-047: Test get quote
Write test for swap quote calculation.

**Labels**: `testing`, `amm`, `query`

---

### TEST-AMM-048: Test LP token calculation
Verify correct LP amount for given liquidity.

**Labels**: `testing`, `amm`, `calculation`

---

### TEST-AMM-049: Test impermanent loss calculation
Write test for IL calculation function.

**Labels**: `testing`, `amm`, `analytics`

---

### TEST-AMM-050: Test TVL calculation
Write test for total value locked query.

**Labels**: `testing`, `amm`, `analytics`

---

### TEST-AMM-051: Test set fee rate
Write test for admin configuring fee rate.

**Labels**: `testing`, `amm`, `configuration`

---

### TEST-AMM-052: Test non-admin cannot set fee
Verify only admin can change fees.

**Labels**: `testing`, `amm`, `authorization`

---

### TEST-AMM-053: Test pause trading
Write test for emergency pause.

**Labels**: `testing`, `amm`, `security`

---

### TEST-AMM-054: Test resume trading
Write test for unpausing.

**Labels**: `testing`, `amm`, `security`

---

### TEST-AMM-055: Test multi-pool support
Write test for managing multiple pools.

**Labels**: `testing`, `amm`, `multi-pool`

---

### TEST-AMM-056: Test get pool by vToken
Write test for pool query by vToken address.

**Labels**: `testing`, `amm`, `query`

---

### TEST-AMM-057: Test price impact calculation
Write test for price impact function.

**Labels**: `testing`, `amm`, `analytics`

---

### TEST-AMM-058: Test oracle integration
Verify oracle is consulted for prices.

**Labels**: `testing`, `amm`, `integration`

---

### TEST-AMM-059: Test vToken validation
Verify illegitimate vTokens are rejected.

**Labels**: `testing`, `amm`, `validation`

---

### TEST-AMM-060: Test AMM upgrade
Write test for WASM upgrade functionality.

**Labels**: `testing`, `amm`, `upgrade`

---

## Liquidity Pool Tests (Issues 61-85)

### TEST-LP-061: Test LP token initialization
Write test for LP token contract initialization.

**Labels**: `testing`, `liquidity-pool`, `initialization`

---

### TEST-LP-062: Test LP token mint
Write test for minting LP tokens.

**Labels**: `testing`, `liquidity-pool`, `minting`

---

### TEST-LP-063: Test LP token burn
Write test for burning LP tokens.

**Labels**: `testing`, `liquidity-pool`, `burning`

---

### TEST-LP-064: Test LP token transfer
Write test for transferring LP positions.

**Labels**: `testing`, `liquidity-pool`, `transfer`

---

### TEST-LP-065: Test LP token approval
Write test for approving LP token spender.

**Labels**: `testing`, `liquidity-pool`, `approval`

---

### TEST-LP-066: Test LP token transferFrom
Write test for approved LP transfer.

**Labels**: `testing`, `liquidity-pool`, `transfer`

---

### TEST-LP-067: Test total supply query
Write test for LP total supply.

**Labels**: `testing`, `liquidity-pool`, `query`

---

### TEST-LP-068: Test balance query
Write test for LP balance of address.

**Labels**: `testing`, `liquidity-pool`, `query`

---

### TEST-LP-069: Test allowance query
Write test for LP allowance.

**Labels**: `testing`, `liquidity-pool`, `query`

---

### TEST-LP-070: Test share of pool calculation
Write test for pool percentage calculation.

**Labels**: `testing`, `liquidity-pool`, `calculation`

---

### TEST-LP-071: Test fee tracking
Verify fees are tracked for each position.

**Labels**: `testing`, `liquidity-pool`, `fees`

---

### TEST-LP-072: Test claim fees
Write test for withdrawing earned fees.

**Labels**: `testing`, `liquidity-pool`, `fees`

---

### TEST-LP-073: Test pending fees calculation
Write test for unclaimed fees query.

**Labels**: `testing`, `liquidity-pool`, `fees`

---

### TEST-LP-074: Test LP token metadata
Write test for LP name and symbol.

**Labels**: `testing`, `liquidity-pool`, `metadata`

---

### TEST-LP-075: Test minimum LP amount
Verify dust positions are rejected.

**Labels**: `testing`, `liquidity-pool`, `limits`

---

### TEST-LP-076: Test LP mint event
Verify LP mint events are emitted.

**Labels**: `testing`, `liquidity-pool`, `events`

---

### TEST-LP-077: Test LP burn event
Verify LP burn events are emitted.

**Labels**: `testing`, `liquidity-pool`, `events`

---

### TEST-LP-078: Test position tracking
Verify creation timestamps are tracked.

**Labels**: `testing`, `liquidity-pool`, `tracking`

---

### TEST-LP-079: Test LP token value calculation
Write test for underlying value of LP tokens.

**Labels**: `testing`, `liquidity-pool`, `valuation`

---

### TEST-LP-080: Test emergency withdraw
Write test for admin emergency function.

**Labels**: `testing`, `liquidity-pool`, `emergency`

---

### TEST-LP-081: Test fee claim cooldown
Verify cooldown between fee claims.

**Labels**: `testing`, `liquidity-pool`, `limits`

---

### TEST-LP-082: Test position info query
Write test for full position details.

**Labels**: `testing`, `liquidity-pool`, `query`

---

### TEST-LP-083: Test LP decimals
Verify LP token decimals are correct.

**Labels**: `testing`, `liquidity-pool`, `metadata`

---

### TEST-LP-084: Test NFT representation (optional)
Write test for optional NFT LP positions.

**Labels**: `testing`, `liquidity-pool`, `nft`

---

### TEST-LP-085: Test LP upgrade
Write test for WASM upgrade functionality.

**Labels**: `testing`, `liquidity-pool`, `upgrade`

---

## Oracle Contract Tests (Issues 86-100)

### TEST-OR-086: Test oracle initialization
Write test for oracle contract initialization.

**Labels**: `testing`, `oracle`, `initialization`

---

### TEST-OR-087: Test set price
Write test for admin updating price.

**Labels**: `testing`, `oracle`, `price-feed`

---

### TEST-OR-088: Test non-admin cannot set price
Verify only admin can update prices.

**Labels**: `testing`, `oracle`, `authorization`

---

### TEST-OR-089: Test get price
Write test for price query.

**Labels**: `testing`, `oracle`, `query`

---

### TEST-OR-090: Test add price source
Write test for adding authorized source.

**Labels**: `testing`, `oracle`, `sources`

---

### TEST-OR-091: Test remove price source
Write test for removing source.

**Labels**: `testing`, `oracle`, `sources`

---

### TEST-OR-092: Test vToken fair value calculation
Write test for fair value from price and time.

**Labels**: `testing`, `oracle`, `valuation`

---

### TEST-OR-093: Test vesting schedule verification
Write test for schedule verification.

**Labels**: `testing`, `oracle`, `verification`

---

### TEST-OR-094: Test price staleness check
Verify stale prices are rejected.

**Labels**: `testing`, `oracle`, `validation`

---

### TEST-OR-095: Test historical price query
Write test for historical price retrieval.

**Labels**: `testing`, `oracle`, `query`

---

### TEST-OR-096: Test multi-source prices
Write test for prices from multiple sources.

**Labels**: `testing`, `oracle`, `multi-source`

---

### TEST-OR-097: Test median price calculation
Write test for price aggregation.

**Labels**: `testing`, `oracle`, `aggregation`

---

### TEST-OR-098: Test price update event
Verify price events are emitted.

**Labels**: `testing`, `oracle`, `events`

---

### TEST-OR-099: Test oracle heartbeat
Write test for oracle health check.

**Labels**: `testing`, `oracle`, `monitoring`

---

### TEST-OR-100: Test oracle upgrade
Write test for WASM upgrade functionality.

**Labels**: `testing`, `oracle`, `upgrade`
