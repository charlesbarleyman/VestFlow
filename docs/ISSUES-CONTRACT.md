# VestFlow - Smart Contract Issues

## Contract Architecture Overview

VestFlow consists of 4 main contracts:
- **Vesting AMM Contract**: Automated market maker for vToken trading
- **Liquidity Pool Contract**: Manages liquidity positions and swaps
- **VToken Contract**: ERC-20 style tokens representing future vesting claims
- **Oracle Contract**: Provides price feeds and vesting schedule verification

---

## VToken Contract Issues (Issues 1-30)

### SC-VT-001: Initialize vToken contract
Implement `initialize` function that sets up the token with underlying asset reference, vesting schedule ID, and decimals.

**Labels**: `smart-contract`, `vtoken`, `initialization`, `good-first-issue`

---

### SC-VT-002: Mint vTokens from vesting schedule
Implement `mint` function that locks underlying vesting tokens and mints corresponding vTokens 1:1.

**Labels**: `smart-contract`, `vtoken`, `minting`

---

### SC-VT-003: Burn vTokens to release underlying
Implement `burn` function that burns vTokens and releases vested underlying tokens to the burner.

**Labels**: `smart-contract`, `vtoken`, `burning`

---

### SC-VT-004: Calculate claimable amount at current time
Implement function to calculate how much underlying is claimable based on vesting schedule progress.

**Labels**: `smart-contract`, `vtoken`, `calculation`

---

### SC-VT-005: Implement linear vesting release
Implement linear release of underlying tokens as vesting cliff and duration progress.

**Labels**: `smart-contract`, `vtoken`, `vesting`

---

### SC-VT-006: Implement cliff vesting logic
Add cliff period logic where no tokens are claimable before cliff timestamp.

**Labels**: `smart-contract`, `vtoken`, `vesting`

---

### SC-VT-007: Transfer vTokens
Implement standard ERC-20 style transfer function for vTokens.

**Labels**: `smart-contract`, `vtoken`, `transfer`

---

### SC-VT-008: Approve spender for vTokens
Implement approve/allowance pattern for delegated transfers.

**Labels**: `smart-contract`, `vtoken`, `approval`

---

### SC-VT-009: Transfer from approved amount
Implement transferFrom for approved spender transfers.

**Labels**: `smart-contract`, `vtoken`, `transfer`

---

### SC-VT-010: Query total supply
Implement `total_supply` returning total minted vTokens.

**Labels**: `smart-contract`, `vtoken`, `query`

---

### SC-VT-011: Query balance of address
Implement `balance_of` returning vToken balance for address.

**Labels**: `smart-contract`, `vtoken`, `query`

---

### SC-VT-012: Query allowance
Implement `allowance` returning approved amount for spender.

**Labels**: `smart-contract`, `vtoken`, `query`

---

### SC-VT-013: Calculate vToken theoretical value
Implement value calculation based on time to full vest and underlying price.

**Labels**: `smart-contract`, `vtoken`, `valuation`

---

### SC-VT-014: Set vesting schedule parameters
Implement `set_schedule` to configure cliff and duration for the vToken.

**Labels**: `smart-contract`, `vtoken`, `configuration`

---

### SC-VT-015: Link to original vesting contract
Store reference to the source vesting contract for verification.

**Labels**: `smart-contract`, `vtoken`, `integration`

---

### SC-VT-016: Validate mint authority
Ensure only authorized vesting AMM can mint new vTokens.

**Labels**: `smart-contract`, `vtoken`, `authorization`

---

### SC-VT-017: Emit mint events
Emit events when vTokens are minted with amount and recipient.

**Labels**: `smart-contract`, `vtoken`, `events`

---

### SC-VT-018: Emit burn events
Emit events when vTokens are burned with amount and underlying released.

**Labels**: `smart-contract`, `vtoken`, `events`

---

### SC-VT-019: Emit transfer events
Emit transfer events for all token movements.

**Labels**: `smart-contract`, `vtoken`, `events`

---

### SC-VT-020: Implement batch mint for AMM
Add batch mint functionality for creating multiple vToken positions.

**Labels**: `smart-contract`, `vtoken`, `batch`

---

### SC-VT-021: Add time-weighted average price tracking
Track TWAP for vToken to inform AMM pricing.

**Labels**: `smart-contract`, `vtoken`, `analytics`

---

