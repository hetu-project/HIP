# Hetu Chain Governance Proposal Guide

## 1. Proposal Parameters and Voting Rules

| Parameter            | Default | Description |
|----------------------|---------|-------------|
| **min_deposit**      | 10 000 HETU | Minimum deposit to submit a proposal |
| **max_deposit_period** | 2 days | Deposit period |
| **voting_period**    | 3 days  | Voting period |
| **quorum**           | 33.40 % | Minimum participation |
| **threshold**        | 50 %    | Pass threshold |
| **veto_threshold**   | 33.40 % | Veto threshold |

---

**Voting Rules:**
- YES > 50% AND NO_WITH_VETO < 33.4% → Proposal Passes
- NO_WITH_VETO ≥ 33.4% → Proposal Vetoed (Deposit Burned)
- Participation Rate < 33.4% → Proposal Fails (Deposit Returned)

**Common Query Commands:**
```bash
# View all proposals
hetud query gov proposals

# View active proposals
hetud query gov proposals --status=voting_period

# View my votes
hetud query gov votes 1 $(hetud keys show mykey -a)

# View proposal parameters
hetud query gov params
```

## 2. Complete Guide to Hetu Chain Proposal Process

### 2.1 Proposal Types (Commands)

#### 2.1.1 Text Proposal
```bash
hetud tx gov submit-legacy-proposal \
  --type="Text" \
  --title="Proposal Title" \
  --description="Detailed proposal description" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey \
  --chain-id=hetu_560000 \
  --gas=auto
```

#### 2.1.2 Parameter Change Proposal
```bash
# Create param_change.json
cat > param_change.json << EOF
{
  "title": "Reduce Governance Deposit Requirement",
  "description": "Lower minimum deposit from 10,000 to 1,000 HETU",
  "changes": [
    {
      "subspace": "gov",
      "key": "depositparams",
      "value": {
        "min_deposit": [{"denom": "ahetu", "amount": "1000000000000000000000"}],
        "max_deposit_period": "172800s"
      }
    }
  ],
  "deposit": "10000000000000000000000ahetu"
}
EOF

hetud tx gov submit-legacy-proposal param-change param_change.json \
  --from=mykey --chain-id=hetu_560000 --gas=auto
```

#### 2.1.3 Register Coin Proposal (Register Cosmos Coin as ERC20)
```bash
# Create metadata.json
cat > metadata.json << EOF
{
  "metadata": [{
    "description": "Cosmos Hub Atom",
    "denom_units": [
      {"denom": "ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2", "exponent": 0},
      {"denom": "ATOM", "exponent": 6}
    ],
    "base": "ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2",
    "display": "ATOM",
    "name": "Cosmos Hub Atom",
    "symbol": "ATOM"
  }]
}
EOF

hetud tx gov submit-legacy-proposal register-coin metadata.json \
  --title="Register ATOM as ERC20" \
  --description="Enable ATOM usage in EVM ecosystem" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey --chain-id=hetu_560000 --gas=auto
```

#### 2.1.4 Register ERC20 Proposal (Register ERC20 as Cosmos Coin)
```bash
hetud tx gov submit-legacy-proposal register-erc20 \
  0x1234567890123456789012345678901234567890 \
  --title="Register USDT as Cosmos Token" \
  --description="Enable USDT usage in Cosmos ecosystem" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey --chain-id=hetu_560000 --gas=auto
```

#### 2.1.5 Toggle Token Conversion Proposal (Enable/Disable Conversion)
```bash
hetud tx gov submit-legacy-proposal toggle-token-conversion \
  erc20/0x1234567890123456789012345678901234567890 \
  --title="Pause USDT Conversion" \
  --description="Security issue discovered, pausing conversion" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey --chain-id=hetu_560000 --gas=auto
```

### 2.2 Complete Proposal Process

**Stage 1: Proposal Submission**
```bash
# Submit proposal (returns proposal ID)
hetud tx gov submit-legacy-proposal ... --from=mykey

# Query proposal ID
hetud query gov proposals --status=deposit_period
```

**Stage 2: Deposit Period**
```bash
# View proposal details
hetud query gov proposal 1

# Add deposit (if initial deposit insufficient)
hetud tx gov deposit 1 5000000000000000000000ahetu --from=mykey

# Check deposit progress
hetud query gov deposits 1
```

**Stage 3: Voting Period**
```bash
# Voting options: yes/no/no_with_veto/abstain
hetud tx gov vote 1 yes --from=mykey --chain-id=hetu_560000

# View votes
hetud query gov votes 1

# View voting statistics
hetud query gov tally 1
```

**Stage 4: Result Query**
```bash
# View final proposal status
hetud query gov proposal 1

# Possible statuses:
- PROPOSAL_STATUS_PASSED: Passed
- PROPOSAL_STATUS_REJECTED: Rejected
- PROPOSAL_STATUS_FAILED: Failed (quorum not met)
```

## 3. Proposal Drafts

### 3.1 Text Proposal

**Purpose:** For community discussion, suggestions, declarations, and other non-executable proposals.

**Use Cases:**
- Community development direction discussions
- Brand update suggestions
- Partnership declarations
- Technical roadmap discussions

