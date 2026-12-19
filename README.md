# Asentz

Asentz is a USDC vault on Base that manages concentrated-liquidity positions (Aerodrome Slipstream and Uniswap V3).

- App: https://app.asentz.com
- Chain: Base (chain id 8453)

## Official contracts on Base

The source code of every contract listed in this section is verified on Basescan and is an exact match on Sourcify. On Basescan, the ZapRouter proxy (a standard ERC1967Proxy) and the Recovery module are shown as "Similar Match". The vault and the ZapRouter are proxies; the other contracts in this section are not upgradeable.

### Vault

| Contract | Address | Basescan |
|---|---|---|
| RWA Vault (azRWA, ERC-4626 / ERC-7540 proxy) | `0x8D8438489ac5E6A94cA23aC2ED9b2e3FEEAFEb8b` | https://basescan.org/address/0x8D8438489ac5E6A94cA23aC2ED9b2e3FEEAFEb8b |
| RWA Vault implementation | `0x6c7D778C7F1b0a468bE1Df39283B14BcF9819243` | https://basescan.org/address/0x6c7D778C7F1b0a468bE1Df39283B14BcF9819243 |
| Rebalance Executor | `0xcE68576d2677DD4c6C02FB34308e2f55d2eEb477` | https://basescan.org/address/0xcE68576d2677DD4c6C02FB34308e2f55d2eEb477 |

### Vault modules

Code that the vault runs by `delegatecall`. Do not send tokens or approvals to these addresses. The current address of each one can be read from the vault with the function shown.

| Contract | Address | Basescan |
|---|---|---|
| Admin module, `adminModule()` | `0x6B5183b26eeb28E3CCD319FD95ebcA7f5510A9cE` | https://basescan.org/address/0x6B5183b26eeb28E3CCD319FD95ebcA7f5510A9cE |
| LP module, `lpModule()` | `0x9A7Df351e0F1E5Eb3deFB57e1cD7094b3b9c7325` | https://basescan.org/address/0x9A7Df351e0F1E5Eb3deFB57e1cD7094b3b9c7325 |
| Operations module, `opsModule()` | `0x7D1031a991Cf496CE4450bF2b3cA49c6290fC702` | https://basescan.org/address/0x7D1031a991Cf496CE4450bF2b3cA49c6290fC702 |
| Exit module, `exitModule()` | `0x068E6768F75444DfFcfd5415d07f054427Be7D78` | https://basescan.org/address/0x068E6768F75444DfFcfd5415d07f054427Be7D78 |
| Exit auxiliary module, `exitAuxModule()` | `0x7dA8e9314B91CDe85a400ecA67D401880c0Bf317` | https://basescan.org/address/0x7dA8e9314B91CDe85a400ecA67D401880c0Bf317 |
| Exit open module, `exitOpenModule()` | `0x07231Eee45D03304553D836f597041F007528c06` | https://basescan.org/address/0x07231Eee45D03304553D836f597041F007528c06 |
| Recovery module, `recoveryModule()` | `0xB49CF95C542667398f6d58496f59388fD62DBc83` | https://basescan.org/address/0xB49CF95C542667398f6d58496f59388fD62DBc83 |

### Deposit entries (hold the vault's deposit-entry role)

The vault's own `deposit()` and `mint()` revert. The vault takes deposits only through these contracts.

| Contract | Address | Basescan |
|---|---|---|
| Zap Entry (approval target for USDC deposits in the app) | `0xbf1a80310ff3c97fa248e8Cd3818277F4EFA59aE` | https://basescan.org/address/0xbf1a80310ff3c97fa248e8Cd3818277F4EFA59aE |
| AutoDeposit | `0x729780c2A4D2582020C7C46B651394280CB36a05` | https://basescan.org/address/0x729780c2A4D2582020C7C46B651394280CB36a05 |
| Zap Executor | `0xC8eeCF16D5a57722C95f46E02aa1A9707588D474` | https://basescan.org/address/0xC8eeCF16D5a57722C95f46E02aa1A9707588D474 |
| ZapRouter (proxy) | `0x84471dF07F09c1A36bd07e75DE8a348B38764Dbd` | https://basescan.org/address/0x84471dF07F09c1A36bd07e75DE8a348B38764Dbd |
| ZapRouter implementation | `0xAbc37f6a61f983B2a195C4165D275059C0BBF776` | https://basescan.org/address/0xAbc37f6a61f983B2a195C4165D275059C0BBF776 |

### AutoDeposit schedule rules

| Contract | Address | Basescan |
|---|---|---|
| AutoDeposit Interval Rule | `0x9243BF4e43fE01225b5E502bB87687720D9d6b85` | https://basescan.org/address/0x9243BF4e43fE01225b5E502bB87687720D9d6b85 |
| AutoDeposit Monthly Rule | `0xc2B449DFe0F6c5CEf465e7c213Ba2871FD4A10ab` | https://basescan.org/address/0xc2B449DFe0F6c5CEf465e7c213Ba2871FD4A10ab |
| AutoDeposit Calendar Rule | `0x0131cD54a59Ec0bE880a7970862b7E98025476F9` | https://basescan.org/address/0x0131cD54a59Ec0bE880a7970862b7E98025476F9 |

### Zap

The Zap Executor is listed under "Deposit entries".

