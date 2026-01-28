# Solana Plinko Game Smart Contract

A comprehensive decentralized gaming platform built on the Solana blockchain that implements a provably fair Plinko game using the Anchor framework. This smart contract provides a fully on-chain gaming experience where all game logic, randomness generation, and payout calculations are executed transparently on the blockchain.

The contract leverages Orao VRF (Verifiable Random Function) for cryptographically verifiable randomness, ensuring that game outcomes are fair, transparent, and cannot be manipulated. Players can place bets with multiple balls per game, with each ball's outcome determined by verifiable random values. The system tracks comprehensive statistics for each player, including total games played, amounts wagered, and winnings.

Built with security and scalability in mind, the contract uses Program Derived Addresses (PDAs) for efficient on-chain storage and implements robust access controls for administrative functions. The house management system includes secure vault operations with controlled withdrawal mechanisms, while the game configuration allows for flexible payout structures through configurable bucket weights and multipliers.

This implementation demonstrates best practices for on-chain gaming applications, including input validation, error handling, pause mechanisms, and comprehensive state management. The contract is designed to be production-ready with extensive testing coverage and clear separation of concerns between game logic, house management, and administrative functions.

## Features

- **Provably Fair Gaming**: Leverages Orao VRF for cryptographically verifiable randomness
- **Flexible Betting**: Support for multiple balls per game with configurable bet amounts
- **User Statistics**: Track player performance, total games, wagered amounts, and winnings
- **House Management**: Secure vault system with controlled withdrawals and balance tracking
- **Admin Controls**: Comprehensive administrative functions for game configuration
- **Security First**: Built with Anchor's type-safe framework and comprehensive validation
- **Scalable Architecture**: PDA-based account structure for efficient on-chain storage

## Architecture

### Core Components

- **PlinkoStatus**: Main game configuration and state management
- **House**: Vault management and house balance tracking
- **Game**: Individual game state and results
- **UserStats**: Player statistics and game history

### Key Instructions

| Instruction | Description |
|------------|-------------|
| `initialize` | Initialize the game contract with platform settings |
| `play_game` | Start a new Plinko game with specified balls and bet amount |
| `fulfill_random_words` | Process VRF randomness and calculate game results |
| `set_payout` | Configure bucket weights and payout multipliers |
| `lock_odds` | Lock payout configuration to prevent changes |
| `set_platform_fee` | Update platform fee percentage |
| `set_min_buy_in` | Configure minimum bet amount |
| `set_max_balls` | Set maximum number of balls per game |
| `set_paused` | Pause/unpause the game |
| `withdraw_from_vault` | Withdraw funds from the house vault |

## Prerequisites

- **Rust** (latest stable version)
- **Solana CLI** (v2.1.20 or compatible)
- **Anchor Framework** (v0.31.1)
- **Node.js** (v16 or higher)
- **Yarn** package manager

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd solana-plinko-smart-contract
   ```

2. **Install dependencies**
   ```bash
   yarn install
   ```

3. **Build the program**
   ```bash
   anchor build
   ```

4. **Run tests**
   ```bash
   anchor test
   ```

## Usage

### Initialize the Contract

```typescript
await program.methods
  .initialize(
    new BN(300),        // platformFee (3% = 300/10000)
    new BN(100_000_000), // minBuyIn (0.1 SOL)
    60                  // maxBalls
  )
  .accounts({
    authority: authority.publicKey,
    feeTreasury: feeTreasury.publicKey,
  })
  .rpc();
```

### Play a Game

```typescript
const gameId = new BN(Date.now());
const numBalls = 5;
const betAmount = new BN(100_000_000); // 0.1 SOL per ball

await program.methods
  .playGame(
    force,           // VRF force parameter
    gameId,
    numBalls,
    betAmount
  )
  .accounts({
    player: player.publicKey,
    // ... other accounts
  })
  .rpc();
```

### Configure Payouts

```typescript
const bucketWeights = [100, 200, 300, 200, 100]; // Weight distribution
const payouts = [20000, 15000, 10000, 15000, 20000]; // Payout multipliers

await program.methods
  .setPayout(bucketWeights, payouts)
  .accounts({
    authority: authority.publicKey,
    // ... other accounts
  })
  .rpc();