**Proposal Draft:**
```json
{
  "title": "Hetu Chain 2025 Development Roadmap",
  "description": "Proposal for community discussion and approval of Hetu Chain's 2025 technical development roadmap.\n\n## Background\nHetu Chain has been successfully operating for 6 months, with 15 active subnets and over 1000 validator nodes. To better serve the AI ecosystem, we need to clarify the next phase of development.\n\n## Proposal Content\n\n### Q1 2025\n- Implement cross-chain bridge functionality, supporting asset interoperability with Ethereum and BSC\n- Optimize Yuma consensus algorithm, improving epoch calculation efficiency by 30%\n- Launch subnet SDK to lower AI service integration barrier\n\n### Q2 2025\n- Implement on-chain AI model verification mechanism\n- Launch decentralized model marketplace\n- Support zero-knowledge proof privacy computation\n\n### Q3 2025\n- Implement sharding technology, supporting 100+ subnets running in parallel\n- Launch mobile wallet\n- Integrate decentralized storage (IPFS/Arweave)\n\n### Q4 2025\n- Implement cross-subnet communication protocol\n- Launch DAO governance tools\n- Upgrade mainnet to v2.0\n\n## Budget Requirements\nExecution of this roadmap is estimated to require 500,000 HETU from the community pool for development and auditing.\n\n## Voting Options\n- YES: Agree with this roadmap\n- NO: Disagree with this roadmap\n- NO_WITH_VETO: Strongly oppose and request deposit return\n- ABSTAIN: Abstain",
  "deposit": "10000000000000000000000ahetu"
}
```

**Submission Command:**
```bash
# 1. Create proposal JSON file
cat > text_proposal.json << EOF
{
  "title": "Hetu Chain 2025 Development Roadmap",
  "description": "Proposal for community discussion and approval...",
  "deposit": "10000000000000000000000ahetu"
}
EOF

# 2. Submit proposal
hetud tx gov submit-proposal \
  text_proposal.json \
  --from=mykey \
  --chain-id=hetu_560000 \
  --gas=auto \
  --gas-adjustment=1.5 \
  --gas-prices=20000000000ahetu
```

### 3.2 Parameter Change Proposal

**Purpose:** Modify chain operational parameters.

**Use Cases:**
- Modify block inflation parameters
- Adjust governance parameters (voting period, deposit requirements)
- Modify staking parameters
- Adjust Gas fee parameters

**Proposal Draft: Modify Governance Parameters**
```json
{
  "title": "Lower Governance Proposal Deposit Requirement",
  "description": "## Proposal Background\n\nCurrent proposal deposit requirement is 10,000 HETU, which is too high for regular community members and不利于 community governance participation.\n\n## Proposal Content\n\nLower minimum deposit from 10,000 HETU to 1,000 HETU, enabling more community members to participate in governance.\n\n## Impact Analysis\n\n**Benefits:**\n- Lower participation barrier, increase community activity\n- Encourage more innovative proposals\n- Enhance decentralization\n\n**Risks:**\n- May increase spam proposals\n- Requires more active community voting participation\n\n**Mitigation Measures:**\n- Maintain voting period unchanged for sufficient discussion\n- Strengthen community education to improve proposal quality\n\n## Technical Details\n\nModify `gov` module's `min_deposit` parameter:\n- Current value: 10000000000000000000000 ahetu (10,000 HETU)\n- New value: 1000000000000000000000 ahetu (1,000 HETU)",
  "changes": [
    {
      "subspace": "gov",
      "key": "depositparams",
      "value": {
        "min_deposit": [
          {
            "denom": "ahetu",
            "amount": "1000000000000000000000"
          }
        ],
        "max_deposit_period": "172800s"
      }
    }
  ],
  "deposit": "10000000000000000000000ahetu"
}
```

**Proposal Draft: Modify Block Inflation Parameters**
```json
{
  "title": "Adjust Subnet Reward Distribution Ratio",
  "description": "## Proposal Background\n\nCurrent subnet reward ratio dynamically adjusts with subnet count, up to 50%. With subnet count reaching 20, we observe:\n\n1. Validator rewards decreasing, affecting network security\n2. Intense competition between subnets, new subnets struggle to get sufficient rewards\n\n## Proposal Content\n\nAdjust subnet reward parameters:\n- Reduce max subnet reward ratio from 50% to 40%\n- Adjust subnet reward curve for smoother distribution\n\n## Parameter Changes\n\nModify [blockinflation](cci:7://file:///Users/liudongqi/go/src/github/hetu-project/hetu-chain/x/blockinflation:0:0-0:0) module parameters:\n- `subnet_reward_ratio_max`: 0.5 → 0.4\n- `subnet_reward_ratio_min`: 0.0 → 0.1\n\n## Expected Effects\n\n- Validator rewards increase ~20%\n- Total subnet rewards slightly decrease but more evenly distributed\n- Network security improved",
  "changes": [
    {
      "subspace": "blockinflation",
      "key": "Params",
      "value": {
        "mint_denom": "ahetu",
        "default_block_emission": "1000000000000000000000",
        "total_supply": "1000000000000000000000000000",
        "enable_block_inflation": true,
        "subnet_reward_ratio_max": "0.4",
        "subnet_reward_ratio_min": "0.1",
        "subnet_moving_alpha": "0.9",
        "subnet_owner_cut": "0.18"
      }
    }
  ],
  "deposit": "10000000000000000000000ahetu"
}
```

**Submission Command:**
```bash
# 1. Create parameter change proposal JSON file
cat > param_change_proposal.json << EOF
{
  "title": "Lower Governance Proposal Deposit Requirement",
  "description": "...",
  "changes": [
    {
      "subspace": "gov",
      "key": "depositparams",
      "value": {
        "min_deposit": [
          {
            "denom": "ahetu",
            "amount": "1000000000000000000000"
          }
        ],
        "max_deposit_period": "172800s"
      }
    }
  ],
  "deposit": "10000000000000000000000ahetu"
}
EOF

# 2. Submit proposal
hetud tx gov submit-legacy-proposal param-change \
  param_change_proposal.json \
  --from=mykey \
  --chain-id=hetu_560000 \
  --gas=auto \
  --gas-adjustment=1.5 \
  --gas-prices=20000000000ahetu \
  --node=http://localhost:26657
```

