Welcome to the CoreID wiki!

Andrew got signing and verification working with the BitCoin Core code base today and we are thinking this will be forward for the signing app for now.

Andrew's suggestion is to create the app in a clean modular way such that it:
* Sends JSON data in a standard way to a port or API
* The signing and verification functions are totally modular behind that interface

This will also enable us to more easily implement Cale's API in a modular fashion.

I am provisioning a Media Lab provided VM server so Andrew has a machine is always on and accessible the same way which he work into the code base in a stable way.  

