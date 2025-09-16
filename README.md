# CODESYS AES-128 (CBC and CCM)

This repository contains a CODESYS project implementing AES-128 primitives and modes:

- AES-128 in CBC mode (`FB_AES128_CBC`)
- AES-128 CCM (AEAD) (`FB_AES128_CCM`)
- Supporting AES primitives (key expansion, encrypt block using round keys)
- Precomputed AES T-tables and decryption tables in global variables

The project is provided as a CODESYS project file which compiles the Structured Text sources into a binary project.

## Project file

- `AES-128_Test1.project` — CODESYS project including all POUs and GVLs

Open it with your installed CODESYS IDE.

## Notes

- CBC mode provides confidentiality only. Prefer CCM for authenticated encryption (AEAD), as used in KNX Secure.
- Nonce/IV management is the caller's responsibility (unique and unpredictable as appropriate).
- T-tables and decryption tables are defined as UDINT arrays and used by both CBC/CCM implementations.

## Acknowledgments

This implementation took inspiration from the AES-128 CBC header by halloweeks:

- https://github.com/halloweeks/AES-128-CBC/blob/main/AES_128_CBC.h

## License

This project is licensed under the MIT License. See `LICENSE` for details.
