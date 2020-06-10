## Introduction
This solidity smart contract implements an ERC20 test token with the following attributes:
 - Smart contract owner grants or revokes minter role for account
 - Minters can raise request to mint tokens and execue approved requests to mint tokens
 - Smart contract owner can approve/reject requests from minters to mint new tokens

The code is a modified version of the code at https://gist.github.com/victorleejw/bcb9e976e731562daf5c2f44f2805a77

#### Where to find the solidity code?
The solidity code can be found at [smart-contracts/erc20/ERC20token.sol](https://github.com/samikshan/upgraded-umbrella/blob/master/smart-contracts/erc20/ERC20token.sol)

## Implementation
### Adding/removing minters
- `addMinter(address minter)`:
  - `onlyOwner`
  - Assign `MINTER_ROLE` to minter:
    - `grantRole(MINTER_ROLE, minter)`
- `removeMinter(address minter)`:
  - onlyOwner
  - Revoke `MINTER_ROLE` from minter:
    - `revokeRole(MINTER_ROLE, minter)`

### Minting tokens
In order to mint tokens, a minter needs to raise a request for the owner to approve. Once the owner approves the request, the minter can execute the request to mint and issue token to an account.

#### Request structure
```
struct MintRequest {
    address minter;
    address to;
    uint256 amount;
    MintStatus status;
}
```
 - `minter`: the minter address who originally raised the request to mint token
 - `to`: address of account to issue new tokens to
 - `amount`: amount of tokens to be minted
 - `status`: status of the request: {Pending/Approved/Rejected/Executed)

`MintRequests` is a public list that stores all the requests

#### Creating a request
 - `createRequest(address to, uint256 amount)`
   - `onlyMinter`
   - creates a new request with `Pending` status and adds the request to the MintRequest
   - emit `NewMintRequest` event with request id

#### Approving/rejecting requests
 - `approveMintRequest(uint reqID)` / `rejectMintRequest(uint reqID)`
   - `onlyOwner`
   - updates status of request corresponding to `reqID` to `Approved` or `Rejected`
   - emits `MintRequestApproved` or `MintRequestRejected` events

#### Executing a request
 - `executeRequest(uint reqID)`
   - `onlyMinter`
   - `checkMinter`: modifier to check if the request is executed by minter who raised this request
   - `approved`: modifier to check if the request has been approved by the owner
   - `canMint`: modifier to check if minting is finished and no more tokens can be issued
   - calls the `_mint()` function to issue tokens
   - updates the status of the request to `Executed`