# Real Estate Closing Services

Create a transaction platform with title examination, document preparation, escrow management, and recording for real estate closing service providers.

## How It Works

The contract tracks real estate closings through six stages: initiated, title examination, documents prepared, escrow held, recorded, and completed. Each stage has specific functions and authorization requirements.

Title examiners submit their findings with a clear/unclear flag and issue descriptions. Document preparation stores hashes for verification without storing full documents on-chain. Escrow deposits are restricted to the buyer principal, and recording finalizes the transaction with official recording numbers and fees.

## Design Choices

Stage progression uses merge operations to update transaction status while preserving other fields. Document signing tracking supports buyer and seller signatures separately. Authorization ensures only approved closing agents can manage most functions, while buyers control their escrow deposits.

All timestamps use block height for consistent, verifiable transaction history. The document hash approach balances transparency with efficiency by proving document existence without storing large files on-chain.
