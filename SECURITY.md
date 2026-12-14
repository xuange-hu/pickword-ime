# Security Policy

## Reporting a vulnerability in PickWord IME

Open a [GitHub security advisory](https://github.com/xuange-hu/pickword-ime/security/advisories/new) rather than a public issue. We aim to respond within 72 hours.

Threat model note: an input method sees everything you type. PickWord is offline-first with zero data upload; candidate suggestions are computed on device. If you find any component that transmits keystrokes, learned words or dictionary data off the device, that is a vulnerability - please report it.
