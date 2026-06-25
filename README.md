# solana-address-codec

Encode and decode Solana wallet addresses using base58. Zero dependencies beyond base58-core.

## Install

    npm install solana-address-codec

## Usage

    import { encode, decode } from 'solana-address-codec';
    const address = encode(publicKeyBytes);
    const bytes = decode(address);

Also works with SPL token addresses, PDA addresses, and any base58-encoded Solana key.

## API

Same as base58-core: https://github.com/opensource-crypto/base58-core

## License

MIT