### SC-VT-022: Implement emergency pause
Add pause functionality for emergency situations.

**Labels**: `smart-contract`, `vtoken`, `security`

---

### SC-VT-023: Add admin role management
Implement admin role for configuration changes.

**Labels**: `smart-contract`, `vtoken`, `admin`

---

### SC-VT-024: Set token metadata
Implement name, symbol, and decimals configuration.

**Labels**: `smart-contract`, `vtoken`, `metadata`

---

### SC-VT-025: Calculate time to full vest
Implement function returning seconds until full vesting complete.

**Labels**: `smart-contract`, `vtoken`, `calculation`

---

### SC-VT-026: Add vesting progress percentage
Implement function returning vesting completion percentage.

**Labels**: `smart-contract`, `vtoken`, `query`

---

### SC-VT-027: Validate burn after full vesting
Ensure vTokens can be burned for full underlying amount after vesting completes.

**Labels**: `smart-contract`, `vtoken`, `validation`

---

### SC-VT-028: Handle partial vesting burn
Implement burn when only partial underlying is vested.

**Labels**: `smart-contract`, `vtoken`, `partial`

---

### SC-VT-029: Add underlying token balance check
Verify contract holds sufficient underlying for outstanding vTokens.

**Labels**: `smart-contract`, `vtoken`, `verification`

---

### SC-VT-030: Upgrade vToken contract WASM
Implement upgradeable contract pattern for vToken.

**Labels**: `smart-contract`, `vtoken`, `upgrade`

---

## Vesting AMM Contract Issues (Issues 31-60)

### SC-AMM-031: Initialize AMM contract
Implement `initialize` setting up admin, fee rate, and oracle reference.

**Labels**: `smart-contract`, `amm`, `initialization`

---

### SC-AMM-032: Create vToken from vesting deposit
Implement `create_vtoken` that locks vesting tokens and deploys new vToken contract.

**Labels**: `smart-contract`, `amm`, `creation`

---

### SC-AMM-033: Add liquidity to vToken pool
Implement `add_liquidity` allowing users to provide vToken/underlying pairs.

**Labels**: `smart-contract`, `amm`, `liquidity`

---

### SC-AMM-034: Remove liquidity from pool
Implement `remove_liquidity` for withdrawing LP positions.

**Labels**: `smart-contract`, `amm`, `liquidity`

---

### SC-AMM-035: Swap underlying for vToken
Implement `buy_vtoken` to purchase vTokens with underlying tokens.

**Labels**: `smart-contract`, `amm`, `swapping`

---

### SC-AMM-036: Swap vToken for underlying
Implement `sell_vtoken` to sell vTokens for underlying tokens.

**Labels**: `smart-contract`, `amm`, `swapping`

---

### SC-AMM-037: Calculate swap output amount
Implement constant product formula for swap amount calculation.

**Labels**: `smart-contract`, `amm`, `calculation`

---

### SC-AMM-038: Apply time-based discount
Adjust vToken price based on time remaining to full vesting.

**Labels**: `smart-contract`, `amm`, `pricing`

---

### SC-AMM-039: Collect trading fees
Implement fee collection on each swap.

**Labels**: `smart-contract`, `amm`, `fees`

---

### SC-AMM-040: Distribute fees to LPs
Implement fee distribution to liquidity providers.

**Labels**: `smart-contract`, `amm`, `fees`

---

### SC-AMM-041: Set swap fee rate
Implement `set_fee_rate` for admin to configure trading fee.

**Labels**: `smart-contract`, `amm`, `configuration`

---

### SC-AMM-042: Get pool reserves
Implement query for current vToken and underlying reserves.

**Labels**: `smart-contract`, `amm`, `query`

---

### SC-AMM-043: Calculate LP token amount
Implement calculation of LP tokens minted for liquidity provided.

**Labels**: `smart-contract`, `amm`, `calculation`

---

### SC-AMM-044: Get swap quote
Implement `get_quote` returning expected output for input amount.

**Labels**: `smart-contract`, `amm`, `query`

---

### SC-AMM-045: Validate sufficient liquidity
Add check that pool has enough liquidity for swap.

**Labels**: `smart-contract`, `amm`, `validation`

---

### SC-AMM-046: Implement slippage protection
Add minimum output amount parameter for swaps.

**Labels**: `smart-contract`, `amm`, `protection`

---

### SC-AMM-047: Add deadline for swaps
Implement deadline timestamp to prevent stale transactions.

