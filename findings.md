### [M-01] `PuppyRaffle::enterRaffle` Unbounded / nested duplicates check loop (O * (n^2)). High gas cost / Denial of Service (DoS).
### [H-01] Reentrancy in `PuppyRaffle::refund` Allows draining raffle ETH. 
### [L-01] Reentrancy in `PuppyRaffle::withdrawFees` withdrawal reverts due to missing Checks-Effects-Interactions.

### Summary 
`PuppyRaffle::enterRaffle` loops through the entire players storage array to check for duplicates on every new entry, causing gas costs to grow quadratically as the players join.

`PuppyRaffle::refund` sends `entranceRaffle` ETH via an external call before updating/removing the player entry in `players`.

`PuppyRaffle::withdrawFees` makes an external ETH call to `feeAddress` before resetting `totalFees` to `0` which lacks a reentrancy guard, allowing a contract recipient to re-enter the function and force the transactions to revert.

### Vulnerability Details
`PuppyRaffle::enterRaffle` contains a nested `for` loop intended for comparing every other address in `players` to ensure no duplicate addresses exist. Gas gets expensive for every comparison read from `players` storage array (SLOAD). Because the nested loop runs (n * (n-1))/2 iterations as `players.length` (n) grows, gas usage scales quadratically (O * (n^2)).

`PuppyRaffle::refund` sends `entranceFee` ETH via an external call before updating or removing the player's entry in `players`, violating Checks-Effect-Interactions. When an attacker contract receives ETH in `receive()`, it can re-enter `PuppyRaffle::refund` repeatedly while `address(puppyRaffle).balance >= entranceFee()`.

In `PuppyRaffle::withdrawFees`, the external interaction occurs before the state effect `(totalFees = 0 )`:

```solidity
function withdrawFees() external {
  require(address(this).balance == uint256(totalFees), "PuppyRaffle: There are currently players active!");
  uint256 feesToWithdraw = totalFees;
  totalFees = 0; // <-- Missing before external call
  (bool success, ) = feeAddress.call{value: totalFees}("");
  require(success, "PuppyRaffle: Failed to withdraw fees");
}
```
Currently, `totalFees` remains non-zero while `feeAddress.call{value: totalFees}("")` executes. If `feeAddress` is a smart contract with a `receive()` or `fallback()` hook that calls `withdrawFees()` again, the reentrant call attempts a second transfer while `totalFees` is still unupdated, causing the low-level call to fail.

### Impact
Incoming entrants pay an exorbitant gas more than early entrants to buy a ticket. For Denial of Service (DoS), if `players.length` grows large naturally or because an attacker spams cheap early entries calling `enterRaffle` which exceeds the block gas limit allows, preventing new users from joining the raffle.

An attacker who joins the raffle can drain ETH deposited by other participants (up to the contract's available balance), leaving legitimate players unable to get their refunds or prizes.

Any contract set as `feeAddress` that triggers a callback on receiving ETH, will cause `withdrawFees()` to revert with `"PuppyRaffle: Failed to withdraw fees"`, preventing fee collection until `owner` updates `feeAddress` via `changeFeeAddress`. No funds are stolen or permanently lost.

### Proof of Concept (PoC)
`PuppyRaffleExploit.t.sol::test_RaffleGasScaling` demostrates how players can spike gas usage by calling `enterRaffle` with multiple adrresses.

Refernce `refundExploit` and `test_refundReentrancy` in `test/PuppyRaffleExploit.t.sol`, summarising how players join, `refundExploit` joins and calls `startRefund()`, `receive()` re-enters `refund()`, and `forge test --match-test test_refundReentrancy -vvv` passes.

In `PuppyRaffleExploitTest.t.sol` (`test_withdrawFees`), setting `feeAddress` to a contract whose `receive()` involves `puppyRaffle.withdrawFees()` causes `withdrawFees()` to re-enter and revert with `"PuppyRaffle: Failed to withdraw fees`.

### Recommended Mitigation
Add a `mapping(address => bool)` to replace the nested loops, to check duplicates in O(1) time. Also consider duplicate addresses need to be restricted.

Follow the `Check-Effects-Interaction (CEI)` pattern: mark/remove the player (`players[playerIndex] = address(0)` or delete/shift as appropriate for the contract's logic) before transferring ETH. Optionally add OpenZeppelin's `ReentrancyGuard (nonReentrant)` as defense-in-depth.

Apply the `Checks-Effects-Interactions (CEI)` pattern by caching and zeroing `totalFees` before the external call (and optionally adding a `nonReentrant` modifier).

```diff
function withdrawFees() external {
    require(address(this).balance ==  uint256(totalFees), "PuppyRaffle: There are currently players active!");
    uint256 feesToWithdraw = totalFees;
    totalFees = 0;
 -  (bool success, ) = feeAddress.call{value:  totalFees}("");
 +  (bool success, ) = feeAddress.call{value: feesToWithdraw}("");
    require(success, "PuppyRaffle: Failed to withdraw fees");
}