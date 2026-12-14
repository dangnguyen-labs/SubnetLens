# SubnetLens
Bittensor Global Hackathon 2026 · Track 2 · Developer Tools & Infrastructure

[Launch the dashboard](https://dangnguyen-labs.github.io/SubnetLens/) · [42-second walkthrough](https://dangnguyen-labs.github.io/SubnetLens/demo.html)

A subnet may have no unused UID slots and still accept new registrations. SubnetLens helps operators identify those cases, inspect three finalized readings, and export the precise block behind their observations. At block 9,717,917, 9 of the 138 non-root subnets had both full occupancy and a positive current registration counter.

## Run
Open index.html locally or serve the directory over HTTPS. No build, API key, wallet or installation required. Select Refresh chain to query Finney directly. All code and snapshot data are inline in index.html. To reproduce the saved snapshot format, copy the script starting at const endpoint into chain.cjs and run node chain.cjs with Node 22.15+.

## Reproduce
1. Filter Full with registrations. Each visible row has occupied UIDs equal to its limit and a positive registration counter.
2. Switch to Below capacity and sort by most unused slots. Select a subnet to inspect its last three samples.
3. Search for one NetUID and export CSV. Check that the hash matches the latest entry in the methodology panel.
4. Disconnect and refresh. The prior data should remain visible with a failure notice.

## Data model
The collector connects to wss://entrypoint-finney.opentensor.ai:443 over read-only JSON-RPC. At the finalized head and offsets of 60 and 120 blocks it enumerates NetworksAdded via state_getKeysPaged and batches state_queryStorageAt reads. Keys use Twox128 of the pallet name and storage name with an Identity NetUID suffix (u16 little endian). See the [Subtensor storage definitions](https://github.com/opentensor/subtensor/blob/main/pallets/subtensor/src/lib.rs).

Each snapshot contains block number, hash, Timestamp.Now in milliseconds and rows of NetUID, SubnetworkN, MaxAllowedUids, RegistrationsThisInterval, TargetRegistrationsPerInterval. Null means no explicit storage value. We avoid guessing runtime defaults. Occupancy equals N divided by limit. Delta equals current N minus N at head minus 120 blocks. Counter windows differ and can reset. Neither a full roster nor a counter change identifies an individual replacement. The public node is trusted and may rate-limit queries. Schema changes may require an update. Enumeration stops with an error at 500 keys.

## Pitch
Start with subnet operators and SDK maintainers who need reproducible evidence when debugging registration reports. The free dashboard provides a shared view without requiring a wallet. Publish reproducible case studies in developer forums, invite operators to validate the results, and measure repeat visits and CSV exports in opt-in pilot feedback. A later hosted version could offer retention and team alerts. The static viewer stays open source.

## Disclosure
New implementation for this event, built with AI coding assistance. The developer previously published PoolLens, a separate Solana analytics tool. SubnetLens uses a similar static delivery pattern and a new Finney reader, dataset and interface. No prior prize or adoption is claimed.
