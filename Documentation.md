## Table Of Contents
  - [TOTP](#totp)
    - [totp.generate()](#totpgenerateseedstring-periodnumber-digitsnumberstring)
    - [totp.check()](#totpcheckotpstring-seedstring-periodnumber-lengthnumber-skewnumberboolean)
  - [HOTP](#hotp)
    - [hotp.generate()](#hotpgeneratecounternumber-seedstring-digitsnumberstring)
    - [hotp.check()](#hotpcheckotpstring-counternumber-seedstring-lengthnumber-skewnumberboolean)
  - [YubiOTP](#yubiotp)
    - [yubiotp.validate()](#yubiotpvalidateotpstring-idnumber-keystring-cfgstringboolean-number-table)
    - [yubiotp.isValidOTP()](#yubiotpisvalidotpotpstringboolean)
    - [yubiotp.getYubikeyID()](#yubiotpgetyubikeyidotpstringnumber)
  - [ModHex](#modhex)
    - [modhex.encode()](#modhexencodestrstringstring)
    - [modhex.decode()](#modhexdecodestrstringstring)
    - [modhex.encodeString()](#modhexencodestringstrstringstring)
    - [modhex.decodeString()](#modhexdecodestringstrstringstring)
    - [modhex.encodeDecimal()](#modhexencodedecimalnumnumberstring)
    - [modhex.decodeDecimal()](#modhexdecodedecimalstrstringnumber)
    - [modhex.isValidOTP()](#modhexisvalidotpstrstring-strictbooleanboolean)
  - [Random](#random)
    - [rand.getRandomSeed()](#randgetrandomseedstring)
    - [rand.getRandomString()](#randgetrandomstringlengthnumberstring)
    - [rand.randomRange()](#randrandomrangeminnumber-maxnumbernumber)

***

## TOTP

### `totp.generate(seed:string[, period:number, digits:number]):string`

Generates a TOTP token.

Returns a string with the generated TOTP token. Length might vary depending on OTP length setting.

  - `seed`: A Base32-encoded seed.
  - `period`: *(Optional)* Length of time in seconds used to generate the TOTP (defaults to 30).
  - `digits`: *(Optional)* Number of TOTP digits to generate (defaults to 6).

### `totp.check(otp:string, seed:string[, period:number, length:number, skew:number]):boolean`

Validates a TOTP token.

Returns a boolean indicating if validation was successful.

  - `otp`: TOTP token to check.
  - `seed`: A Base32-encoded seed.
  - `period`: *(Optional)* Length of time in seconds used to generate the TOTP (defaults to 30).
  - `digits`: *(Optional)* Number of TOTP digits to generate (defaults to 6).
  - `skew`: *(Optional)* Skew window adjustment (defaults to 1).

## HOTP

### `hotp.generate(counter:number, seed:string[, digits:number]):string`

Generates a HOTP token.

Returns a string with the generated HOTP token. Length might vary depending on OTP length setting.

  - `counter`: HOTP counter.
  - `seed`: A Base32-encoded seed.
  - `digits`: *(Optional)* Number of HOTP digits to generate (defaults to 6).

### `hotp.check(otp:string, counter:number, seed:string[, length:number, skew:number]):boolean`

Validates a HOTP token.

Returns a boolean indicating if validation was successful.

  - `otp`: HOTP token to check.
  - `counter`: HOTP counter.
  - `seed`: A Base32-encoded seed.
  - `digits`: *(Optional)* Number of HOTP digits to generate (defaults to 6).
  - `skew`: *(Optional)* Skew window adjustment (defaults to 1).

## YubiOTP

### `yubiotp.validate(otp:string, id:number[, key:string, cfg:string]):boolean, number, table`

Validates a YubiOTP token against YubiCloud. See [[YubiCloud]] for more info on getting an API key.

Returns a boolean indicating if validation was successful, the error code if applicable, and a copy of the response sent by YubiCloud.

  - `otp`: YubiOTP token to validate.
  - `id`: YubiCloud API ID.
  - `key`: *(Optional, but strongly recommended)* YubiCloud API private key in Base64.
  - `cfg`: *(Optional)* Hexadecimal configuration. See [[Hexamode]] for more detail.

### `yubiotp.isValidOTP(otp:string):boolean`

Check if a supplied YubiOTP token is valid (modhex validation & CRC). All checks are performed locally. This function **does not** validate the token against YubiCloud!

Returns a boolean indicating if local validation is successful.

  - `otp`: YubiOTP token to validate.

### `yubiotp.getYubikeyID(otp:string):number`

Get a Yubikey ID from a YubiOTP token. Can be used to identify an individual, unique Yubikey.

Returns a number indicating a Yubikey's ID.

  - `otp`: YubiOTP token to get Yubikey ID from.

## ModHex

### `modhex.encode(str:string):string`

Converts a hexadecimal string to a modhex one.

Returns a modhex string.

  - `str`: Hexadecimal string.

### `modhex.decode(str:string):string`

Converts a modhex string to a hexadecimal one.

Returns a hexadecimal string.

  - `str`: ModHex string.

### `modhex.encodeString(str:string):string`

Converts a plaintext to a modhex one.

Returns a modhex string.

  - `str`: Plaintext string.

### `modhex.decodeString(str:string):string`

Converts a modhex string to a plaintext one.

Returns a plaintext string.

  - `str`: ModHex string.

### `modhex.encodeDecimal(num:number):string`

Converts a number to a modhex-encoded number.

Returns a modhex-encoded number.

  - `num`: Number.

### `modhex.decodeDecimal(str:string):number`

Converts a modhex-encoded number to a regular number

Returns a number... are you getting it now?

  - `str`: ModHex-encoded number represented as a string.

### `modhex.isValidOTP(str:string[, strict:boolean]):boolean`

A lower-level and more barebones version of the OTP checker in YubiOTP. You should be using `yubiotp.isValidOTP()` instead of this!

Returns a boolean indicating if local validation is successful.

  - `otp`: YubiOTP token to validate.
  - `strict`: *(Optional)* Toggle strict mode. Strict mode is enable by default.

## Random

### `rand.getRandomSeed():string`

Generate a random Base32 HOTP/TOTP seed.

Returns a string containing a random Base32 seed.

### `rand.getRandomString(length:number):string`

Generate a random alphanumeric string. Pretty self-explanatory.

Returns a random alphanumeric string. Who could have thought??

  - `length`: Length of the random string to be generated.

### `rand.randomRange(min:number[, max:number):number`

Generate a random number within `min` and `max` by using the built-in CSPRNG.

Returns a random number, obviously.

  - `min`: Minimum range.
  - `max`: *(Optional)* Maximum range.