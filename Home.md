Thank you for your interest in libotp, and welcome to the wiki!

**libotp** is an easy-to-use, One-Time Password library for ComputerCraft/CC:Tweaked. It supports TOTP/HOTP, and Yubico OTP for all of your authentication needs.

 - [[Documentation|Documentation]]
 - [[Examples|Examples]]

## Getting started

Run `pastebin run kcsQjQMP` on a computer. This will download the latest libotp release straight from GitHub.

## Quickstart example

```lua
local libotp = require("libotp")

-- Generate random OTP seed
local secret = libotp.rand.getRandomSeed()

-- Generate and print TOTP code from secret
local otp = libotp.totp.generate(seed)
print("Your TOTP code is: " .. otp)

-- Get TOTP code from user and validate it
write("Enter TOTP code: ")

if libotp.totp.check(read(), seed) then
  print("OTP is correct! :D")
else
  print("OTP is incorrect :(")
end
```
