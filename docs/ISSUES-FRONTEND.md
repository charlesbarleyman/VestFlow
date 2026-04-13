# VestFlow - Frontend Issues

## Frontend Architecture Overview

VestFlow frontend is built with Next.js 14, TypeScript, and Tailwind CSS. The dashboard displays vToken markets, trading interface, liquidity pools, and portfolio management.

---

## Setup & Configuration (Issues 1-10)

### FE-001: Initialize Next.js project
Create Next.js 14 project with TypeScript, ESLint, and Tailwind CSS configuration.

**Labels**: `frontend`, `setup`, `good-first-issue`

---

### FE-002: Configure Tailwind CSS theme
Set up Tailwind with VestFlow brand colors and dark mode support.

**Labels**: `frontend`, `setup`, `styling`

---

### FE-003: Set up ESLint and Prettier
Configure ESLint with TypeScript rules and Prettier for formatting.

**Labels**: `frontend`, `setup`, `linting`

---

### FE-004: Configure environment variables
Create `.env.example` with placeholders for RPC URL, contract IDs, and API endpoints.

**Labels**: `frontend`, `setup`, `configuration`

---

### FE-005: Set up path aliases
Configure TypeScript path aliases for clean imports.

**Labels**: `frontend`, `setup`, `configuration`

---

### FE-006: Create base layout component
Implement root layout with header, navigation, and main content area.

**Labels**: `frontend`, `layout`, `core`

---

### FE-007: Implement responsive design
Create mobile-friendly layout with collapsible navigation.

**Labels**: `frontend`, `layout`, `responsive`

---

### FE-008: Add dark mode toggle
Implement theme toggle with localStorage persistence.

**Labels**: `frontend`, `theme`, `ux`

---

### FE-009: Set up loading states
Create global loading indicators and skeleton components.

**Labels**: `frontend`, `ux`, `loading`

---

### FE-010: Configure SEO metadata
Add metadata configuration for each page.

**Labels**: `frontend`, `seo`, `configuration`

---

## Wallet Integration (Issues 11-20)

### FE-011: Integrate Freighter wallet
Implement Freighter wallet connection with status display.

**Labels**: `frontend`, `wallet`, `integration`

---

### FE-012: Handle wallet connection state
Create React context for managing wallet connection.

**Labels**: `frontend`, `wallet`, `state-management`

---

### FE-013: Display connected address
Show truncated wallet address with copy functionality.

**Labels**: `frontend`, `wallet`, `display`

---

### FE-014: Add disconnect functionality
Implement wallet disconnect button.

**Labels**: `frontend`, `wallet`, `actions`

---

### FE-015: Handle network switching
Detect and prompt correct Stellar network.

**Labels**: `frontend`, `wallet`, `network`

---

### FE-016: Display token balances
Show balances for underlying tokens and vTokens.

**Labels**: `frontend`, `wallet`, `balance`

---

### FE-017: Add token approval flow
Implement approve/spend flow for token interactions.

**Labels**: `frontend`, `wallet`, `approval`

---

### FE-018: Handle transaction signing
Create transaction review and signing modal.

**Labels**: `frontend`, `wallet`, `transactions`

---

### FE-019: Handle transaction errors
Display user-friendly error messages.

**Labels**: `frontend`, `wallet`, `error-handling`

---

### FE-020: Add transaction notifications
Show success toasts with explorer links.

**Labels**: `frontend`, `wallet`, `notifications`

---

## Market Overview (Issues 21-40)

### FE-021: Create market list view
Display all available vToken markets with prices.

**Labels**: `frontend`, `market`, `display`

---

### FE-022: Add market cards
Create cards showing vToken symbol, price, and volume.

**Labels**: `frontend`, `market`, `display`

---

### FE-023: Display price change indicators
Show 24h price change percentage with color coding.

**Labels**: `frontend`, `market`, `price`

---

### FE-024: Add market filtering
Implement filter by underlying token type.

**Labels**: `frontend`, `market`, `filtering`

---

### FE-025: Add market sorting
Implement sort by volume, price, TVL.

**Labels**: `frontend`, `market`, `sorting`

---

### FE-026: Display vesting progress
Show progress bar for each vToken's vesting timeline.

**Labels**: `frontend`, `market`, `vesting`

---

### FE-027: Show time to full vest
Display countdown to full vesting completion.

**Labels**: `frontend`, `market`, `vesting`

---

### FE-028: Add market search
Implement search by vToken name or symbol.

**Labels**: `frontend`, `market`, `search`

---

### FE-029: Display discount percentage
Show discount relative to theoretical fair value.

**Labels**: `frontend`, `market`, `pricing`

---

### FE-030: Create market detail page
Build detailed page for individual vToken market.

**Labels**: `frontend`, `market`, `detail`

---