### 3.3 Register Coin Proposal

**Purpose:** Register native Cosmos tokens as ERC20 tokens for bidirectional conversion.

**Use Cases:**
- Register IBC-cross-chain tokens (e.g., ATOM, OSMO) as ERC20
- Register native chain tokens as ERC20 for DeFi usage
- Support cross-chain assets in EVM ecosystem

**Proposal Draft:**
```json
{
  "title": "Register ATOM Token as ERC20",
  "description": "## Proposal Background\n\nATOM tokens bridged via IBC from Cosmos Hub currently only usable in Cosmos ecosystem. To enable ATOM holders to use ATOM in Hetu Chain's EVM ecosystem (e.g., trading on Uniswap-like DEXs, as DeFi collateral), we need to register ATOM as ERC20 token.\n\n## Proposal Content\n\nRegister IBC ATOM token as ERC20 token, enabling:\n- Cosmos ATOM ↔ ERC20 ATOM bidirectional conversion\n- Display and transfer in MetaMask and other wallets\n- Usage in EVM smart contracts\n\n## Technical Details\n\n**Cosmos Token Information:**\n- Base Denom: ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2\n- Display Denom: ATOM\n- Decimals: 6\n- Symbol: ATOM\n\n**ERC20 Token Information:**\n- Name: Cosmos Hub Atom\n- Symbol: ATOM\n- Decimals: 6\n- Contract will be auto-deployed\n\n## Security\n\n- ERC20 contract uses official template, audited\n- 1:1 conversion ratio, lossless conversion\n- Supports conversion back to Cosmos format anytime\n\n## Impact\n\n- ATOM holders can freely switch between two ecosystems\n- Boost Hetu Chain's DeFi ecosystem activity\n- Enhance interoperability with Cosmos Hub",
  "metadata": [
    {
      "description": "The native staking and governance token of the Cosmos Hub",
      "denom_units": [
        {
          "denom": "ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2",
          "exponent": 0,
          "aliases": ["ibcuatom"]
        },
        {
          "denom": "ATOM",
          "exponent": 6
        }
      ],
      "base": "ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2",
      "display": "ATOM",
      "name": "Cosmos Hub Atom",
      "symbol": "ATOM"
    }
  ],
  "deposit": "10000000000000000000000ahetu"
}
```

**metadata.json File:**
```json
{
  "metadata": [
    {
      "description": "The native staking and governance token of the Cosmos Hub",
      "denom_units": [
        {
          "denom": "ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2",
          "exponent": 0,
          "aliases": ["ibcuatom"]
        },
        {
          "denom": "ATOM",
          "exponent": 6
        }
      ],
      "base": "ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2",
      "display": "ATOM",
      "name": "Cosmos Hub Atom",
      "symbol": "ATOM"
    }
  ]
}
```

**Submission Command:**
```bash
# 1. Create metadata.json file
cat > atom_metadata.json << EOF
{
  "metadata": [
    {
      "description": "The native staking and governance token of the Cosmos Hub",
      "denom_units": [
        {
          "denom": "ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2",
          "exponent": 0,
          "aliases": ["ibcuatom"]
        },
        {
          "denom": "ATOM",
          "exponent": 6
        }
      ],
      "base": "ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2",
      "display": "ATOM",
      "name": "Cosmos Hub Atom",
      "symbol": "ATOM"
    }
  ]
}
EOF

# 2. Submit proposal
hetud tx gov submit-legacy-proposal register-coin \
  atom_metadata.json \
  --title="Register ATOM Token as ERC20" \
  --description="Register IBC ATOM token as ERC20, enabling usage in EVM ecosystem" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey \
  --chain-id=hetu_560000 \
  --gas=auto \
  --gas-adjustment=1.5 \
  --gas-prices=20000000000ahetu \
  --node=http://localhost:26657
```

### 3.4 Register ERC20 Proposal

**Purpose:** Register deployed ERC20 tokens as Cosmos native tokens for bidirectional conversion.

**Use Cases:**
- Register DeFi project's ERC20 tokens as Cosmos Coins
- Support ERC20 tokens in Cosmos ecosystem (IBC transfer, staking, etc.)
- Integrate external ERC20 tokens into Hetu ecosystem

**Proposal Draft:**
```json
{
  "title": "Register USDT as Cosmos Token",
  "description": "## Proposal Background\n\nUSDT is one of the most widely used stablecoins. Multiple projects have deployed USDT ERC20 versions on Hetu Chain (contract address: 0x1234...5678). To enable USDT usage in Cosmos ecosystem (e.g., IBC transfer to other Cosmos chains, usage in Cosmos SDK modules), we need to register this ERC20 USDT as Cosmos native token.\n\n## Proposal Content\n\nRegister ERC20 USDT as Cosmos token, enabling:\n- ERC20 USDT ↔ Cosmos USDT bidirectional conversion\n- Support IBC transfer to other Cosmos chains\n- Usage in Cosmos SDK modules (e.g., governance deposits, staking)\n\n## Technical Details\n\n**ERC20 Token Information:**\n- Contract Address: 0x1234567890123456789012345678901234567890\n- Name: Tether USD\n- Symbol: USDT\n- Decimals: 6\n- Total Supply: 1,000,000,000 USDT\n\n**Cosmos Token Information:**\n- Denom: erc20/0x1234567890123456789012345678901234567890\n- Display: USDT\n- Exponent: 6\n\n## Security Verification\n\n- ✅ Contract audited by CertiK\n- ✅ Contract ownership transferred to multi-sig address\n- ✅ Contract has no mint/burn functions (fixed supply)\n- ✅ Running on mainnet for 6 months with no security incidents\n\n## Impact Analysis\n\n**Benefits:**\n- USDT holders can freely switch between two ecosystems\n- Support USDT cross-chain via IBC\n- Boost Hetu Chain's DeFi ecosystem\n\n**Risks:**\n- Need to ensure ERC20 contract security\n- Need to monitor conversion pool liquidity\n\n## Community Discussion\n\nThis proposal has been discussed on forum for 2 weeks, with over 90% support rate.",
  "erc20_addresses": [
    "0x1234567890123456789012345678901234567890"
  ],
  "deposit": "10000000000000000000000ahetu"
}
```

