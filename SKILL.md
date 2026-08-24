---
name: fuel-connectors
description: >-
  Reference for integrating Fuel wallet connectors (@fuels/connectors,
  @fuels/react) into any dApp — vanilla JS and React usage, the full React
  hooks reference, FuelProvider configuration, the FuelConnector base
  interface, every connector type (Fuel Wallet, Fuelet, Burner, WalletConnect /
  EVM, Solana, BakoSafe multi-sig), BakoSafe vault flows, query keys / caching,
  and common patterns. Use whenever adding wallet connection, message/tx
  signing, network switching, or multi-sig to a Fuel application.
license: MIT
---
# Fuel Wallet Connectors Skills

Comprehensive reference for AI agents working with Fuel Wallet Connectors (`@fuels/connectors`, `@fuels/react`) and BakoSafe multi-sig integration.

**Versions referenced:** @fuels/connectors 0.43.2, @fuels/react 0.43.2, bakosafe 0.1.10

---

## Table of Contents

1. [Overview](#1-overview)
2. [Available Connectors](#2-available-connectors)
3. [Vanilla JavaScript Usage](#3-vanilla-javascript-usage)
4. [React Integration](#4-react-integration)
5. [React Hooks Reference](#5-react-hooks-reference)
6. [FuelProvider Configuration](#6-fuelprovider-configuration)
7. [FuelConnector Base Interface](#7-fuelconnector-base-interface)
8. [Connector Configurations](#8-connector-configurations)
9. [BakoSafe Multi-Sig Integration](#9-bakosafe-multi-sig-integration)
10. [Query Keys and Caching](#10-query-keys-and-caching)
11. [Common Patterns](#11-common-patterns)

---

## 1. Overview

Fuel's wallet connection stack has three layers:

| Package | Purpose |
|---|---|
| `fuels` | Core SDK — `Fuel` class manages connector lifecycle |
| `@fuels/connectors` | Concrete wallet connector implementations |
| `@fuels/react` | React hooks and `FuelProvider` component |

Additional dependency: `@tanstack/react-query` is required for React hooks.

```bash
npm install fuels @fuels/connectors @fuels/react @tanstack/react-query
```

---

## 2. Available Connectors

| Connector | Class | `external` | Description |
|---|---|---|---|
| Fuel Wallet | `FuelWalletConnector` | `false` | Official Fuel browser extension wallet |
| Fuel Wallet (Dev) | `FuelWalletDevelopmentConnector` | `false` | Development build of Fuel Wallet |
| Fuelet | `FueletWalletConnector` | `false` | Fuelet mobile/browser wallet |
| Burner Wallet | `BurnerWalletConnector` | `false` | Ephemeral in-memory wallet (for dev/testing) |
| WalletConnect | `WalletConnectConnector` | `true` | WalletConnect v2 protocol (EVM wallets) |
| Solana | `SolanaConnector` | `true` | Cross-chain Solana wallet support |
| Bako Safe | `BakoSafeConnector` | `true` | Multi-signature safe wallet |

**`external` flag:** `true` means the wallet is not a native Fuel wallet. External connectors use predicates or bridges to interact with Fuel.

---

## 3. Vanilla JavaScript Usage

### Using defaultConnectors (Recommended)

```typescript
import { Fuel } from 'fuels';
import { defaultConnectors } from '@fuels/connectors';

const fuel = new Fuel({
  connectors: defaultConnectors({
    devMode: true,                    // Include BurnerWallet + DevWallet
    wcProjectId: 'your-wc-project-id', // Required for WalletConnect
    chainId: 0,                       // Target Fuel chain ID
    fuelProvider: provider,           // Custom Provider instance or Promise<Provider>
  }),
});
```

### defaultConnectors Configuration

```typescript
type DefaultConnectors = {
  devMode?: boolean;                           // Enable dev connectors (Burner + Dev Wallet)
  wcProjectId?: string;                        // WalletConnect project ID (from cloud.walletconnect.com)
  burnerWalletConfig?: BurnerWalletConfig;     // Burner wallet options
  ethWagmiConfig?: WagmiConfig;                // Wagmi config for EVM wallets
  ethSkipAutoReconnect?: boolean;              // Skip WalletConnect auto-reconnect
  solanaConfig?: SolanaProviderType;           // Solana wallet config
  chainId?: number;                            // Target Fuel chain ID
  fuelProvider?: Provider | Promise<Provider>; // Custom Fuel provider
};
```

### Using Individual Connectors

```typescript
import { Fuel } from 'fuels';
import {
  FuelWalletConnector,
  BurnerWalletConnector,
  WalletConnectConnector,
  FueletWalletConnector,
  SolanaConnector,
  BakoSafeConnector,
} from '@fuels/connectors';

const fuel = new Fuel({
  connectors: [
    new FuelWalletConnector(),
    new FueletWalletConnector(),
    new BurnerWalletConnector({ fuelProvider: provider }),
    new WalletConnectConnector({ projectId: 'your-wc-id' }),
  ],
});
```

### Connection Flow

```typescript
// 1. List available connectors
const connectors = await fuel.connectors();
// Returns FuelConnector[] — each with name, installed, connected, external, metadata

// 2. Select a connector
await fuel.selectConnector('Fuel Wallet');

// 3. Connect
const connected: boolean = await fuel.connect();

// 4. Get accounts
const accounts: string[] = await fuel.accounts();
const current: string | null = await fuel.currentAccount();

// 5. Get wallet instance for an account
const wallet = await fuel.getWallet(currentAccount);

// 6. Use wallet for transactions
const balance = await wallet.getBalance(assetId);
const tx = await wallet.transfer(to, amount, assetId);
```

### Signing Messages

```typescript
const signature: string = await fuel.signMessage(accountAddress, 'Hello Fuel');
```

### Network Operations

```typescript
const network = await fuel.currentNetwork();     // { url, chainId }
const networks = await fuel.networks();           // Network[]
await fuel.selectNetwork({ url, chainId });
await fuel.addNetwork('https://testnet.fuel.network/v1/graphql');
```

### ABI Management

```typescript
await fuel.addAbi(contractId, jsonAbi);
const abi = await fuel.getAbi(contractId);
const hasAbi: boolean = await fuel.hasAbi(contractId);
```

### Asset Management

```typescript
const assets = await fuel.assets();
await fuel.addAsset({ name, symbol, icon, networks: [...] });
await fuel.addAssets([asset1, asset2]);
```

---

## 4. React Integration

### App Setup

```tsx
import { defaultConnectors } from '@fuels/connectors';
import { FuelProvider } from '@fuels/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <FuelProvider
        fuelConfig={{
          connectors: defaultConnectors({ devMode: true }),
        }}
        networks={[
          { url: 'https://testnet.fuel.network/v1/graphql', chainId: 0 },
        ]}
        theme="dark"
        ui={true}
      >
        <YourApp />
      </FuelProvider>
    </QueryClientProvider>
  );
}
```

**Key requirements:**
- `QueryClientProvider` must wrap `FuelProvider`
- `@tanstack/react-query` v5 is required
- `FuelProvider` manages all connector state internally

---

## 5. React Hooks Reference

### Connection Hooks

```typescript
import {
  useConnectors,
  useConnect,
  useDisconnect,
  useIsConnected,
  useCurrentConnector,
} from '@fuels/react';

// List available connectors
const { connectors } = useConnectors();
// Returns: FuelConnector[] with name, installed, connected, external, metadata

// Connect to a wallet
const { connect, isPending, error } = useConnect();
connect('Fuel Wallet');
// Or: connect() to use built-in UI modal (if ui={true} on FuelProvider)

// Disconnect
const { disconnect } = useDisconnect();
disconnect();

// Check connection status
const { isConnected } = useIsConnected();

// Get current active connector
const { currentConnector } = useCurrentConnector();
```

### Account Hooks

```typescript
import { useAccount, useAccounts, useWallet } from '@fuels/react';

// Current connected account address
const { account } = useAccount();
// Returns: string | null (B256 address)

// All accounts from current connector
const { accounts } = useAccounts();
// Returns: string[] (array of B256 addresses)

// Get a WalletLocked instance for an account
const { wallet } = useWallet({ account: accountAddress });
// Returns: WalletLocked | null
// Note: WalletLocked — cannot sign directly, but transactions
// are routed through the connector which handles signing
```

### Balance and Asset Hooks

```typescript
import { useBalance, useAssets } from '@fuels/react';

// Get balance for a specific asset
const { balance, isFetching, isError } = useBalance({
  address: accountAddress,        // B256 address string
  assetId: '0x0000...0000',      // Asset ID (base asset or token)
});
// Returns: BN | null

// Get all assets
const { assets } = useAssets();
```

### Network Hooks

```typescript
import {
  useNetwork,
  useNetworks,
  useSelectNetwork,
  useChainId,
  useIsSupportedNetwork,
} from '@fuels/react';

// Current network
const { network } = useNetwork();
// Returns: { url: string, chainId: number } | null

// All available networks
const { networks } = useNetworks();

// Switch network
const { selectNetwork } = useSelectNetwork();
selectNetwork({ url: 'https://mainnet.fuel.network/v1/graphql', chainId: 0 });

// Current chain ID
const { chainId } = useChainId();

// Check if connected network is supported
const { isSupportedNetwork } = useIsSupportedNetwork();
```

### Transaction Hooks

```typescript
import {
  useSendTransaction,
  useTransaction,
  useTransactionResult,
  useSignTransaction,
} from '@fuels/react';

// Send a transaction
const { sendTransaction, sendTransactionAsync, isPending, error } = useSendTransaction();
// sendTransaction(transactionRequest) — fire and forget
// sendTransactionAsync(transactionRequest) — returns Promise<TransactionResponse>

// Get transaction by ID
const { transaction } = useTransaction({ txId: '0x...' });

// Get transaction result (with receipts and decoded data)
const { transactionResult } = useTransactionResult({ txId: '0x...' });

// Sign a transaction without sending
const { signTransaction, signTransactionAsync } = useSignTransaction();
```

### Provider and Chain Hooks

```typescript
import { useProvider, useChain, useNodeInfo, useFuel } from '@fuels/react';

// Get current Provider instance
const { provider } = useProvider();
// Returns: Provider | null

// Get chain information
const { chain } = useChain();
// Returns: ChainInfo | null

// Get node information
const { nodeInfo } = useNodeInfo();
// Returns: NodeInfo | null

// Access the underlying Fuel instance
const { fuel } = useFuel();
// Returns: Fuel instance with full connector management API
```

### Contract Read Hook

```typescript
import { useContractRead } from '@fuels/react';

// Read from a contract (no wallet needed)
const { data, isLoading, error } = useContractRead({
  contract: contractInstance,     // Contract instance
  // OR: { address: string, abi: JsonAbi, provider: Provider }
  functionName: 'get_count',
  args: [],                       // Function arguments
});
```

### UI Hooks

```typescript
import { useConnectUI } from '@fuels/react';

// Access connection UI context (when ui={true})
const { connect, isConnecting, theme, cancel } = useConnectUI();
// connect() — opens the connector selection modal
// cancel() — closes the modal
```

### Utility Hooks

```typescript
import { useAddAssets, useAddNetwork } from '@fuels/react';

// Add assets to wallet
const { addAssets } = useAddAssets();
addAssets([{ name: 'MyToken', symbol: 'MTK', icon: 'url', networks: [...] }]);

// Add network (deprecated — use useSelectNetwork)
const { addNetwork } = useAddNetwork();
```

---

## 6. FuelProvider Configuration

```typescript
interface FuelProviderProps {
  // Enable built-in wallet connection UI modal
  ui?: boolean;                    // Default: true

  // UI configuration
  uiConfig?: {
    suggestBridge?: boolean;       // Show bridge suggestion for non-Fuel wallets
  };

  // Fuel SDK configuration
  fuelConfig: {
    connectors: FuelConnector[];   // Array of wallet connectors
  };

  // Supported networks
  networks?: Array<{
    url: string;                   // Node GraphQL URL
    chainId: number;               // Fuel chain ID
    bridgeURL?: string;            // Optional bridge URL
  }>;

  // Theme
  theme?: 'dark' | 'light';

  children?: ReactNode;
}
```

---

## 7. FuelConnector Base Interface

All connectors implement this interface:

```typescript
abstract class FuelConnector extends EventEmitter {
  // Properties
  name: string;                    // Connector identifier (e.g., "Fuel Wallet")
  connected: boolean;              // Currently connected
  installed: boolean;              // Extension/app is installed
  external: boolean;               // Non-native Fuel wallet (Solana, WC, etc.)
  metadata: ConnectorMetadata;     // Display info (image, icon, etc.)

  // Connection
  ping(): Promise<boolean>;
  isConnected(): Promise<boolean>;
  connect(): Promise<boolean>;
  disconnect(): Promise<boolean>;

  // Accounts
  accounts(): Promise<string[]>;
  currentAccount(): Promise<string | null>;

  // Signing
  signMessage(address: string, message: string): Promise<string>;
  sendTransaction(
    address: string,
    transaction: TransactionRequestLike,
    params?: ProviderSendTxParams
  ): Promise<string | TransactionResponse>;

  // Assets
  assets(): Promise<Asset[]>;
  addAsset(asset: Asset): Promise<boolean>;
  addAssets(assets: Asset[]): Promise<boolean>;

  // Networks
  networks(): Promise<Network[]>;
  currentNetwork(): Promise<Network>;
  selectNetwork(network: Network): Promise<boolean>;
  addNetwork(networkUrl: string): Promise<boolean>;

  // ABI
  addAbi(contractId: string, abi: JsonAbi): Promise<boolean>;
  getAbi(contractId: string): Promise<JsonAbi>;
  hasAbi(contractId: string): Promise<boolean>;

  // Version
  version(): Promise<Version>;
}
```

### ConnectorMetadata

```typescript
type ConnectorMetadata = {
  image?: string | { light: string; dark: string };
  install?: {
    action: string;
    link: string;
    description: string;
  };
};
```

---

## 8. Connector Configurations

### BurnerWalletConnector

Ephemeral wallet stored in browser storage. Great for development and testing.

```typescript
type BurnerWalletConfig = {
  fuelProvider?: Provider | Promise<Provider>;  // Provider to connect to
  storage?: StorageAbstract;                    // Custom storage (default: localStorage)
  chainId?: number;                             // Target chain ID
};

const connector = new BurnerWalletConnector({
  fuelProvider: Provider.create('http://localhost:4000/v1/graphql'),
});
```

### WalletConnectConnector

Connect EVM wallets via WalletConnect v2 protocol.

```typescript
type WalletConnectConfig = {
  fuelProvider?: Provider | Promise<Provider>;
  projectId?: string;                // WalletConnect project ID (required)
  wagmiConfig?: WagmiConfig;         // Custom Wagmi config
  predicateConfig?: PredicateConfig; // Predicate for EVM address mapping
  storage?: StorageAbstract;
  chainId?: number;
  skipAutoReconnect?: boolean;       // Skip auto-reconnect on page load
};

const connector = new WalletConnectConnector({
  projectId: 'your-walletconnect-project-id',
  fuelProvider: provider,
});
```

### SolanaConnector

Connect Solana wallets to Fuel via predicates.

```typescript
type SolanaConfig = {
  fuelProvider?: Provider | Promise<Provider>;
  projectId?: string;
  predicateConfig?: PredicateConfig;
  solanaConfig?: SolanaProviderType;
  chainId?: number;
  storage?: StorageAbstract;
};

const connector = new SolanaConnector({
  fuelProvider: provider,
});
```

### BakoSafeConnector

Connect to BakoSafe multi-sig vaults.

```typescript
type BakoSafeConnectorConfig = {
  host?: string;                     // BakoSafe API host
  appUrl?: string;                   // App URL for DAPP identification
  storage?: StorageAbstract;
  api?: RequestAPI;                  // Custom API client
};

const connector = new BakoSafeConnector({
  appUrl: 'https://myapp.com',
});
```

---

## 9. BakoSafe Multi-Sig Integration

BakoSafe provides multi-signature wallet (vault) functionality built on Fuel predicates.

### Setup

```typescript
import { BakoProvider, Vault } from 'bakosafe';
import { Address, getDecodedLogs } from 'fuels';
```

### BakoProvider

```typescript
// Create with API token (server-side / scripts)
const provider = await BakoProvider.create(networkUrl, {
  apiToken: 'your-bako-api-token',
});

// Authenticate (client-side)
const provider = await BakoProvider.authenticate(networkUrl, {
  token: 'session-token',
  address: 'signer-address',
});

// Setup flow (get challenge for signing)
const challenge: string = await BakoProvider.setup({
  address: signerAddress,
  provider: networkUrl,
  name: 'My App',
  encoder: TypeUser.FUEL,  // or WEB_AUTHN, EVM
});
```

### Vault (Multi-Sig Wallet)

```typescript
// Load existing vault from address
const vault = await Vault.fromAddress(
  new Address(vaultAddress).toB256(),
  provider
);

// Vault is a Predicate subclass — use like a wallet
const contract = new MyContract(contractId, vault);

// Call contract (creates a pending multisig transaction)
const tx = await contract.functions
  .my_function(args)
  .addContracts([contract])
  .call();

const result = await tx.waitForResult();

// Decode logs from result
const logs = getDecodedLogs(
  result.transactionResult.receipts,
  contract.interface.jsonAbi
);
```

### Vault Configuration

```typescript
type VaultConfigurable = {
  SIGNATURES_COUNT: number;     // Required signatures to execute
  SIGNERS: string[];            // Array of signer B256 addresses (max 10)
  HASH_PREDICATE?: string;      // Auto-generated predicate hash
};
```

### Vault Transaction Flow

```typescript
// 1. Create a transaction from the vault
const { tx, hashTxId } = await vault.transaction({
  name: 'Transfer tokens',
  assets: [
    { assetId: '0x...', amount: '1000', to: recipientAddress },
  ],
});

// 2. Sign the transaction (each signer does this)
await provider.signTransaction({
  hash: hashTxId,
  signature: signerSignature,
  approve: true,           // true = approve, false = reject
});

// 3. Send when enough signatures are collected
const txResponse = await provider.send(hashTxId);
await txResponse.waitForResult();
```

### Transaction Statuses

| Status | Meaning |
|---|---|
| `AWAIT_REQUIREMENTS` | Waiting for more signatures |
| `PENDING_SENDER` | All signatures collected, ready to submit |
| `PROCESS_ON_CHAIN` | Submitted to Fuel network |
| `SUCCESS` | Completed successfully |
| `DECLINED` | Rejected by a signer |
| `FAILED` | Transaction failed on-chain |
| `CANCELED` | Transaction canceled |

### BakoSafe Service API

```typescript
const service = provider.service;

// Predicate operations
await service.createPredicate(payload);
const predicate = await service.findByAddress(vaultAddress);

// Transaction operations
await service.createTransaction(params);
const tx = await service.findTransactionByHash(hash);
await service.signTransaction({ hash, signature, approve: true });
await service.sendTransaction(hash);

// Auth
const authInfo = await service.authInfo();
const workspaces = await service.getWorkspaces();
```

### Signature Types

```typescript
enum SignatureType {
  WebAuthn = 0,
  Fuel = 1,
  Evm = 2,
}

// Fuel signature input
interface FuelInput {
  type: SignatureType.Fuel;
  signature: BytesLike;
}

// EVM signature input
interface EvmInput {
  type: SignatureType.Evm;
  signature: BytesLike;
}

// WebAuthn signature input
interface WebAuthnInput {
  type: SignatureType.WebAuthn;
  signature: BytesLike;
  prefix: BytesLike;
  suffix: BytesLike;
  authData: BytesLike;
}
```

### User Types

```typescript
enum TypeUser {
  FUEL = 'FUEL',       // Fuel wallet signer
  WEB_AUTHN = 'WEB_AUTHN', // WebAuthn (biometric) signer
  EVM = 'EVM',         // EVM wallet signer
}
```

### Predicate Version Management

```typescript
import { getLatestPredicateVersion, loadPredicate } from 'bakosafe';

// Get the latest predicate version from provider
const { bytecode, abi, version } = await getLatestPredicateVersion(provider);

// Load a specific predicate version
const { bytecode, abi, version } = await loadPredicate(provider, specificVersion);

// Default predicate version constant
import { DEFAULT_PREDICATE_VERSION } from 'bakosafe';
```

---

## 10. Query Keys and Caching

`@fuels/react` exports query keys for cache management with `@tanstack/react-query`.

```typescript
import { QUERY_KEYS, MUTATION_KEYS } from '@fuels/react';

// Query keys (for cache invalidation, prefetching, etc.)
QUERY_KEYS.account();
QUERY_KEYS.accounts();
QUERY_KEYS.assets();
QUERY_KEYS.balance(address?, assetId?, chainId?);
QUERY_KEYS.chain();
QUERY_KEYS.chainId();
QUERY_KEYS.isConnected();
QUERY_KEYS.networks();
QUERY_KEYS.provider();
QUERY_KEYS.wallet(address?, providerUrl?);
QUERY_KEYS.transaction(id?);
QUERY_KEYS.transactionReceipts(id?, chainId?);
QUERY_KEYS.transactionResult(id?, chainId?);
QUERY_KEYS.nodeInfo(url?);
QUERY_KEYS.connectorList();
QUERY_KEYS.currentConnector();
QUERY_KEYS.currentNetwork();
QUERY_KEYS.isSupportedNetwork(connectorName, networks, network, isConnected);
QUERY_KEYS.contract(address, chainId, args);

// Mutation keys
MUTATION_KEYS.connect;
MUTATION_KEYS.addAssets;
MUTATION_KEYS.addNetwork;
```

**Example: Invalidate balance cache after a transaction:**

```typescript
import { useQueryClient } from '@tanstack/react-query';
import { QUERY_KEYS } from '@fuels/react';

const queryClient = useQueryClient();

// After a successful transaction
queryClient.invalidateQueries({ queryKey: QUERY_KEYS.balance(account) });
```

---

## 11. Common Patterns

### React dApp with Wallet Connection

```tsx
import { defaultConnectors } from '@fuels/connectors';
import {
  FuelProvider,
  useAccount,
  useWallet,
  useIsConnected,
  useConnect,
  useBalance,
} from '@fuels/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { MyContract } from './sway-api/contracts/MyContract';

const queryClient = new QueryClient();
const CONTRACT_ID = '0x...';

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <FuelProvider
        fuelConfig={{ connectors: defaultConnectors({ devMode: true }) }}
        networks={[{ url: 'https://testnet.fuel.network/v1/graphql', chainId: 0 }]}
        theme="dark"
      >
        <MyDApp />
      </FuelProvider>
    </QueryClientProvider>
  );
}

function MyDApp() {
  const { isConnected } = useIsConnected();
  const { connect } = useConnect();
  const { account } = useAccount();
  const { wallet } = useWallet({ account });
  const { balance } = useBalance({ address: account, assetId: '0x...' });

  const handleAction = async () => {
    if (!wallet) return;
    const contract = new MyContract(CONTRACT_ID, wallet);
    const { waitForResult } = await contract.functions.do_thing().call();
    const { value } = await waitForResult();
    console.log('Result:', value);
  };

  if (!isConnected) {
    return <button onClick={() => connect('Fuel Wallet')}>Connect Wallet</button>;
  }

  return (
    <div>
      <p>Account: {account}</p>
      <p>Balance: {balance?.format({ precision: 4 })}</p>
      <button onClick={handleAction}>Do Thing</button>
    </div>
  );
}
```

### Connector Selection UI

```tsx
function ConnectorList() {
  const { connectors } = useConnectors();
  const { connect, isPending } = useConnect();

  return (
    <div>
      {connectors
        .filter((c) => c.installed)
        .map((connector) => (
          <button
            key={connector.name}
            onClick={() => connect(connector.name)}
            disabled={isPending}
          >
            {connector.name}
            {connector.external && ' (External)'}
          </button>
        ))}
    </div>
  );
}
```

### Using Built-in Connect UI

```tsx
function ConnectButton() {
  const { isConnected } = useIsConnected();
  const { connect } = useConnectUI();  // Uses built-in modal
  const { disconnect } = useDisconnect();

  if (isConnected) {
    return <button onClick={() => disconnect()}>Disconnect</button>;
  }

  return <button onClick={() => connect()}>Connect</button>;
}
```

### Network Switching

```tsx
function NetworkSwitch() {
  const { network } = useNetwork();
  const { selectNetwork } = useSelectNetwork();
  const { isSupportedNetwork } = useIsSupportedNetwork();

  if (!isSupportedNetwork) {
    return (
      <button onClick={() => selectNetwork({
        url: 'https://testnet.fuel.network/v1/graphql',
        chainId: 0,
      })}>
        Switch to Testnet
      </button>
    );
  }

  return <span>Connected to: {network?.url}</span>;
}
```

### Server-Side Multi-Sig with BakoSafe

```typescript
import { BakoProvider, Vault } from 'bakosafe';
import { Address, getDecodedLogs } from 'fuels';
import { MyContract } from './sway-api/contracts/MyContract';

async function executeMultiSigAction() {
  // 1. Connect to BakoSafe with API token
  const provider = await BakoProvider.create(
    'https://testnet.fuel.network/v1/graphql',
    { apiToken: process.env.BAKO_API_TOKEN }
  );

  // 2. Load the vault
  const vault = await Vault.fromAddress(
    new Address(process.env.VAULT_ADDRESS).toB256(),
    provider
  );

  // 3. Interact with contracts through the vault
  const contract = new MyContract(contractId, vault);
  const tx = await contract.functions
    .admin_function(args)
    .addContracts([contract])
    .call();

  const result = await tx.waitForResult();

  // 4. Decode and inspect logs
  const logs = getDecodedLogs(
    result.transactionResult.receipts,
    contract.interface.jsonAbi
  );
  console.log('Transaction logs:', logs);
}
```

### Helper: Check if Connector is Native

```typescript
import { isNativeConnector } from '@fuels/react';

// Returns true for native Fuel connectors (Fuel Wallet, Fuelet, Burner)
// Returns false for external connectors (WalletConnect, Solana, BakoSafe)
const isNative = isNativeConnector(connector);
```

### Helper: Enforce Chain ID

```typescript
import { subscribeAndEnforceChain } from '@fuels/connectors';

// Automatically prompt users to switch networks if on wrong chain
subscribeAndEnforceChain(wagmiConfig);
```
