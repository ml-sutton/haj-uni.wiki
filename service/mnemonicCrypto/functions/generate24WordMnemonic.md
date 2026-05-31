# Function: generate24WordMnemonic()

> **generate24WordMnemonic**(): `string`

Defined in: [service/mnemonicCrypto.ts:29](https://github.com/ml-sutton/haj-uni/blob/4356a856c0dfafa8a54f66613b916f5012ba6e0e/service/mnemonicCrypto.ts#L29)

Generates a new BIP39 recovery phrase for account registration or recovery setup.

## Returns

`string`

A 24-word English mnemonic (256 bits of entropy).

## Remarks

**Security:** Treat the return value as a secret. Display it only in a controlled onboarding flow; never persist the plaintext phrase in logs, analytics, or cloud backup.

## Example

```ts
const phrase = generate24WordMnemonic();
await registerWithMnemonic(phrase, pin);
```
