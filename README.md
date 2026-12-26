# Wallet Signing Regression Review

Independent security review of wallet signing flows and Web3 integrations.

Focus: TypeScript, JavaScript, Solidity, EIP-712, `personal_sign`, wallet SDKs, session/iframe flows, and signing-related application logic.

## Technical Focus

- EIP-712 typed-data construction and validation.
- Consistency between displayed and signed payloads.
- `personal_sign` request handling.
- Origin validation in iframe and cross-window communication.
- Fail-open configuration and validation behavior.
- State synchronization and race conditions in signing flows.
- Solidity application-level logic and accounting invariants.

## Fixed-Scope Pilot

- **Fee:** \$150 USDC fixed scope.
- **Payment options:** Split (\$75 + \$75 USDC) for first-time teams or Full Prepayment (\$150 USDC) upfront.
- **Delivery:** Within 48 hours after scope confirmation, code access, and initial payment.

### Included

One fixed-scope review covers:

- One repository.
- One agreed commit SHA.
- One wallet signing, session, or iframe flow.
- Review of relevant EIP-712 and/or `personal_sign` handling, where applicable.
- Review of origin validation and fail-open behavior, where applicable.
- Identification of relevant logic and state-management edge cases.
- Reproducible regression tests (Vitest for TypeScript; Foundry where Solidity is in scope).
- A concise technical report (`security-review.md`) containing scope, methodology, results, evidence, and recommendations.

The exact signing flow and files are agreed in writing before work begins.

### Not Included

- Full repository, protocol, or smart contract audit.
- Formal verification or guaranteed vulnerability discovery.
- Bug bounty triage, vulnerability disclosure management, or security@ intake.
- Review of additional repositories, commit revisions, or unrelated signing flows.
- Production penetration testing, live wallet transactions, or unauthorized testing.
- Implementation of fixes, deployment, infrastructure review, or ongoing monitoring.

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

- The signing payload uses the expected chain ID.
- An origin outside the configured allowlist is rejected.
- Validation failures must not silently authorize a signing request.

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

- Recorded liabilities must remain consistent with outstanding user balances after withdrawals.

`ExampleVault` is a placeholder for the reviewed implementation. The test must be adapted to the target contract’s actual interface and accounting model.

## Deliverables & Completion Criteria

The client receives:

1. `security-review.md` — concise technical report (scope, methodology, findings/evidence, limitations).
2. Reproducible regression tests for the agreed scope (Vitest / Foundry).
3. Reproduction instructions and test run output (including any failing/reproducing cases if a defect is present).
4. Reviewed commit SHA and explicit scope boundaries.

Completion is defined by delivery of the artifacts above for the agreed commit and environment — not by "all tests passing" if a real regression is reproduced. A report may contain no confirmed vulnerabilities; in that case, it documents the checks performed, tested properties, and limitations.

## Engagement Process

1. Agree on the repository, commit SHA, and signing/session/iframe flow.
2. Confirm the fixed scope, payment option, and refund/abort terms (e.g., if access or environment is blocked).
3. Receive initial payment ($75 USDC for split or $150 USDC for full prepayment).
4. Receive the required code/repo access.
5. Perform the review and prepare regression tests.
6. Deliver the report and test artifacts within 48 hours (and collect the remaining $75 USDC if using Option A).

## Pricing & Terms

Fixed scope: **1 repo · 1 commit · 1 signing/session/iframe flow** · 48h async delivery.

- **Option A — Split Payment ($75 + $75 USDC)** *(recommended for first-time teams)*: $75 upfront, $75 upon delivery of the reproduction tests and `security-review.md`.
- **Option B — Full Prepayment ($150 USDC)**: 100% upfront with written scope confirmation.

## Contact

For a fixed-scope review, contact me through:

- Telegram: [@lahrd](https://t.me/lahrd)
- X: [@ocgyh](https://x.com/ocygh)
- Email: vs2578576@gmail.com

Please include:

- Repository URL.
- Commit SHA or target branch.
- Signing/session/iframe flow to be reviewed.
- Relevant test framework, if known.
- Preferred payment option (Option A or Option B).