### FE-031: Add price chart
Implement candlestick or line chart for price history.

**Labels**: `frontend`, `market`, `charts`

---

### FE-032: Add volume chart
Display volume history below price chart.

**Labels**: `frontend`, `market`, `charts`

---

### FE-033: Display market statistics
Show 24h high/low, volume, TVL.

**Labels**: `frontend`, `market`, `stats`

---

### FE-034: Add liquidity depth visualization
Create visualization of order book/liquidity depth.

**Labels**: `frontend`, `market`, `liquidity`

---

### FE-035: Show underlying token info
Display information about the underlying token.

**Labels**: `frontend`, `market`, `underlying`

---

### FE-036: Add vesting schedule display
Show the vesting schedule details for the vToken.

**Labels**: `frontend`, `market`, `vesting`

---

### FE-037: Create market info tabs
Add tabs for Overview, Liquidity, History.

**Labels**: `frontend`, `market`, `navigation`

---

### FE-038: Add market alerts
Implement price alert creation and notifications.

**Labels**: `frontend`, `market`, `alerts`

---

### FE-039: Display recent trades
Show list of recent trades for the market.

**Labels**: `frontend`, `market`, `trades`

---

### FE-040: Add market favorites
Implement watchlist/favorites functionality.

**Labels**: `frontend`, `market`, `favorites`

---

## Trading Interface (Issues 41-65)

### FE-041: Create trading panel
Build buy/sell interface for vToken trading.

**Labels**: `frontend`, `trading`, `interface`

---

### FE-042: Add buy tab
Implement vToken purchase interface.

**Labels**: `frontend`, `trading`, `buy`

---

### FE-043: Add sell tab
Implement vToken sale interface.

**Labels**: `frontend`, `trading`, `sell`

---

### FE-044: Implement amount input
Create input field with max button and validation.

**Labels**: `frontend`, `trading`, `input`

---

### FE-045: Display estimated output
Show estimated vTokens received or underlying received.

**Labels**: `frontend`, `trading`, `estimation`

---

### FE-046: Calculate price impact
Display price impact for trade size.

**Labels**: `frontend`, `trading`, `impact`

---

### FE-047: Show minimum received
Display minimum output after slippage.

**Labels**: `frontend`, `trading`, `slippage`

---

### FE-048: Add slippage tolerance setting
Implement slippage tolerance configuration.

**Labels**: `frontend`, `trading`, `settings`

---

### FE-049: Add transaction deadline setting
Implement deadline configuration for swaps.

**Labels**: `frontend`, `trading`, `settings`

---

### FE-050: Validate trade inputs
Add validation for sufficient balance and liquidity.

**Labels**: `frontend`, `trading`, `validation`

---

### FE-051: Display trading fee
Show trading fee for the transaction.

**Labels**: `frontend`, `trading`, `fees`

---

### FE-052: Create trade confirmation modal
Build review modal before executing trade.

**Labels**: `frontend`, `trading`, `confirmation`

---

### FE-053: Execute swap transaction
Implement swap execution through contract.

**Labels**: `frontend`, `trading`, `execution`

---

### FE-054: Handle swap errors
Display specific error messages for swap failures.

**Labels**: `frontend`, `trading`, `error-handling`

---

### FE-055: Show swap success notification
Display success message with transaction details.

**Labels**: `frontend`, `trading`, `notifications`

---

### FE-056: Add swap history
Display user's recent swap transactions.

**Labels**: `frontend`, `trading`, `history`

---

### FE-057: Implement price refresh
Add auto-refresh of swap quotes.

**Labels**: `frontend`, `trading`, `refresh`

---

### FE-058: Add invert price button
Implement button to flip buy/sell direction.

**Labels**: `frontend`, `trading`, `ux`

---

### FE-059: Display exchange rate
Show current exchange rate for the pair.

**Labels**: `frontend`, `trading`, `rate`

---

### FE-060: Add route explanation
Show how the swap will execute.

**Labels**: `frontend`, `trading`, `explanation`

---

### FE-061: Create advanced trading options
Add advanced settings dropdown.

**Labels**: `frontend`, `trading`, `advanced`

---

### FE-062: Add trade analytics
Display average entry price, PnL indicators.

**Labels**: `frontend`, `trading`, `analytics`

---

### FE-063: Implement quick trade buttons
Add preset percentage buttons (25%, 50%, 75%, 100%).

**Labels**: `frontend`, `trading`, `quick`

---

### FE-064: Show approval status
Display if token approval is needed.

**Labels**: `frontend`, `trading`, `approval`

---

### FE-065: Add gas estimation
Display estimated transaction fees.

**Labels**: `frontend`, `trading`, `fees`

---

## Liquidity Management (Issues 66-85)

### FE-066: Create liquidity pools list
Display all available liquidity pools.