| Contract | Address | Basescan |
|---|---|---|
| Zap Puller | `0x751681aCCfF805eCfE55D67a43629e53bDC68921` | https://basescan.org/address/0x751681aCCfF805eCfE55D67a43629e53bDC68921 |
| Zap Registry | `0x3ce78Abb315FCa86D4EB990A58346b48Fb7FcCf7` | https://basescan.org/address/0x3ce78Abb315FCa86D4EB990A58346b48Fb7FcCf7 |
| Zap Deployer | `0x4D40f86eef0F0f9290f33457bB1617DE31504312` | https://basescan.org/address/0x4D40f86eef0F0f9290f33457bB1617DE31504312 |
| Zap Fixed Route Adapter | `0x100ea98793Dcd22D9f35b9A8794B2658DA1F2847` | https://basescan.org/address/0x100ea98793Dcd22D9f35b9A8794B2658DA1F2847 |
| Zap ERC-4626 Adapter | `0x4Fa379A6E17b75BC42082F7EffBBD5DA84AfE731` | https://basescan.org/address/0x4Fa379A6E17b75BC42082F7EffBBD5DA84AfE731 |
| Zap Vault Gate | `0xE2E1bBf461888ef719600fD4Ad3a1A05b31BdA35` | https://basescan.org/address/0xE2E1bBf461888ef719600fD4Ad3a1A05b31BdA35 |
| Fee Converter | `0xb5fb74d53aF14718F0bc7c5Bd561A0B58E8326dE` | https://basescan.org/address/0xb5fb74d53aF14718F0bc7c5Bd561A0B58E8326dE |

### Payouts

| Contract | Address | Basescan |
|---|---|---|
| Batch Pay | `0x71C101d2eC764b16990479c88e53e1B2081e3F05` | https://basescan.org/address/0x71C101d2eC764b16990479c88e53e1B2081e3F05 |

## What users approve

- USDC deposits in the app: an ERC-20 approval of USDC to the Zap Entry `0xbf1a80310ff3c97fa248e8Cd3818277F4EFA59aE`. It moves tokens only from the address that calls it, in the same transaction as that caller's deposit. It is not upgradeable and has no admin.
- Auto-deposits: an ERC-20 approval of USDC to the canonical Permit2 contract `0x000000000022D473030F116dDEE9F6B43aC78BA3`, and a Permit2 allowance for AutoDeposit.
- Zap orders: an ERC-20 approval to the Zap Puller `0x751681aCCfF805eCfE55D67a43629e53bDC68921`, or an approval to Permit2 and a signed order. The Zap Puller moves tokens only from the address that calls it, and only to the Zap Executor. It is not upgradeable and has no admin.

## Governance

| Role | Address | Notes |
|---|---|---|
| Admin multisig (Safe, 2-of-3) | `0x3B13Af3ac51c4D07230b157f89F00a2412F8a63f` | Proposer, executor and canceller on all timelocks; holds PAUSER on the vault and the pause role on AutoDeposit; can pause the Zap Registry |
| Timelock (Upgrade) | `0x114415978a6da75Ed706FdD207e1Cb1704E6a241` | Holds UPGRADER_ROLE; minimum delay 3600 s |
| Timelock (Registrar) | `0xDF9250299FC09a0A07947343C33Ed0cD71b209Fd` | Holds REGISTRAR_ROLE; minimum delay 3600 s |
| Timelock (Params / Admin) | `0x1Af3e32385138ded95e2e0D1C3B955C4a7bb5824` | Holds DEFAULT_ADMIN_ROLE on the vault and on AutoDeposit; timelock of the Zap Registry; minimum delay 3600 s |
| Performance fee recipient (Safe, 2-of-3, same signers as admin) | `0xD93Dc3c6B8A932c3D5ba2aA6DFa3bdc376045b1D` | Fee recipient of the vault; receiver of the Fee Converter |
| Zap fee recipient (Safe, 2-of-3, same signers as admin) | `0x0629b5ee564b3B51EE4cAe898BEEd0E6D385b35e` | Fee recipient of the ZapRouter |
| Deployer | `0xB4B0bef6A1e1949b4c2a1706fE5A52066A842Cc6` | Holds no role on the vault |

Current timelock delays and role holders can be read on-chain (`getMinDelay()`, `hasRole()`).

## Retired contracts (not used by the app)

None of these contracts holds the vault's deposit-entry role or manager role.

| Contract | Address |
|---|---|
| RWA Vault implementation (retired) | `0x3f5d33F637C3418E48A20487cf97B61cbaB6a1a1` |
| Rebalance Executor (retired) | `0xF70469F7FEC8F5Cf472d042984bA5dDe0F692895` |
| AutoDeposit (retired) | `0x8b10709575979a40e9A52665DbcBF85A92096625` |
| AutoDeposit (retired), proxy | `0x828abB4588c4E82bf295e1E44B344A99b6b1eAF1` |
| AutoDeposit Implementation (retired) | `0x340620FCCd157a0fffac3A86aF1Ec974af898b64` |
| AutoDeposit Implementation (retired) | `0x5FEA8fc5a86B2c36783E19D7eB903E49386b685a` |
| AutoDeposit Interval Rule (retired) | `0x6B3a39236f5F9B2fB481dA781856ced392c1f231` |
| AutoDeposit Monthly Rule (retired) | `0xe854d27D1117f0b69C99D8E33bdAFc7e172F40b9` |
| ZapRouter (retired) | `0x0d134da0351078464DB060066FA06175Fb794b77` |
| TokenManager (retired) | `0x1F8286DAf08ebe3aaF5237D4947544480D4B3654` |
| ZapRouter (retired) | `0xED862043784Eb3776465c309De6d163343990ff5` |
| TokenManager (retired) | `0xA4fa54Bae90F6bC26d88030DC1abb97421558600` |

## Contact

management@asentz.com