**Submission Command:**
```bash
# Submit single ERC20 token registration proposal
hetud tx gov submit-legacy-proposal register-erc20 \
  0x1234567890123456789012345678901234567890 \
  --title="Register USDT as Cosmos Token" \
  --description="Register ERC20 USDT as Cosmos token, supporting IBC cross-chain and Cosmos ecosystem usage" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey \
  --chain-id=hetu_560000 \
  --gas=auto \
  --gas-adjustment=1.5 \
  --gas-prices=20000000000ahetu \
  --node=http://localhost:26657

# Submit multiple ERC20 token registration proposal (batch registration)
hetud tx gov submit-legacy-proposal register-erc20 \
  0x1111111111111111111111111111111111111111 \
  0x2222222222222222222222222222222222222222 \
  0x3333333333333333333333333333333333333333 \
  --title="Batch Register Stablecoins as Cosmos Tokens" \
  --description="Register USDT, USDC, DAI three stablecoins as Cosmos tokens" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey \
  --chain-id=hetu_560000 \
  --gas=auto \
  --gas-adjustment=1.5 \
  --gas-prices=20000000000ahetu
```

### 3.5 Toggle Token Conversion Proposal

**Purpose:** Enable or disable token pair conversion functionality.

**Use Cases:**
- Emergency disable conversion when security vulnerabilities discovered
- Re-enable conversion after token upgrade completion
- Pause problematic token pairs
- Gradually enable new token conversion functionality

**Proposal Draft: Disable Conversion**
```json
{
  "title": "Emergency Pause USDT Token Conversion Function",
  "description": "## Emergency Proposal\n\n⚠️ **This is an emergency security proposal** ⚠️\n\n## Issue Description\n\nOn 2025-01-15, security team discovered potential reentrancy attack vulnerability in ERC20 USDT contract (0x1234...5678). Although no actual attack occurred, to protect user assets, we need to immediately pause this token's conversion function.\n\n## Proposal Content\n\nImmediately disable USDT's Cosmos ↔ ERC20 conversion function until security issue resolved.\n\n## Technical Details\n\n- Token Identifier: erc20/0x1234567890123456789012345678901234567890\n- Current Status: Conversion enabled\n- Target Status: Conversion disabled\n\n## Impact Scope\n\n**Affected Functions:**\n- ❌ Cosmos USDT → ERC20 USDT conversion\n- ❌ ERC20 USDT → Cosmos USDT conversion\n\n**Unaffected Functions:**\n- ✅ Cosmos USDT transfers\n- ✅ ERC20 USDT transfers (on-chain)\n- ✅ Other token conversions\n\n## Next Steps\n\n1. Security team will complete vulnerability fix within 48 hours\n2. New proposal to re-enable conversion will be submitted after fix\n3. All locked funds will be normally convertible after re-enablement\n\n## User Fund Safety\n\n- All user funds are safe\n- Already converted tokens unaffected\n- Normal holding and transfers possible during disablement\n\n## Voting Recommendation\n\nGiven security risk, recommend all validators vote YES to quickly pass this proposal.",
  "token": "erc20/0x1234567890123456789012345678901234567890",
  "deposit": "10000000000000000000000ahetu"
}
```

**Proposal Draft: Enable Conversion**
```json
{
  "title": "Re-enable USDT Token Conversion Function",
  "description": "## Proposal Background\n\nIn proposal #42, we paused USDT token conversion function to fix security vulnerability. Now security issue resolved, we can re-enable conversion function.\n\n## Security Fix Summary\n\n**Completed Work:**\n1. ✅ Fixed reentrancy attack vulnerability\n2. ✅ Re-audited by CertiK\n3. ✅ Ran on testnet for 7 days without issues\n4. ✅ Deployed new security monitoring system\n\n**Audit Report:**\n- Audit Institution: CertiK\n- Audit Date: 2025-01-20\n- Audit Result: Passed, no high or medium risk vulnerabilities\n- Report Link: https://certik.com/reports/hetu-usdt-v2\n\n## Proposal Content\n\nRe-enable USDT's Cosmos ↔ ERC20 conversion function.\n\n## Technical Details\n\n- Token Identifier: erc20/0x1234567890123456789012345678901234567890\n- Current Status: Conversion disabled\n- Target Status: Conversion enabled\n- New Contract Address: 0x9876543210987654321098765432109876543210\n\n## Test Results\n\nComprehensive testing on testnet:\n- ✅ 1000 conversion tests, 100% success rate\n- ✅ Stress test: 100 concurrent conversions no issues\n- ✅ Boundary tests: min/max amount conversions normal\n- ✅ Security tests: reentrancy attack protection effective\n\n## User Notification\n\nAfter proposal passes, we will:\n1. Publish announcement on official website\n2. Notify all users on Discord/Telegram\n3. Update documentation and tutorials\n\n## Risk Assessment\n\n- Technical Risk: Low (passed audit and testing)\n- Market Risk: Low (users have been waiting)\n- Operational Risk: Low (complete monitoring available)",
  "token": "erc20/0x1234567890123456789012345678901234567890",
  "deposit": "10000000000000000000000ahetu"
}
```

