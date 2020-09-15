YubiCloud is a free service offered by Yubico for verifying YubiOTP tokens emitted by YubiKeys.

In order to communicate with the YubiCloud, you'll need an ID and a corresponding private key. A private key is used to sign and validate responses, and it is optional. An ID however, is **required**.

It is **strongly** recommend to get your own API key instead of using someone else's.

You'll need to own a YubiKey that is enrolled to YubiCloud in order to obtain an API key. All YubiKeys sold are already enrolled at the factory, unless you removed the default configuration that it came with.

## Getting an API key
1. Go to https://upgrade.yubico.com/getapikey/
2. Fill out the form as instructed. Have your YubiKey handy.
3. Save your private key in a safe place and use it with libotp!