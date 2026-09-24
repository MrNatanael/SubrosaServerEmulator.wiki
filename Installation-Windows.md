# Windows Installation

Follow the steps below to set up the Sub Rosa client or dedicated server on Windows.

## 1. Download the Files

Go to the [Releases](https://github.com/MrNatanael/SubrosaServerEmulator/releases) page and download:

* `WSOCK32.dll`
* `intercept.cfg`

## 2. Install the Files

Move both files into the directory containing `subrosa.exe` or `subrosadedicated.exe`.

For example:

```text
C:\Path\To\Subrosa\
├── subrosa.exe
├── subrosadedicated.exe
├── WSOCK32.dll
└── intercept.cfg
```

## 3. Configure the Intercept

Configure `intercept.cfg` according to the [Intercept Configuration](Installation-Intercept-Configuration) guide.

## 4. Launch the Client

To **play**, run:

```text
subrosa.exe
```

## 5. Launch the Dedicated Server

To **host a server**, run:

```text
subrosadedicated.exe
```