```

## Project Structure

```
solana-plinko-smart-contract/
├── programs/
│   └── solana-plinko-smart-contract/
│       └── src/
│           ├── lib.rs                    # Main program entry point
│           ├── account.rs                # Account structures
│           ├── errors.rs                 # Custom error definitions
│           ├── instructions/             # Instruction handlers
│           │   ├── initialize.rs
│           │   ├── play_game.rs
│           │   ├── fulfill_random_words.rs
│           │   ├── set_payout.rs
│           │   ├── lock_odds.rs
│           │   ├── set_platform_fee.rs
│           │   ├── set_min_buy_in.rs
│           │   ├── set_max_balls.rs
│           │   ├── set_paused.rs
│           │   └── withdraw_from_vault.rs
│           ├── utils.rs                  # Utility functions
│           └── misc.rs                   # Miscellaneous helpers
├── tests/
│   └── solana-plinko-smart-contract.ts   # Integration tests
├── migrations/
│   └── deploy.ts                         # Deployment script
├── Anchor.toml                            # Anchor configuration
└── package.json                          # Node.js dependencies
```

## Testing

The project includes comprehensive integration tests covering:

- Contract initialization
- Game creation and execution
- VRF randomness fulfillment
- Payout calculations
- Admin functions
- Error handling

Run tests with:
```bash
anchor test
```

## Security Considerations

- **Access Control**: All administrative functions are protected by owner checks
- **Input Validation**: Comprehensive validation for bet amounts, ball counts, and game parameters
- **Pause Mechanism**: Emergency pause functionality to halt game operations
- **Odds Locking**: Once odds are locked, payout configuration cannot be modified
- **VRF Integration**: Uses Orao VRF for provably fair randomness
- **Platform Fee Limits**: Maximum platform fee is capped at 5%
- **Ball Limits**: Maximum number of balls per game is capped at 100

## Game Mechanics

1. **Player places a bet** with specified number of balls and bet amount per ball
2. **VRF request is initiated** to obtain verifiable random values
3. **Randomness is fulfilled** and bucket assignments are calculated
4. **Payouts are calculated** based on bucket weights and payout multipliers
5. **Winnings are transferred** to the player's account

## Account PDAs

- `plinko_status`: `[b"plinko_status"]`
- `house`: `[b"house"]`
- `game`: `[b"game", game_id]`
- `user_stats`: `[b"user_stats", player]`
- `vault`: `[b"vaultseed"]`

## Configuration

Key configuration parameters in `Anchor.toml`:

- **Cluster**: devnet (configurable)
- **Program ID**: `7dzjQ2uoBb9dDC6S4bdAk7rynABaBWrXWaXkp4xBicuv`
- **Anchor Version**: 0.31.1
- **Solana Version**: 2.1.20

## Account Structures

### PlinkoStatus

Main game configuration account containing:
- Owner address
- Platform fee and fee denominator
- Payout denominator
- Minimum buy-in amount
- Maximum balls per game
- Odds locked status
- Paused status
- Bucket weights array
- Payouts array
- Total games, volume, and payouts statistics
- Fee treasury and house account addresses
- VRF force parameter
- Game status

### House

House vault management account containing:
- Owner address
- Total house balance
- Maximum payout allowed
- Total payouts made
- Withdrawals pause status
- Pending random requests count

### Game

Individual game state account containing:
- Game ID
- Player address
- Bet amount and amount for house
- Number of balls
- Bet amount per ball
- Buckets array (where balls landed)
- Payout amount
- Game end status
- VRF request ID
- Creation and end timestamps

### UserStats

Player statistics account containing:
- User address
- Total games played
- Total amount wagered
- Total amount won
- List of game IDs played

## Error Codes

The contract defines the following custom error codes:

- `InvalidNumberOfBalls`: Invalid number of balls specified
- `GameIdAlreadyUsed`: Game ID has already been used
- `InvalidBetAmount`: Bet amount is invalid
- `InvalidValue`: Invalid value provided
- `GamePaused`: Game is currently paused
- `OnlyOwner`: Only owner can call this function
- `OnlyVrf`: Only VRF can call this function
- `OddsLocked`: Odds are locked and cannot be modified
- `InvalidLength`: Invalid bucket weights and payouts length
- `GameNotFound`: Game not found
- `GameAlreadyEnded`: Game has already ended
- `InvalidRequestId`: Invalid request ID provided
- `PlatformFeeTooHigh`: Platform fee cannot exceed 5%
- `VrfFeeTooHigh`: VRF fee cannot exceed 100%
- `MaxBallsTooHigh`: Maximum balls cannot exceed 100
- `InvalidBucketIndex`: Invalid bucket index
- `InsufficientFunds`: Insufficient funds available
- `InvalidRandomWords`: Invalid random words provided
- `RequestIdNotFound`: Request ID not found
- `StillProcessing`: Randomness is still being fulfilled

## Dependencies

### Runtime Dependencies

- `@coral-xyz/anchor`: ^0.31.1 - Anchor framework for Solana development
- `@orao-network/solana-vrf`: ^0.6.1 - Orao VRF integration for verifiable randomness

### Development Dependencies

- `@types/bn.js`: ^5.1.0 - TypeScript types for BN.js
- `@types/chai`: ^4.3.0 - TypeScript types for Chai
- `@types/mocha`: ^9.0.0 - TypeScript types for Mocha
- `chai`: ^4.3.4 - Assertion library for testing
- `mocha`: ^9.0.3 - Testing framework
- `prettier`: ^2.6.2 - Code formatter
- `ts-mocha`: ^10.0.0 - TypeScript support for Mocha
- `typescript`: ^5.7.3 - TypeScript compiler

## License

ISC

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

For issues, questions, or contributions, please open an issue on the repository.
