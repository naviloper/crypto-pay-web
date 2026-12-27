# web

Next.js apps for Crypto Pay:

- merchant panel — merchant UI, own origin
- admin panel — operator UI, separate auth and origin
- payment page — public checkout for one payment, own origin

Each app talks only to the platform API. None of them call the wallet, hold a seed, or import a signing library.

This repository currently holds this README. The Next.js apps are not scaffolded yet.
