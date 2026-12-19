# Economics Examples

This document contains worked examples for the Stellar-Defi-Vault protocol.
Each example is extracted as a test to prevent staleness.

## Example 1: Initial Deposit

### Input
- Initial stake: 1,000,000 XLM (base units)
- Deposit rate: 100%
- Expected output: Full stake deposited, shares minted

### Expected Output
- Stake receipt NFT minted
- Vault balance updated
- Event emitted: `Deposit`

## Example 2: Reward Claim

### Input
- Reward pool: 10,000 XLM
- User stake: 100,000 XLM
- Claim rate: Proportional
- Expected output: User receives 1,000 XLM in rewards

### Expected Output
- Reward transferred to user
- Reward pool updated
- Event emitted: `RewardClaim`
