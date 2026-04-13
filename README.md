# VestFlow

**Vesting-to-Liquidity AMM**

VestFlow converts locked vesting schedules into tradable vTokens, creating instant liquidity for illiquid positions. Built on Stellar Soroban.

## The Concept

Token vesting locks up value for months or years. VestFlow solves this by:

- Converting vesting positions into vTokens (tradeable claims on future tokens)
- Creating an AMM where users can swap vTokens for immediate liquidity
- Market determines fair price based on time to full vesting

## Key Features

- **VToken Contract**: Tokens representing future vesting claims
- **AMM Contract**: Automated market maker for vToken trading
- **Liquidity Pool Contract**: Manages LP positions and fee distribution
- **Oracle Contract**: Provides price feeds and vesting schedule verification

## How It Works

1. User deposits locked vesting tokens → receives vTokens
2. vTokens can be traded on the AMM for immediate liquidity
3. Buyers purchase vTokens at market-determined discount
4. Upon vesting completion, vToken holders can burn for full underlying

## Price Determination

vToken prices are determined by:
- Underlying token price (from oracle)
- Time remaining to full vesting
- Market supply and demand

## Project Structure

```
VestFlow/
├── contracts/          # Soroban smart contracts
├── frontend/           # Next.js trading interface
├── backend/            # Event indexer and API
├── docs/               # Issue trackers and guides
└── scripts/            # Deployment scripts
```

## Getting Started

See [docs/ISSUES-CONTRACT.md](docs/ISSUES-CONTRACT.md) for smart contract issues.
See [docs/ISSUES-FRONTEND.md](docs/ISSUES-FRONTEND.md) for frontend issues.
See [docs/ISSUES-TESTING.md](docs/ISSUES-TESTING.md) for testing issues.
See [docs/ISSUES-BACKEND.md](docs/ISSUES-BACKEND.md) for backend issues.

## License

MIT
