Touch ID is a fingerprint recognition feature introduced together with the iPhone 5s. All devices that support Touch ID (iPhone 5s or later, iPad mini 3 or later, iPad Air 2 or later) include a coprocessor called the Secure Enclave, which manages a number of security and encryption related features. Fingerprint data related to TouchID is stored inside the Secure Enclave and is not accessible by the OS or Apps. 

## Secure Enclave

> The Secure Enclave is a coprocessor fabricated in the Apple A7 or later A-series processor. It utilizes its own secure boot and personalized software update separate from the application processor. It provides all cryptographic operations for Data Protection key management and maintains the integrity of Data Protection even if the kernel has been compromised.

> The Secure Enclave uses encrypted memory and includes a hardware random number generator. Its microkernel is based on the L4 family, with modifications by Apple. Communication between the Secure Enclave and the application processor is isolated to an interrupt-driven mailbox and shared memory data buffers.

> Each Secure Enclave is provisioned during fabrication with its own UID (Unique ID) that is not accessible to other parts of the system and is not known to Apple. When the device starts up, an ephemeral key is created, entangled with its UID, and used to encrypt the Secure Enclave’s portion of the device’s memory space.

> Additionally, data that is saved to the file system by the Secure Enclave is encrypted with a key entangled with the UID and an anti-replay counter.

> The Secure Enclave is responsible for processing  fingerprint data from the Touch
> ID sensor, determining if there is a match against registered  fingerprints, and then enabling access or purchases on behalf of the user. Communication between the processor and the Touch ID sensor takes place over a serial peripheral interface bus. The processor forwards the data to the Secure Enclave but cannot read it. It’s encrypted and authenticated with a session key that is negotiated using the device’s shared key that is provisioned for the Touch ID sensor and the Secure Enclave. The session key exchange uses AES key wrapping with both sides providing a random key that establishes the session key and uses AES-CCM transport encryption.

from [https://www.apple.com/business/docs/iOS_Security_Guide.pdf](https://www.apple.com/business/docs/iOS_Security_Guide.pdf)

## Keychain
> Keychain items can also be protected with Touch ID, to be released by the Secured Enclave only by a  fingerprint match or the device passcode. App developers also have APIs to verify that a passcode has been set by the user and therefore able to authenticate or unlock keychain items using Touch ID.
> With iOS 9, developers can require that Touch ID API operations don’t fall back to an application password or the device passcode. Along with the ability to retrieve a representation of the state of enrolled fingers, this allows Touch ID to be used as a second factor in security sensitive apps.

from [https://www.apple.com/business/docs/iOS_Security_Guide.pdf](https://www.apple.com/business/docs/iOS_Security_Guide.pdf)

## Tiqr

With the new features introduced in iOS 9, Touch ID could be used to store the _secret_ in a way that is only accessible when the user authenticates using the fingerprint reader. This effectively replaces the PIN that is currently used to encrypt the _secret_ with one of the registered fingertips of the user.

## More information
[https://support.apple.com/en-us/HT204587](https://support.apple.com/en-us/HT204587)