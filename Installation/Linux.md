# Linux Installation

Follow the steps below to set up the Sub Rosa client or dedicated server on Linux.

## 1. Download the Files

Go to the [Releases](https://github.com/MrNatanael/SubrosaServerEmulator/releases) page and download:

* `hook.so`
* `intercept.cfg`

## 2. Install the Files

Move both files into the directory containing `subrosa.x64` or `subrosadedicated.x64`.

For example:

```text
/path/to/subrosa/
├── subrosa.x64
├── subrosadedicated.x64
├── hook.so
└── intercept.cfg
```

## 3. Configure the Intercept

Configure `intercept.cfg` according to the [Intercept Configuration](Installation/Intercept-Configuration) guide.

## 4. Launch the Client

To **play**, run:

```bash
LD_PRELOAD=/absolute/path/to/subrosa/hook.so /absolute/path/to/subrosa/subrosa.x64
```

## 5. Launch the Dedicated Server

To **host a server**, run:

```bash
LD_PRELOAD=/absolute/path/to/subrosa/hook.so /absolute/path/to/subrosa/subrosadedicated.x64
```
