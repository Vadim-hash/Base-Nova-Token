# NovaToken (NOVA)

Simple ERC-20 token contract written in Solidity `^0.8.22` for testing on Base.

## What's inside
- Standard ERC-20 transfers and allowances
- Token burning (`burn`)
- Owner-controlled transfer pause (`setPaused`)
- Batch distribution (`airdropTokens`)
- Ownership transfer (`transferOwnership`)

## Notes
Initial supply is passed to the constructor in whole tokens (18 decimals are applied automatically).