**Submission Command:**
```bash
# Disable token conversion
hetud tx gov submit-legacy-proposal toggle-token-conversion \
  erc20/0x1234567890123456789012345678901234567890 \
  --title="Emergency Pause USDT Token Conversion Function" \
  --description="Security vulnerability discovered, pause USDT conversion function" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey \
  --chain-id=hetu_560000 \
  --gas=auto \
  --gas-adjustment=1.5 \
  --gas-prices=20000000000ahetu

# Can also use Cosmos denom
hetud tx gov submit-legacy-proposal toggle-token-conversion \
  ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2 \
  --title="Re-enable ATOM Token Conversion Function" \
  --description="Security upgrade completed, re-enable ATOM conversion" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey \
  --chain-id=hetu_560000 \
  --gas=auto \
  --gas-adjustment=1.5 \
  --gas-prices=20000000000ahetu
```

## 4. Detailed List of Parameters Modifiable via Proposals

### 4.1 BlockInflation Module Parameters (Subnet Inflation Rewards)

**Module Name:** `blockinflation`

| Parameter | Type | Default | Description | Range |
|-----------|------|---------|-------------|-------|
| **enable_block_inflation** | bool | `true` | Enable block inflation | true/false |
| **mint_denom** | string | `"ahetu"` | Denom minted | valid denom |
| **total_supply** | int | `21 000 000 000 000 000 000 000 000` | Max total supply (21 M HETU) | > 0 |
| **default_block_emission** | int | `1 000 000 000 000 000 000` | Block reward (1 HETU/block) | > 0 |
| **subnet_reward_base** | decimal | `0.1` | Base subnet reward ratio | 0–1 |
| **subnet_reward_k** | decimal | `0.1` | Growth coefficient | ≥ 0 |
| **subnet_reward_max_ratio** | decimal | `0.9` | Max subnet reward ratio | 0–1 |
| **subnet_moving_alpha** | decimal | `0.000 003` | Price-MA coefficient | 0–1 |
| **subnet_owner_cut** | decimal | `0.18` | Owner fee (18 %) | 0–1 |

---

**Proposal Example:**
```json
{
  "title": "Adjust Subnet Reward Parameters",
  "description": "Reduce max subnet reward ratio from 90% to 40%, increase validator rewards",
  "changes": [{
    "subspace": "blockinflation",
    "key": "Params",
    "value": {
      "enable_block_inflation": true,
      "mint_denom": "ahetu",
      "total_supply": "21000000000000000000000000",
      "default_block_emission": "1000000000000000000",
      "subnet_reward_base": "0.10",
      "subnet_reward_k": "0.10",
      "subnet_reward_max_ratio": "0.40",
      "subnet_moving_alpha": "0.000003",
      "subnet_owner_cut": "0.18"
    }
  }],
  "deposit": "10000000000000000000000ahetu"
}
```

---

### 4.2 Inflation Module Parameters (Traditional Inflation)

**Module Name:** `inflation`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| **mint_denom** | string | `"ahetu"` | Denom minted |
| **enable_inflation** | bool | `true` | Enable legacy inflation |
| **exponential_calculation** | — | — | Exponential params |
| &nbsp;&nbsp;└─ **a** | decimal | `300 000 000` | Initial value |
| &nbsp;&nbsp;└─ **r** | decimal | `0.5` | Decay factor (50 %) |
| &nbsp;&nbsp;└─ **c** | decimal | `9 375 000` | Long-term value |
| **bonding_target** | decimal | `0.66` | Target bonded ratio (66 %) |
| **max_variance** | decimal | `0` | Max variance |
| **inflation_distribution** | — | — | Distribution ratios |
| &nbsp;&nbsp;└─ **staking_rewards** | decimal | `0.533 333 334` | Staking rewards (53.3 %) |
| &nbsp;&nbsp;└─ **usage_incentives** | decimal | `0.333 333 333` | Usage incentives (33.3 %) |
| &nbsp;&nbsp;└─ **community_pool** | decimal | `0.133 333 333` | Community pool (13.3 %) |

---

**Proposal Example:**
```json
{
  "title": "Adjust Inflation Distribution Ratio",
  "description": "Increase staking reward ratio, reduce usage incentives",
  "changes": [{
    "subspace": "inflation",
    "key": "Params",
    "value": {
      "mint_denom": "ahetu",
      "enable_inflation": true,
      "exponential_calculation": {
        "a": "300000000",
        "r": "0.50",
        "c": "9375000",
        "bonding_target": "0.66",
        "max_variance": "0.0"
      },
      "inflation_distribution": {
        "staking_rewards": "0.6",
        "usage_incentives": "0.25",
        "community_pool": "0.15"
      }
    }
  }],
  "deposit": "10000000000000000000000ahetu"
}
```

---

### 4.3 EVM Module Parameters

**Module Name:** `evm`


| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| **evm_denom** | string | `"ahetu"` | EVM fee denom |
| **enable_create** | bool | `true` | Allow contract creation |
| **enable_call** | bool | `true` | Allow contract calls |
| **allow_unprotected_txs** | bool | `false` | Allow unprotected txs |
| **extra_eips** | []int64 | `[]` | Extra enabled EIPs |
| **chain_config** | ChainConfig | `…` | Fork heights & rules |

