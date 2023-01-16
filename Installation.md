# Prerequisites
In order to use palera1n, you need:
1. checkm8 vulnerable iOS device on iOS 15.0-16.3 (A8X-A11)
2. Linux or macOS computer
    - Python 3 is required
3. iOS 15.0-16.3
4. A brain
    - Remember, this is mainly for developers.
5. Passcode disabled on A11
    - On iOS 16, if you EVER enabled a passcode on 16, you have to reset through the settings app/restore with a computer
    - The device **will not** boot jailbroken if it's enabled

# Install

## Pip package (stable)

1. Install palera1n with `pip install -U palera1n`

## Latest (possibly unstable)

1. Install palera1n with `pip install -U git+https://github.com/palera1n/py-rewrite`

## Poetry

1. Install Poetry with `pip install poetry`
2. Clone this repo with `git clone https://github.com/palera1n/py-rewrite && cd py-rewrite`
3. Install dependencies with `poetry install`