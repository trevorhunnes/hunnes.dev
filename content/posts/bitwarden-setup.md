+++
title = "Bitwarden Setup"
date = 2026-12-27
draft = false
+++
<!-- # Steps for setting up bitawrden -->

## Account set up

- Download [Security Readiness Kit](https://start.bitwarden.com/hubfs/PDF/bitwarden-security-readiness-kit.pdf)
  - Make sure to fill out form as we go

- Make a [Strong Master Password](https://bitwarden.com/help/master-password/)
  - use [Diceware](https://diceware.dmuth.org/) to generate a four word password
  - [Long Passwords are better than complex passwords](https://auth0.com/blog/dont-pass-on-the-new-nist-password-guidelines/#2--Eliminate-Periodic-Resets)

- Set up MFA(Multi Factor Authentication) with an auth app you already have
  - “something you know” (like a password)
  - “something you have” (like a phone)
  - “something you are” (like a fingerprint)
  - Can set up [Yubi](https://www.yubico.com/product/yubikey-5c-nfc/?gadstype=pmaxecom)
  key later if desired.

- Family Orginizatio
  - Would we want to all be in the family organization
  - Who would want to admin it
  - $47.88 Yearly
  - Can set up emergency sharing so a trusted family member can access secured
  acounts in an emergency.

- Start with generating strong passwords for high risk accounts
  - email
  - bank/financial
  - disable browser and apple autofill

- Updated less important passwords as you use them

## Logging in vs unlocking

- Logging in **Always** requires the master password and a trusted device

- Unlocking can be done via pin or bio metrics

>[!Note]
> Logging in downloads encrypted data from the bitwarden server
> that is then decrypted localy on your disk. Bitwarden never sees
> your decypted passwords
>
> Unlocking grants access to informtaion already stored localy on your
> disk. You do not need to be connected to the internet to unlock.