---

**Available Extra EIPs:** 1344, 1884, 2200, 2929, 3198, 3529

**Proposal Example:**
```json
{
  "title": "Enable Additional EIP Features",
  "description": "Enable EIP-3529 to optimize Gas refund mechanism",
  "changes": [{
    "subspace": "evm",
    "key": "Params",
    "value": {
      "evm_denom": "ahetu",
      "enable_create": true,
      "enable_call": true,
      "allow_unprotected_txs": false,
      "extra_eips": [3529],
      "chain_config": {
        "homestead_block": "0",
        "dao_fork_block": "0",
        "eip150_block": "0",
        "eip155_block": "0",
        "eip158_block": "0",
        "byzantium_block": "0",
        "constantinople_block": "0",
        "petersburg_block": "0",
        "istanbul_block": "0",
        "muir_glacier_block": "0",
        "berlin_block": "0",
        "london_block": "0",
        "arrow_glacier_block": "0",
        "gray_glacier_block": "0",
        "merge_netsplit_block": "0",
        "shanghai_block": "0",
        "cancun_block": "0"
      }
    }
  }],
  "deposit": "10000000000000000000000ahetu"
}
```

---

### 4.4 FeeMarket Module Parameters (EIP-1559 Gas Fees)

**Module Name:** `feemarket`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| **no_base_fee** | bool | `false` | Disable base fee |
| **base_fee_change_denominator** | uint32 | `8` | Base-fee change denominator |
| **elasticity_multiplier** | uint32 | `2` | Elasticity multiplier |
| **base_fee** | int | `1 000 000 000` | Initial base fee (1 Gwei) |
| **enable_height** | int64 | `0` | Activation height |
| **min_gas_price** | decimal | `0` | Minimum gas price |
| **min_gas_multiplier** | decimal | `0.5` | Min-gas multiplier (50 %) |

---

**Proposal Example:**
```json
{
  "title": "Adjust Gas Fee Parameters",
  "description": "Increase minimum Gas price to prevent spam transactions",
  "changes": [{
    "subspace": "feemarket",
    "key": "Params",
    "value": {
      "no_base_fee": false,
      "base_fee_change_denominator": 8,
      "elasticity_multiplier": 2,
      "base_fee": "1000000000",
      "enable_height": "0",
      "min_gas_price": "20000000000",
      "min_gas_multiplier": "0.5"
    }
  }],
  "deposit": "10000000000000000000000ahetu"
}
```

---

### 4.5 ERC20 Module Parameters

**Module Name:** `erc20`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| **enable_erc20** | bool | `true` | Enable ERC-20 conversion |
| **enable_evm_hook** | bool | `true` | Enable EVM hook |

---

**Proposal Example:**
```json
{
  "title": "Temporarily Disable ERC20 Conversion",
  "description": "Security vulnerability discovered, temporarily disable all ERC20 conversion functions",
  "changes": [{
    "subspace": "erc20",
    "key": "Params",
    "value": {
      "enable_erc20": false,
      "enable_evm_hook": false
    }
  }],
  "deposit": "10000000000000000000000ahetu"
}
```

---

### 4.6 Gov Module Parameters (Governance)

**Module Name:** `gov`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| **depositparams** | — | — | Deposit params |
| &nbsp;&nbsp;└─ **min_deposit** | coins | `10 000 HETU` | Minimum deposit |
| &nbsp;&nbsp;└─ **max_deposit_period** | duration | `172 800 s` (2 days) | Max deposit period |
| **votingparams** | — | — | Voting params |
| &nbsp;&nbsp;└─ **voting_period** | duration | `259 200 s` (3 days) | Voting period |
| **tallyparams** | — | — | Tally params |
| &nbsp;&nbsp;└─ **quorum** | decimal | `0.334` | Quorum (33.4 %) |
| &nbsp;&nbsp;└─ **threshold** | decimal | `0.5` | Pass threshold (50 %) |
| &nbsp;&nbsp;└─ **veto_threshold** | decimal | `0.334` | Veto threshold (33.4 %) |

---

**Proposal Example:**
```json
{
  "title": "Lower Governance Deposit Requirement",
  "description": "Reduce minimum deposit from 10,000 to 1,000 HETU",
  "changes": [{
    "subspace": "gov",
    "key": "depositparams",
    "value": {
      "min_deposit": [{"denom": "ahetu", "amount": "1000000000000000000000"}],
      "max_deposit_period": "172800s"
    }
  }],
  "deposit": "10000000000000000000000ahetu"
}
```

---

### 4.7 Staking Module Parameters

**Module Name:** `staking`


### Staking Module

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| **unbonding_time** | duration | `1 814 400 s` (21 days) | Unbonding duration |
| **max_validators** | uint32 | `100` | Max validators |
| **max_entries** | uint32 | `7` | Max unbond/redelegation entries |
| **historical_entries** | uint32 | `10 000` | Historical entries kept |
| **bond_denom** | string | `"ahetu"` | Bonding denom |
| **min_commission_rate** | decimal | `0` | Minimum commission |

---

*Parameters related to staking, delegation, and unbonding.*

---

### 4.8 Slashing Module Parameters

**Module Name:** `slashing`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| **signed_blocks_window** | int64 | `10 000` | Signing window |
| **min_signed_per_window** | decimal | `0.5` | Min sign ratio |
| **downtime_jail_duration** | duration | `600 s` (10 min) | Jail duration for downtime |
| **slash_fraction_double_sign** | decimal | `0.05` | Double-sign slash (5 %) |
| **slash_fraction_downtime** | decimal | `0.000 1` | Downtime slash (0.01 %) |

---

