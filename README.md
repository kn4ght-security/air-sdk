Air SDK

Official SDK and macro compatibility library for Air Obfuscator.

Air SDK provides development-time compatibility functions for scripts using Air Obfuscator macros.

Features

- AR macro compatibility
- Development-time macro fallbacks
- Attribute compatibility
- Lua development support

Installation

Download ""ar-sdk.lua"" (./ar-sdk.lua) from this repository.

Usage

Load the SDK before your script during development:

if not AR_OBFUSCATED then
    -- Load your local SDK here
end

Supported Macros

Macro| Description
AR_OBFUSCATED| Obfuscation status
AR_LINE| Source line information
AR_ENCSTR| String macro compatibility
AR_EVAL| Compile-time evaluation handled by the Air compiler

Repository Structure

air-sdk/
├── ar-sdk.lua
├── README.md
└── LICENSE

Important

The SDK is a development compatibility layer.

Actual compile-time macro processing and evaluation are handled by the Air Obfuscator compiler, not by this hosted SDK.

License

See "LICENSE" (./LICENSE) for usage and redistribution terms.

---

Air Obfuscator SDK
Developed for the Air Obfuscator project.
