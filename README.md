# QuantaCrack

**Live:** https://badprompts.pages.dev/quantacrack/

A very legit-looking SaaS that "decrypts" any hash, RSA key, elliptic curve or post-quantum ciphertext with frontier AI. It is satire of the late-2026 "an AI lab cracked RSA-2048" panic.

Paste something and it starts a real countdown to the actual time it would take to break it. That's 2^(security bits) at a claimed 1.2 × 10¹⁸ guesses per second, so anywhere from 10⁸ to 10⁵¹ years. Next to it, a hype meter climbs while progress stays at zero.

## What's in it

- 38 algorithms, from MD5 and bcrypt through RSA, secp256k1 and AES to ML-KEM, ML-DSA, Falcon, SPHINCS+ and McEliece, plus joke ones (ROT13 is Enterprise-only).
- Auto-detect, a live countdown, a progress bar with 50+ zeros, a rolling cluster log, and a timeline of your job against the heat death of the universe.
- Galactic Mode: 1000× faster for keys bigger than the universe, and slower for yours.
- An instant crack for weak passwords, done with a 1990s lookup table rather than AI.
- Share my progress (copies text only), an upsell ladder, and a cancel confirmation.
- `api/v1/keys/`: a fake raw-JSON API response.
- `abs/2612.04048/`: a hypeRxiv preprint parody, "Galactic Lattice Sieving via Vibes-Based Reduction".

## Privacy

Everything runs in the browser and nothing is sent anywhere. Saved jobs keep only the algorithm and the first 10 characters, in `localStorage`. If you paste something that looks like a private key, seed phrase, JWT or API key, it clears the field and warns you.

## Run locally

It is plain static files with no build step:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Deploy

It is served from the [badprompts](https://github.com/chipsforbeer/badprompts) Pages site. Copy these files (not `README.md`, `LICENSE` or `.git`) into `badprompts/quantacrack/` and redeploy badprompts. All paths are relative, so it works under `/quantacrack/`.

QuantaCrack is satire. It decrypts nothing, and the companies, quotes and benchmarks are made up. hypeRxiv is not affiliated with arXiv.