*Parameters related to validator slashing and downtime penalties.*

---

### 4.9 Distribution Module Parameters

**Module Name:** `distribution`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| **community_tax** | decimal | `0.02` | Community tax (2 %) |
| **base_proposer_reward** | decimal | `0.01` | Base proposer reward (1 %) |
| **bonus_proposer_reward** | decimal | `0.04` | Bonus proposer reward (4 %) |
| **withdraw_addr_enabled** | bool | `true` | Allow custom withdraw address |

*Parameters related to reward distribution and community pool.*

---

## 5. Special Introduction: Software Upgrade Proposal

### 5.1 Upgrade Proposal Overview

Software upgrade proposals coordinate the entire network to perform software upgrades at specific block heights, ensuring all validators upgrade synchronously and avoiding forks.

### 5.2 Upgrade Proposal Structure

```json
{
  "title": "Hetu Chain v2.0.0 Mainnet Upgrade",
  "description": "Detailed upgrade description...",
  "plan": {
    "name": "v2.0.0",
    "height": "5000000",
    "info": "Upgrade information JSON or URL"
  },
  "deposit": "10000000000000000000000ahetu"
}
```

### 5.3 Complete Upgrade Proposal Example

```json
{
  "title": "Hetu Chain v2.0.0 Mainnet Upgrade",
  "description": "## Upgrade Overview\n\nThis upgrade upgrades Hetu Chain from v1.5.0 to v2.0.0\n\n## New Features\n\n1. **Cross-Subnet Communication Protocol**\n   - Support direct communication between subnets\n   - Implement cross-subnet asset transfers\n\n2. **Optimized Yuma Consensus**\n   - Epoch calculation speed improved by 50%\n   - Support dynamic weight adjustment\n\n3. **Enhanced Governance Functions**\n   - Support multi-option voting\n   - Implement delegated voting\n\n## Performance Optimization\n\n- Block processing speed improved by 30%\n- Memory usage reduced by 20%\n- Database query optimization\n\n## Bug Fixes\n\n- Fix #123: State inconsistency under high concurrency\n- Fix #456: AMM pool price calculation precision issue\n- Fix #789: Occasional event listening loss\n\n## Upgrade Plan\n\n**Upgrade Height**: 5,000,000\n**Estimated Time**: 2025-02-15 12:00 UTC\n**Upgrade Name**: v2.0.0\n\n## Validator Operation Guide\n\n### Pre-upgrade Preparation\n\n1. Backup data\n```bash\nhetud export > backup_state.json\ncp -r ~/.hetud/data ~/.hetud/data_backup\n```\n\n2. Download new version\n```bash\nwget https://github.com/hetu-project/hetu/releases/download/v2.0.0/hetud-v2.0.0-linux-amd64\nchmod +x hetud-v2.0.0-linux-amd64\n```\n\n### Upgrade Steps\n\n1. Chain will automatically stop at height 5,000,000\n2. Replace binary file\n```bash\nsudo systemctl stop hetud\nsudo cp hetud-v2.0.0-linux-amd64 /usr/local/bin/hetud\n```\n\n3. Start new version\n```bash\nsudo systemctl start hetud\n```\n\n4. Verify upgrade success\n```bash\nhetud version\n# Should output: v2.0.0\n```\n\n### Rollback Plan\n\nIf upgrade fails:\n```bash\nsudo systemctl stop hetud\nsudo cp hetud-v1.5.0-backup /usr/local/bin/hetud\nsudo systemctl start hetud\n```\n\n## Testnet Verification\n\n- Testnet successfully upgraded (height 4,500,000)\n- Ran for 7 days without issues\n- All functional tests passed\n\n## Risk Assessment\n\n- **Technical Risk**: Low (already verified on testnet)\n- **Compatibility Risk**: Low (backward compatible)\n- **Rollback Risk**: Low (complete rollback plan available)\n\n## Community Discussion\n\n- Forum discussion: https://forum.hetu.io/proposal-42\n- Discord discussion: #governance\n- Support rate: 95%",
  "plan": {
    "name": "v2.0.0",
    "height": "5000000",
    "info": "{\"binaries\":{\"linux/amd64\":\"https://github.com/hetu-project/hetu/releases/download/v2.0.0/hetud-v2.0.0-linux-amd64\",\"linux/arm64\":\"https://github.com/hetu-project/hetu/releases/download/v2.0.0/hetud-v2.0.0-linux-arm64\",\"darwin/amd64\":\"https://github.com/hetu-project/hetu/releases/download/v2.0.0/hetud-v2.0.0-darwin-amd64\",\"darwin/arm64\":\"https://github.com/hetu-project/hetu/releases/download/v2.0.0/hetud-v2.0.0-darwin-arm64\"}}"
  },
  "deposit": "10000000000000000000000ahetu"
}
```

### 5.4 Submit Upgrade Proposal Commands

```bash
# Method 1: Using JSON file
cat > upgrade_proposal.json << EOF
{
  "name": "v2.0.0",
  "height": "5000000",
  "info": "{\"binaries\":{\"linux/amd64\":\"https://...\"}}"
}
EOF

hetud tx gov submit-legacy-proposal software-upgrade v2.0.0 \
  --upgrade-height=5000000 \
  --upgrade-info='{"binaries":{"linux/amd64":"https://..."}}' \
  --title="Hetu Chain v2.0.0 Mainnet Upgrade" \
  --description="$(cat upgrade_description.md)" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey \
  --chain-id=hetu_560000 \
  --gas=auto