**Labels**: `smart-contract`, `amm`, `protection`

---

### SC-AMM-048: Emit swap events
Emit events for all swap operations with amounts and participants.

**Labels**: `smart-contract`, `amm`, `events`

---

### SC-AMM-049: Emit liquidity events
Emit events for add/remove liquidity operations.

**Labels**: `smart-contract`, `amm`, `events`

---

### SC-AMM-050: Calculate impermanent loss
Implement function to calculate impermanent loss for LPs.

**Labels**: `smart-contract`, `amm`, `analytics`

---

### SC-AMM-051: Get pool TVL
Implement `get_tvl` returning total value locked in pool.

**Labels**: `smart-contract`, `amm`, `query`

---

### SC-AMM-052: Set admin address
Implement `set_admin` for admin address changes.

**Labels**: `smart-contract`, `amm`, `admin`

---

### SC-AMM-053: Pause trading
Implement emergency pause for all swap operations.

**Labels**: `smart-contract`, `amm`, `security`

---

### SC-AMM-054: Resume trading
Implement unpause functionality.

**Labels**: `smart-contract`, `amm`, `security`

---

### SC-AMM-055: Add multiple pool support
Implement support for multiple vToken pools.

**Labels**: `smart-contract`, `amm`, `multi-pool`

---

### SC-AMM-056: Get pool by vToken address
Implement query to get pool details for specific vToken.

**Labels**: `smart-contract`, `amm`, `query`

---

### SC-AMM-057: Calculate price impact
Implement function showing price impact of trade size.

**Labels**: `smart-contract`, `amm`, `analytics`

---

### SC-AMM-058: Set oracle address
Implement `set_oracle` for oracle contract reference.

**Labels**: `smart-contract`, `amm`, `configuration`

---

### SC-AMM-059: Validate vToken before pool creation
Verify vToken is legitimate before creating pool.

**Labels**: `smart-contract`, `amm`, `validation`

---

### SC-AMM-060: Upgrade AMM contract WASM
Implement upgradeable contract pattern for AMM.

**Labels**: `smart-contract`, `amm`, `upgrade`

---

## Liquidity Pool Contract Issues (Issues 61-85)

### SC-LP-061: Initialize LP token contract
Implement LP token with standard token functions.

**Labels**: `smart-contract`, `liquidity-pool`, `initialization`

---

### SC-LP-062: Mint LP tokens
Implement LP token minting when liquidity is added.

**Labels**: `smart-contract`, `liquidity-pool`, `minting`

---

### SC-LP-063: Burn LP tokens
Implement LP token burning when liquidity is removed.

**Labels**: `smart-contract`, `liquidity-pool`, `burning`

---

### SC-LP-064: Transfer LP tokens
Implement standard transfer for LP positions.

**Labels**: `smart-contract`, `liquidity-pool`, `transfer`

---

### SC-LP-065: Get LP token total supply
Implement query for total LP tokens outstanding.

**Labels**: `smart-contract`, `liquidity-pool`, `query`

---

### SC-LP-066: Get user LP balance
Implement balance query for LP positions.

**Labels**: `smart-contract`, `liquidity-pool`, `query`

---

### SC-LP-067: Calculate LP share of pool
Implement function returning user's percentage of pool.

**Labels**: `smart-contract`, `liquidity-pool`, `calculation`

---

### SC-LP-068: Track accumulated fees per LP
Implement fee tracking for each liquidity position.

**Labels**: `smart-contract`, `liquidity-pool`, `fees`

---

### SC-LP-069: Claim accumulated fees
Implement `claim_fees` for LPs to withdraw earned fees.

**Labels**: `smart-contract`, `liquidity-pool`, `fees`

---

### SC-LP-070: Calculate pending fees
Implement query for unclaimed fees for an LP position.

**Labels**: `smart-contract`, `liquidity-pool`, `query`

---

### SC-LP-071: Add LP token metadata
Implement name and symbol based on pool pair.

**Labels**: `smart-contract`, `liquidity-pool`, `metadata`

---

### SC-LP-072: Emit LP mint events
Emit events when LP tokens are minted.

**Labels**: `smart-contract`, `liquidity-pool`, `events`

---

### SC-LP-073: Emit LP burn events
Emit events when LP tokens are burned.

**Labels**: `smart-contract`, `liquidity-pool`, `events`

---

