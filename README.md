# Asentz

Asentz is a USDC vault on Base that manages concentrated-liquidity positions (Aerodrome Slipstream and Uniswap V3).

- App: https://app.asentz.com
- Chain: Base (chain id 8453)

## Official contracts on Base

| Contract | Address | Basescan |
|---|---|---|
| RWA Vault (azRWA, ERC-4626 / ERC-7540 proxy) | `0x8D8438489ac5E6A94cA23aC2ED9b2e3FEEAFEb8b` | https://basescan.org/address/0x8D8438489ac5E6A94cA23aC2ED9b2e3FEEAFEb8b |
| RWA Vault implementation | `0x3f5d33F637C3418E48A20487cf97B61cbaB6a1a1` | https://basescan.org/address/0x3f5d33F637C3418E48A20487cf97B61cbaB6a1a1 |
| ZapRouter | `0x0d134da0351078464DB060066FA06175Fb794b77` | https://basescan.org/address/0x0d134da0351078464DB060066FA06175Fb794b77 |
| AutoDeposit (proxy) | `0x828abB4588c4E82bf295e1E44B344A99b6b1eAF1` | https://basescan.org/address/0x828abB4588c4E82bf295e1E44B344A99b6b1eAF1 |
| AutoDeposit implementation | `0x340620fccd157a0fffac3a86af1ec974af898b64` | https://basescan.org/address/0x340620fccd157a0fffac3a86af1ec974af898b64 |
| TokenManager (approval target for USDC deposits via ZapRouter) | `0x1F8286DAf08ebe3aaF5237D4947544480D4B3654` | https://basescan.org/address/0x1F8286DAf08ebe3aaF5237D4947544480D4B3654 |
| Rebalance Executor | `0xF70469F7FEC8F5Cf472d042984bA5dDe0F692895` | https://basescan.org/address/0xF70469F7FEC8F5Cf472d042984bA5dDe0F692895 |

## Governance

| Role | Address | Notes |
|---|---|---|
| Admin multisig (Safe, 2-of-3) | `0x3B13Af3ac51c4D07230b157f89F00a2412F8a63f` | Proposer, executor and canceller on all timelocks; holds PAUSER |
| Timelock (Upgrade) | `0x114415978a6da75Ed706FdD207e1Cb1704E6a241` | Holds UPGRADER_ROLE |
| Timelock (Registrar) | `0xDF9250299FC09a0A07947343C33Ed0cD71b209Fd` | Holds REGISTRAR_ROLE |
| Timelock (Params / Admin) | `0x1Af3e32385138ded95e2e0D1C3B955C4a7bb5824` | Holds DEFAULT_ADMIN_ROLE |
| Zap fee recipient (Safe, 2-of-3, same signers as admin) | `0x0629b5ee564b3B51EE4cAe898BEEd0E6D385b35e` | |
| Deployer | `0xb4B0bef6A1e1949b4c2a1706fE5A52066A842Cc6` | |

Current timelock delays and role holders can be read on-chain (`getMinDelay()`, `hasRole()`).

## Retired contracts (not used by the app)

| Contract | Address |
|---|---|
| ZapRouter (retired) | `0xED862043784Eb3776465c309De6d163343990ff5` |
| TokenManager (retired) | `0xa4fa54bae90f6bc26d88030dc1abb97421558600` |

## Contact

management@asentz.com