# Method 2: Direct command line
hetud tx gov submit-legacy-proposal software-upgrade v2.0.0 \
  --upgrade-height=5000000 \
  --title="Hetu Chain v2.0.0 Mainnet Upgrade" \
  --description="Upgrade to v2.0.0 version" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey \
  --chain-id=hetu_560000
```

### 5.5 Cancel Upgrade Proposal

If issues discovered requiring upgrade cancellation:

```bash
hetud tx gov submit-legacy-proposal cancel-software-upgrade \
  --title="Cancel v2.0.0 Upgrade" \
  --description="Critical bug discovered, cancel this upgrade" \
  --deposit="10000000000000000000000ahetu" \
  --from=mykey \
  --chain-id=hetu_560000
```

### 5.6 Query Upgrade Plan

```bash
# View current upgrade plan
hetud query upgrade plan

# View applied upgrades
hetud query upgrade applied v2.0.0

# View module versions
hetud query upgrade module_versions
```

### 5.7 Upgrade Process Timeline

- **T-14 days**: Submit upgrade proposal
- **T-12 days**: Deposit period ends, voting period begins
- **T-9 days**: Voting period ends, proposal passes
- **T-0 days**: Reach upgrade height 5,000,000
  - Chain automatically stops
  - Validators replace binary files
  - Validators restart nodes
  - When >67% validators upgraded, chain resumes operation

### 5.8 Upgrade Notes

1. **Data Backup**: Always backup complete data before upgrade
2. **Test Verification**: Verify upgrade process on testnet first
3. **Monitoring Alerts**: Set upgrade height reminders
4. **Rollback Preparation**: Keep old version binary files
5. **Community Communication**: Notify all validators and users in advance
6. **Documentation Preparation**: Provide detailed upgrade documentation
7. **Emergency Plan**: Prepare emergency plan for upgrade failure

---

*(The following code analysis section can be ignored)*

Based on detailed code analysis, this project uses Cosmos SDK's gov module, supporting the following proposal types:

### 5.9 Cosmos SDK Standard Proposal Types

**1. Parameter Change Proposal**
- Route: `params`
- Handler: `params.NewParamChangeProposalHandler`
- Purpose: Modify on-chain module parameter configurations
- Implementation: Cosmos SDK standard module

**2. Text Proposal**
- Route: `gov`
- Handler: `govv1beta1.ProposalHandler`
- Purpose: Pure text proposals for community discussion and voting, no on-chain execution
- Implementation: Cosmos SDK gov module standard proposal

**3. Software Upgrade Proposal**
- Module: `upgrade`
- Purpose: Coordinate chain software upgrades
- Implementation: Cosmos SDK upgrade module

**4. Community Pool Spend Proposal**
- Module: `distribution`
- Purpose: Allocate funds from community pool
- Implementation: Cosmos SDK distribution module

### 5.10 ERC20 Module Custom Proposal Types

The `x/erc20` module implements three custom proposal types:

**1. RegisterCoinProposal**
- Route: `erc20`
- Proposal Type: `RegisterCoin`
- Purpose: Register native Cosmos Coin as ERC20 token pair
- Functions:
  - Deploy corresponding ERC20 contract for existing Cosmos coin
  - Create token pair mapping relationship
  - Support batch registration of multiple coin metadata
- CLI Command: `hetud tx gov submit-legacy-proposal register-coin METADATA_FILE`

**2. RegisterERC20Proposal**
- Route: `erc20`
- Proposal Type: `RegisterERC20`
- Purpose: Register existing ERC20 token as Cosmos Coin
- Functions:
  - Create corresponding Cosmos coin metadata for existing ERC20 contract
  - Create token pair mapping relationship
  - Support batch registration of multiple ERC20 addresses
- CLI Command: `hetud tx gov submit-legacy-proposal register-erc20 ERC20_ADDRESS...`

**3. ToggleTokenConversionProposal**
- Route: `erc20`
- Proposal Type: `ToggleTokenConversion`
- Purpose: Enable or disable specific token pair conversion function
- Functions:
  - Toggle token pair `enabled` status
  - Control bidirectional conversion between Cosmos Coin and ERC20
- CLI Command: `hetud tx gov submit-legacy-proposal toggle-token-conversion TOKEN`

### 5.11 New Gov Module Message Types (MsgUpdateParams)

Besides traditional v1beta1 proposals, the project also supports new gov v1's `MsgUpdateParams` messages:

**1. Inflation Module Parameter Update**
- Message Type: `MsgUpdateParams`
- Permission: Only gov module account can execute
- Purpose: Update inflation module parameters via governance
- Implementation: `/x/inflation/types/tx.pb.go`

**Proposal Registration Mechanism:**
```go
govRouter := govv1beta1.NewRouter()
govRouter.AddRoute(govtypes.RouterKey, govv1beta1.ProposalHandler).
    AddRoute(paramproposal.RouterKey, params.NewParamChangeProposalHandler(app.ParamsKeeper)).
    AddRoute(erc20types.RouterKey, erc20.NewErc20ProposalHandler(&app.Erc20Keeper))
```

All proposal types are registered via `govRouter`, each with:
- `RouterKey`: Route key for identifying proposal type
- `ProposalHandler`: Handler function executing proposal logic
- `Content`: Proposal content structure implementing `govv1beta1.Content` interface

**Summary:**

Added three custom proposals for the ERC20 module to manage bidirectional mapping and conversion between Cosmos native tokens and ERC20 tokens. These proposals enable:

1. Bridging Cosmos ecosystem tokens to EVM environment
2. Introducing ERC20 tokens to Cosmos ecosystem
3. Flexible control of token conversion function switch

All proposals follow Cosmos SDK's standard governance process, requiring submission, voting, execution, etc.