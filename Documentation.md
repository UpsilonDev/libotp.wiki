## TOTP

### `totp.generate(seed:string[, period:number, digits:number]):string`
Generates a TOTP value.
- `seed`: A Base32-encoded seed.
- `period`: *(Optional)* Length of time in seconds used to generate the TOTP (defaults to 30).
- `digits`: *(Optional)* Number of TOTP digits to generate (defaults to 6).

### `totp.check(otp:string, seed:string[, period:number, length:number, skew:number]):boolean`
Generates a TOTP value.
- `otp`: TOTP value to check.
- `seed`: A Base32-encoded seed.
- `period`: *(Optional)* Length of time in seconds used to generate the TOTP (defaults to 30).
- `digits`: *(Optional)* Number of TOTP digits to generate (defaults to 6).
- `skew`: *(Optional)* Skew window adjustment (defaults to 1).

## HOTP

### `hotp.generate(counter:number, seed:string[, digits:number]):string`
Generates a HOTP value.
- `counter`: HOTP counter.
- `seed`: A Base32-encoded seed.
- `digits`: *(Optional)* Number of HOTP digits to generate (defaults to 6).

### `hotp.check(otp:string, counter:number, seed:string[, length:number, skew:number]):boolean`
Generates a HOTP value.
- `otp`: HOTP value to check.
- `counter`: HOTP counter.
- `seed`: A Base32-encoded seed.
- `digits`: *(Optional)* Number of HOTP digits to generate (defaults to 6).
- `skew`: *(Optional)* Skew window adjustment (defaults to 1).

## YubiOTP

## ModHex

## Random