**Labels**: `frontend`, `liquidity`, `list`

---

### FE-067: Add pool cards
Create cards showing pool info and APY.

**Labels**: `frontend`, `liquidity`, `display`

---

### FE-068: Display pool TVL
Show total value locked in each pool.

**Labels**: `frontend`, `liquidity`, `tvl`

---

### FE-069: Show pool APY
Display annual percentage yield for LPs.

**Labels**: `frontend`, `liquidity`, `apy`

---

### FE-070: Create add liquidity modal
Build interface for providing liquidity.

**Labels**: `frontend`, `liquidity`, `add`

---

### FE-071: Implement dual input
Create paired input for vToken and underlying amounts.

**Labels**: `frontend`, `liquidity`, `input`

---

### FE-072: Calculate LP tokens received
Show estimated LP tokens for liquidity provided.

**Labels**: `frontend`, `liquidity`, `calculation`

---

### FE-073: Display share of pool
Show resulting percentage ownership of pool.

**Labels**: `frontend`, `liquidity`, `share`

---

### FE-074: Add liquidity confirmation
Build review modal for adding liquidity.

**Labels**: `frontend`, `liquidity`, `confirmation`

---

### FE-075: Execute add liquidity
Implement contract interaction for providing liquidity.

**Labels**: `frontend`, `liquidity`, `execution`

---

### FE-076: Create remove liquidity modal
Build interface for withdrawing liquidity.

**Labels**: `frontend`, `liquidity`, `remove`

---

### FE-077: Implement percentage slider
Create slider for selecting removal percentage.

**Labels**: `frontend`, `liquidity`, `input`

---

### FE-078: Display withdrawal amounts
Show amounts of each token to be received.

**Labels**: `frontend`, `liquidity`, `display`

---

### FE-079: Execute remove liquidity
Implement contract interaction for withdrawal.

**Labels**: `frontend`, `liquidity`, `execution`

---

### FE-080: Show user LP positions
Display user's active liquidity positions.

**Labels**: `frontend`, `liquidity`, `positions`

---

### FE-081: Display pending fees
Show unclaimed fees for each position.

**Labels**: `frontend`, `liquidity`, `fees`

---

### FE-082: Add claim fees button
Implement fee claiming for LP positions.

**Labels**: `frontend`, `liquidity`, `fees`

---

### FE-083: Show impermanent loss info
Display IL warning and explanation.

**Labels**: `frontend`, `liquidity`, `il`

---

### FE-084: Calculate IL for position
Show current impermanent loss for user positions.

**Labels**: `frontend`, `liquidity`, `analytics`

---

### FE-085: Add pool detail page
Create detailed page for individual pool.

**Labels**: `frontend`, `liquidity`, `detail`

---

## Portfolio Dashboard (Issues 86-100)

### FE-086: Create portfolio overview
Display summary of user's holdings.

**Labels**: `frontend`, `portfolio`, `overview`

---

### FE-087: Show total portfolio value
Calculate and display total value across positions.

**Labels**: `frontend`, `portfolio`, `value`

---

### FE-088: Display vToken holdings
List all vTokens owned by user.

**Labels**: `frontend`, `portfolio`, `holdings`

---

### FE-089: Show LP positions
Display user's liquidity provider positions.

**Labels**: `frontend`, `portfolio`, `positions`

---

### FE-090: Add PnL calculations
Show profit/loss for each position.

**Labels**: `frontend`, `portfolio`, `pnl`

---

### FE-091: Create portfolio chart
Implement pie chart of portfolio allocation.

**Labels**: `frontend`, `portfolio`, `charts`

---

### FE-092: Add value history graph
Show portfolio value over time.

**Labels**: `frontend`, `portfolio`, `history`

---

### FE-093: Display pending vesting claims
Show vTokens that can be burned for underlying.

**Labels**: `frontend`, `portfolio`, `vesting`

---

### FE-094: Add burn vToken button
Implement vToken burning for underlying release.

**Labels**: `frontend`, `portfolio`, `burn`

---

### FE-095: Show transaction history
Display all user transactions.

**Labels**: `frontend`, `portfolio`, `history`

---

### FE-096: Add export portfolio
Implement CSV export of portfolio data.

**Labels**: `frontend`, `portfolio`, `export`

---

### FE-097: Create portfolio alerts
Add price alerts for portfolio positions.

**Labels**: `frontend`, `portfolio`, `alerts`

---

### FE-098: Show claimable fees total
Sum up all claimable LP fees.

**Labels**: `frontend`, `portfolio`, `fees`

---

### FE-099: Add portfolio settings
Create settings for portfolio display preferences.

**Labels**: `frontend`, `portfolio`, `settings`

---

### FE-100: Implement portfolio search
Add search/filter for portfolio positions.

**Labels**: `frontend`, `portfolio`, `search`