### SC-LP-074: Set minimum LP amount
Implement minimum liquidity amount to prevent dust.

**Labels**: `smart-contract`, `liquidity-pool`, `limits`

---

### SC-LP-075: Approve spender for LP tokens
Implement approval pattern for LP positions.

**Labels**: `smart-contract`, `liquidity-pool`, `approval`

---

### SC-LP-076: Transfer from approved LP amount
Implement transferFrom for LP positions.

**Labels**: `smart-contract`, `liquidity-pool`, `transfer`

---

### SC-LP-077: Get LP token allowance
Implement allowance query.

**Labels**: `smart-contract`, `liquidity-pool`, `query`

---

### SC-LP-078: Implement LP token decimals
Set and query LP token decimals (usually 18).

**Labels**: `smart-contract`, `liquidity-pool`, `metadata`

---

### SC-LP-079: Add LP position tracking
Track when positions were created for fee calculation.

**Labels**: `smart-contract`, `liquidity-pool`, `tracking`

---

### SC-LP-080: Calculate LP token value
Implement calculation of LP token's underlying value.

**Labels**: `smart-contract`, `liquidity-pool`, `valuation`

---

### SC-LP-081: Add emergency withdraw
Implement function for admin to withdraw stuck tokens.

**Labels**: `smart-contract`, `liquidity-pool`, `emergency`

---

### SC-LP-082: Set fee claim cooldown
Add cooldown period between fee claims.

**Labels**: `smart-contract`, `liquidity-pool`, `limits`

---

### SC-LP-083: Get LP position info
Implement query returning full position details.

**Labels**: `smart-contract`, `liquidity-pool`, `query`

---

### SC-LP-084: Add LP position NFT support (optional)
Implement optional NFT representation for LP positions.

**Labels**: `smart-contract`, `liquidity-pool`, `nft`

---

### SC-LP-085: Upgrade LP contract WASM
Implement upgradeable contract pattern for LP.

**Labels**: `smart-contract`, `liquidity-pool`, `upgrade`

---

## Oracle Contract Issues (Issues 86-100)

### SC-OR-086: Initialize oracle contract
Implement `initialize` setting up admin and data sources.

**Labels**: `smart-contract`, `oracle`, `initialization`

---

### SC-OR-087: Set underlying token price
Implement `set_price` for admin to update price feeds.

**Labels**: `smart-contract`, `oracle`, `price-feed`

---

### SC-OR-088: Get current price
Implement `get_price` returning latest price for token.

**Labels**: `smart-contract`, `oracle`, `query`

---

### SC-OR-089: Add price feed source
Implement adding authorized price data sources.

**Labels**: `smart-contract`, `oracle`, `sources`

---

### SC-OR-090: Remove price feed source
Implement removing unauthorized sources.

**Labels**: `smart-contract`, `oracle`, `sources`

---

### SC-OR-091: Calculate vToken fair value
Implement fair value calculation using underlying price and time to vest.

**Labels**: `smart-contract`, `oracle`, `valuation`

---

### SC-OR-092: Verify vesting schedule
Implement verification that vesting schedule is legitimate.

**Labels**: `smart-contract`, `oracle`, `verification`

---

### SC-OR-093: Set price staleness threshold
Configure max age for price data before invalid.

**Labels**: `smart-contract`, `oracle`, `configuration`

---

### SC-OR-094: Check price freshness
Implement check that price is within staleness threshold.

**Labels**: `smart-contract`, `oracle`, `validation`

---

### SC-OR-095: Get historical price
Implement query for historical price at timestamp.

**Labels**: `smart-contract`, `oracle`, `query`

---

### SC-OR-096: Add multiple price sources
Implement support for prices from multiple sources.

**Labels**: `smart-contract`, `oracle`, `multi-source`

---

### SC-OR-097: Calculate median price
Implement median calculation for price aggregation.

**Labels**: `smart-contract`, `oracle`, `aggregation`

---

### SC-OR-098: Emit price update events
Emit events when prices are updated.

**Labels**: `smart-contract`, `oracle`, `events`

---

### SC-OR-099: Add oracle heartbeat check
Implement health check for oracle updates.

**Labels**: `smart-contract`, `oracle`, `monitoring`

---

### SC-OR-100: Upgrade oracle contract WASM
Implement upgradeable contract pattern for oracle.

**Labels**: `smart-contract`, `oracle`, `upgrade`
