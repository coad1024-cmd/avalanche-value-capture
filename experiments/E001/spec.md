# E001 | Avalanche C-Chain execution fees

Measure AVAX paid for EVM execution in settled Avalanche mainnet C-Chain blocks with timestamps in `[2026-12-13T12:00:00Z, 2026-12-13T12:01:00Z)`. Include included EVM transactions with a failed execution status. Exclude transferred principal, separate blob fees if present, and atomic import and export fees.

## Frozen input

Each line of `rpc.jsonl` contains the RPC method, parameters, and response envelope from `https://api.avax.network/ext/bc/C/rpc`. Full transaction blocks were requested by height after finding the window boundaries by binary search. Neighboring blocks and a settled reference block were saved as well. The block responses enumerate the expected transaction set. Use receipts matched by transaction hash, block hash, height, and transaction index. If any expected receipt or required fee field is missing, report incomplete coverage and preserve the affected IDs.

## Calculation and evidence

- Use receipt `gasUsed` and `effectiveGasPrice` as charged gas and executed gas price. Multiply in integer wei. After Helicon, header `gasUsed` is reserved gas and header `baseFeePerGas` is an upper bound. Receipt `gasUsed` already reflects the ACP-194 gas floor. Use the sending address in the transaction and receipt as the on-chain payer.
- Report paid fees and the protocol-derived burn, with counts and fees for success and failure. The protocol directs base and priority fees to burn. Receipt-based burn attribution does not independently measure blackhole-account balances.
- Verify chain ID, window boundaries, contiguous heights and parent hashes, unique transactions, receipt coverage and identity, gas consistency with receipt cumulative gas and transaction gas limit, and agreement between transaction, block, and window sums. Never substitute a missing receipt with a zero fee.
- Give both agents these same frozen inputs. Save their Markdown and JSON separately before comparing. JSON should use integer wei for `paid_wei`, `success_paid_wei`, `failed_paid_wei`, and `protocol_burn_wei` and include `block_count`, `transaction_count`, `success_count`, `failed_count`, `missing_transaction_hashes`, and a per-block record keyed by decimal height with the hash, count, and fee total. Each agent should also report a total by sending address or provide transaction-level values that can reproduce it.

## Protocol sources

- [Avalanche C-Chain RPC and post-Helicon header semantics](https://build.avax.network/docs/rpcs/c-chain) and [ACP-194 gas-charged rule](https://build.avax.network/docs/acps/194-continuous-execution).
- The public RPC reported AvalancheGo 1.15.4 at commit `bcbf7be7a1f63cae85954a6e8ede1c52b2a8dfbb`. Its [pinned C-Chain rules](https://github.com/ava-labs/avalanchego/blob/bcbf7be7a1f63cae85954a6e8ede1c52b2a8dfbb/vms/evm/imp/cchain/cparams/rules.go#L59-L74) activate the minimum gas consumption hook and credit the base fee to coinbase. Its [C-Chain block context](https://github.com/ava-labs/avalanchego/blob/bcbf7be7a1f63cae85954a6e8ede1c52b2a8dfbb/vms/evm/imp/cchain/hooks.go#L382-L391) sets coinbase to the blackhole address.
- The [pinned libevm transition](https://github.com/ava-labs/libevm/blob/a335c2ecf4df9fbd8460ae09c615860a27504c40/core/state_transition.go#L466-L501) applies the minimum gas hook before refunding unused gas and returns the charged gas. The [receipt processor](https://github.com/ava-labs/libevm/blob/a335c2ecf4df9fbd8460ae09c615860a27504c40/core/state_processor.go#L127-L139) uses that value. The [RPC receipt serializer](https://github.com/ava-labs/libevm/blob/a335c2ecf4df9fbd8460ae09c615860a27504c40/internal/ethapi/api.go#L1695-L1711) reports it alongside the executed effective gas price. See also the [Avalanche fee guide](https://build.avax.network/docs/rpcs/other/guides/txn-fees).
