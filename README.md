[Solana Wallet Nft Balance API](https://apify.com/vybe/solana-wallet-nft-balance-api?fpr=data)

# Fetch Wallet NFT Balances & Holdings

## Solana API Summary

Fetch Wallet NFT Balances & Holdings

## Solana API Description

Solana API endpoint for fetching wallet NFT balances and holdings with collection metadata, floor prices, attributes, and total portfolio value in SOL and USD.

This Solana API actor is designed for search visibility and developer onboarding, with practical endpoint context, strong keyword coverage, and direct doc links for implementation.

Explore docs here: [Fetch Wallet NFT Balances & Holdings Docs](https://docs.vybenetwork.com/reference/get_wallet_nfts_v4) and [Solana API Docs](https://docs.vybenetwork.com/).

## Solana API Usage

Use this endpoint for Solana analytics, token and market intelligence, wallet behavior analysis, and trading automation. The actor follows the official Vybe OpenAPI contract for consistent and accurate integrations.

## Parameters

- `ownerAddress` (path, required) - The public key (pubKey) associated with the Solana account.
- `includeNoPriceBalance` (query, optional) - Whether or not we should include NFTs we do not track prices for.
- `sortByAsc` (query, optional) - Sort ascending based on amount or value of positions. Only one of sort_by_asc or sort_by_desc can be used
- `sortByDesc` (query, optional) - Sort descending based on amount or value of positions. Only one of sort_by_asc or sort_by_desc can be used
- `limit` (query, optional) - The limit of entries to return. If not passed, first 1000 entries are returned (the maximum).
- `page` (query, optional) - The requested page.

## Responses

- **200**: Successful response
- **400**: Invalid request
- **500**: Internal server error

## Resources

- Base server from OpenAPI: `https://api.vybenetwork.xyz/`
- Source spec file: `openapi_spec.json`
- Endpoint Docs: [Fetch Wallet NFT Balances & Holdings Docs](https://docs.vybenetwork.com/reference/get_wallet_nfts_v4)
- Solana API Docs: [https://docs.vybenetwork.com/](https://docs.vybenetwork.com/)