# GeoShift Free releases

This repository only holds the signed release files of GeoShift Free. The source code is private.

- Get GeoShift Free from the GeoShift website, never from a link in an email, a message or a pop-up.
- GeoShift never asks you to paste a command you got from an email or a pop-up.

## How the releases are protected

- Every release comes with a manifest signed by an update key that is kept offline. The key is never stored on GitHub or on the website, and GeoShift Free ignores anything that isn't signed with it.
- The download's size and SHA-256 must match the signed manifest before anything is unpacked, and the program inside must match its own signed fingerprint every time it starts.
- Versions only go up, so an older release can't be replayed.
- Releases here are immutable: once published, their files can't be changed or swapped.

## Reporting a security problem

Use **Report a vulnerability** under this repository's **Security** tab. Please don't post security problems in public.
