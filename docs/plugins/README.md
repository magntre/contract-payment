# The contract

What a plugin that asks for payments can rely on, and what a server of the contract does. The contract is the
`.proto` files of its package in [`/proto`](../../proto) and one page here. They depend on the code of no
implementation: a caller or an implementation copies both folders at one commit. How the contract may change is
under [Versions](../../README.md#versions).

| Page | Package |
|---|---|
| [Payments](payment.md) | `magntre.payment.v1` |

## Calling

A call is gRPC over TLS with a token that the platform core minted for the target and the method, sent as
`authorization: Bearer <token>`. The token, the TLS rules and how a caller finds the target that offers a method
are in the core's [token specification](https://github.com/magntre/core/blob/main/docs/spec/token.md) and
[API](https://github.com/magntre/core/blob/main/docs/spec/api.md).

The call is made for the tenant of the token, never for a field of the request. Set a deadline on every call.

`UNAUTHENTICATED` and `PERMISSION_DENIED` are as the core's specification says. After `ABORTED`, `UNAVAILABLE`,
`INTERNAL`, a deadline or no answer at all, the call may or may not have happened: the page says why sending
it again is safe.
