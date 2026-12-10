# Pinned ASF reference dependency

Source: ERC-8468 assets in https://github.com/ethereum/ERCs

Commit: `c0e864e588fcd398543f54f07e967702ea4fd813` (revision 14, the merge of ethereum/ERCs#2321). Revision 15, ethereum/ERCs#2343 at `ed4af2a2af682a18f17a994525372e7030f91c7d`, changed only `ERCS/erc-8468.md`; the assets are identical, so this pin is current.

Contracts: https://github.com/ethereum/ERCs/tree/c0e864e588fcd398543f54f07e967702ea4fd813/assets/erc-8468/contracts

Schemas: https://github.com/ethereum/ERCs/tree/c0e864e588fcd398543f54f07e967702ea4fd813/assets/erc-8468/schemas

Nine Solidity files and six JSON schemas are copied byte-for-byte from that commit. `LICENSE.md` is unchanged from the earlier pin, revision 10 at commit `79ffaa514d4ac492bfb8a85cf5962b61ed68e062` of https://github.com/garyyang-finchip/agent-safety-framework; the ERCs repository carries no license file under the assets. The manifest `SHA256SUMS` records all sixteen files. The original dependency is CC0-1.0; the local consumer under `src/asf` and integration tests are MIT, authored by Ted (@haot3x). This README and manifest are local provenance records.

Run `python3 scripts/verify-asf.py` from the project root to check dependency integrity and local policy documents. Formatting excludes `vendor/**` to preserve the upstream bytes. These integration tests compile the actual reference registries; they do not replay or certify the entire upstream test suite.

ASF is an experimental proposal. It is discussed as ERC-8468; no Final status is asserted here.
