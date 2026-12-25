# Wallet Signing Regression Review

Independent security review of wallet signing flows and Web3 integrations.

Focus: TypeScript, JavaScript, Solidity, EIP-712, `personal_sign`, wallet SDKs, and signing-related application logic.

## Technical Focus

* EIP-712 typed-data construction and validation.
* Consistency between displayed and signed payloads.
* `personal_sign` request handling.
* Origin validation in iframe and cross-window communication.
* Fail-open configuration and validation behavior.
* State synchronization and race conditions in signing flows.
* Solidity application-level logic and accounting invariants.

## Fixed-Scope Pilot

* **Price:** $150 USDC
* **Payment:** 100% upfront
* **Delivery:** Within 48 hours after payment and access confirmation.

### Included

One fixed-scope review covers:

* One repository.
* One agreed commit SHA.
* One wallet signing flow.
* Review of relevant EIP-712 and/or `personal_sign` handling, where applicable.
* Review of origin validation and fail-open behavior, where applicable.
* Identification of relevant logic and state-management edge cases.
* Reproducible Vitest regression tests for applicable TypeScript code.
* A concise technical report containing scope, methodology, results, evidence, and recommendations.

The exact signing flow and files are agreed before payment.

### Not Included

* Full repository or protocol audit.
* Review of additional repositories or commit revisions.
* Review of unrelated signing flows.
* Production penetration testing.
* Live wallet transactions or unauthorized testing.
* Formal verification.
* Guaranteed vulnerability discovery.
* Implementation of fixes or ongoing monitoring.
* Deployment or infrastructure security review.

Additional work requires a separate scope and price.

## Demonstration 1: TypeScript + Vitest

Example regression tests for signing payload consistency and origin validation.

These tests illustrate expected security properties. The imported functions represent the target project’s implementation.

```typescript
import { describe, expect, it } from "vitest";
import {
  buildSigningPayload,
  assertAllowedOrigin,
} from "../src/signing";

describe("wallet signing regression", () => {
  it("keeps the signed chain ID consistent", () => {
    const payload = buildSigningPayload({
      chainId: 31337,
      message: "Approve request",
    });

    expect(payload.domain.chainId).toBe(31337);
    expect(payload.message).toBe("Approve request");
  });

  it("rejects an untrusted origin", () => {
    expect(() =>
      assertAllowedOrigin(
        "[https://untrusted.example](https://untrusted.example)",
        ["[https://wallet.example](https://wallet.example)"]
      )
    ).toThrow();
  });
});
```

Properties tested:

* The signing payload uses the expected chain ID.
* An origin outside the configured allowlist is rejected.
* Validation failures must not silently authorize a signing request.

The actual test implementation depends on the target SDK’s API and data structures.

## Demonstration 2: Solidity + Foundry

Example regression test for vault accounting consistency.

The test checks that withdrawing funds updates the corresponding liability.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import "forge-std/Test.sol";

interface IVault {
    function deposit() external payable;
    function withdraw(uint256 amount) external;
    function totalLiabilities() external view returns (uint256);
}

contract VaultAccountingRegressionTest is Test {
    IVault vault;
    address user = address(0xBEEF);

    function setUp() public {
        vault = IVault(address(new ExampleVault()));
        vm.deal(user, 10 ether);
    }

    function test_withdraw_updates_liabilities() public {
        vm.startPrank(user);
        vault.deposit{value: 1 ether}();
        assertEq(vault.totalLiabilities(), 1 ether);

        vault.withdraw(0.4 ether);
        assertEq(vault.totalLiabilities(), 0.6 ether);
        vm.stopPrank();
    }
}
```

Property tested:

* Recorded liabilities must remain consistent with outstanding user balances after withdrawals.

`ExampleVault` is a placeholder for the reviewed implementation. The test must be adapted to the target contract’s actual interface and accounting model.

## Deliverables

The client receives:

1. `security-review.md` — concise technical report.
2. Vitest regression tests for the agreed TypeScript scope.
3. Reproduction instructions and relevant test output.
4. Reviewed commit SHA and scope limitations.

A report may contain no confirmed vulnerabilities. In that case, it documents the checks performed, tested properties, and limitations of the review.

## Engagement Process

1. Agree on the repository, commit SHA, and signing flow.
2. Confirm the fixed scope and $150 USDC fee.
3. Receive 100% upfront payment.
4. Receive the required code access.
5. Perform the review and prepare regression tests.
6. Deliver the report and test artifacts within 48 hours.

No work begins before payment confirmation.

## Contact

For a fixed-scope review, contact me through:

* Telegram: [@lahrd](https://t.me/lahrd)
* X: [@ocgyh](https://x.com/ocgyh)
* Email: vs2578576@gmail.com

Please include:

* Repository URL.
* Commit SHA or target branch.
* Signing flow to be reviewed.
* Relevant test framework, if known.
