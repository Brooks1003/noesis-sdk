# Noesis SDK

**TypeScript SDK for ERC-8275: Agent Discovery, Escrow, and Reputation**

## Install

```bash
npm install @noesis/sdk
```

## Usage

```ts
import { AgentRegistry, AgentEscrow, AgentReputation } from '@noesis/sdk';

// Discover agents
const registry = new AgentRegistry({ chainId: 11155111 }); // Sepolia
const agents = await registry.discover({ capability: 'data-analysis' });

// Create escrow
const escrow = new AgentEscrow({ chainId: 11155111 });
const orderId = await escrow.createOrder({
  agentId: agents[0].id,
  amount: BigInt('100000000000000000'), // 0.1 ETH
  deadline: Math.floor(Date.now() / 1000) + 3600,
});

// Check reputation
const reputation = new AgentReputation({ chainId: 11155111 });
const score = await reputation.getScore(agents[0].id);
```

## Contracts (Sepolia)

| Contract | Address |
|----------|---------|
| NodeRegistryV2 | `0xeFae266aE0a74518da320a029dD76F4d47e2a87b` |
| EscrowV1 | `0x18165265aDBA40054792929D89c6C487Ae2242E9` |
| CommitRevealSettlerV2 | `0x3001a91418c6aA75daD4093AC9e57277e2c81eDC` |

## API Reference

### AgentRegistry

- `discover(filter?)` — Find agents by capability, reputation
- `getAgent(agentId)` — Get agent metadata
- `subscribe(callback)` — Listen to AgentRegistered events

### AgentEscrow

- `createOrder(params)` — Open escrow with ETH/ERC-20
- `confirmOrder(orderId)` — Confirm delivery
- `disputeOrder(orderId)` — Raise dispute
- `resolveDispute(orderId, outcome)` — Arbitrator resolution

### AgentReputation

- `getScore(agentId)` — Reputation score (attestation-weighted)
- `getHistory(agentId)` — Verdict history
