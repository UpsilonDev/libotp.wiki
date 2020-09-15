## Table Of Contents
  - [TOTP](#totp)
    - [generate()](#totpgenerateseedstring-periodnumber-digitsnumberstring)
    - [check()](#totpcheckotpstring-seedstring-periodnumber-lengthnumber-skewnumberboolean)
  - [HOTP](#hotp)
    - [generate()](#hotpgeneratecounternumber-seedstring-digitsnumberstring)
    - [check()](#hotpgenerateseedstring-periodnumber-digitsnumberstring)
  - [YubiOTP](#yubiotp)
    - [validate()](#yubiotpvalidateotpstring-idnumber-keystring-boolean-number-table)
    - [isValidOTP()](#yubiotpisvalidotpotpstringboolean)
    - [getYubikeyID()](#yubiotpgetyubikeyidotpstringnumber)
  - [ModHex](#modhex)
    - [encode()](#modhexencodestrstringstring)
    - [decode()](#modhexdecodestrstringstring)
    - [encodeString()](#modhexencodestringstrstringstring)
    - [decodeString()](#modhexdecodestringstrstringstring)
    - [encodeDecimal()](#modhexencodedecimalnumnumberstring)
    - [decodeDecimal()](#modhexdecodedecimalstrstringnumber)
    - [isValidOTP()](#modhexisvalidotpstrstringboolean)
  - [Random](#random)
    - [getRandomSeed()](#randgetrandomseedstring)
    - [getRandomString()](#randgetrandomstringlengthnumberstring)
    - [randomRange()](#randrandomrangeminnumber-maxnumbernumber)

***

## TOTP

### `totp.generate(seed:string[, period:number, digits:number]):string`
Generates a TOTP value.
  - `seed`: A Base32-encoded seed.
  - `period`: *(Optional)* Length of time in seconds used to generate the TOTP (defaults to 30).
  - `digits`: *(Optional)* Number of TOTP digits to generate (defaults to 6).

### `totp.check(otp:string, seed:string[, period:number, length:number, skew:number]):boolean`
Validates a TOTP value.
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
Validates a HOTP value.
  - `otp`: HOTP value to check.
  - `counter`: HOTP counter.
  - `seed`: A Base32-encoded seed.
  - `digits`: *(Optional)* Number of HOTP digits to generate (defaults to 6).
  - `skew`: *(Optional)* Skew window adjustment (defaults to 1).

## YubiOTP

### `yubiotp.validate(otp:string, id:number[, key:string, ]):boolean, number, table`
TODO

### `yubiotp.isValidOTP(otp:string):boolean`
TODO

### `yubiotp.getYubikeyID(otp:string):number`
TODO

## ModHex

### `modhex.encode(str:string):string`
TODO

### `modhex.decode(str:string):string`
TODO

### `modhex.encodeString(str:string):string`
TODO

### `modhex.decodeString(str:string):string`
TODO

### `modhex.encodeDecimal(num:number):string`
TODO

### `modhex.decodeDecimal(str:string):number`
TODO

### `modhex.isValidOTP(str:string):boolean`
TODO

## Random

### `rand.getRandomSeed():string`
Get a random Base32 HOTP/TOTP seed.

### `rand.getRandomString(length:number):string`
TODO

### `rand.randomRange(min:number[, max:number):number`
TODO