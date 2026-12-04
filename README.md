# IIS Crypto — Windows Server TLS/SSL, Cipher Suite & SChannel Hardening Tool



**IIS Crypto** is a free, zero-installation **Windows Server security hardening utility** designed to configure **TLS/SSL protocols, cipher suites, hashing algorithms, and key exchange mechanisms** inside the Windows **SChannel** cryptographic provider. Built for system administrators, DevSecOps engineers, and IIS web server operators, it eliminates legacy vulnerabilities (`SSL 3.0`, `TLS 1.0/1.1`, `RC4`, `3DES`, `MD5`) and achieves **A+ SSL Labs grades** and **PCI DSS 4.0 compliance** without manual registry editing.

[Architecture](#schannel-hardening-architecture) • [Security Templates](#built-in-security-presets) • [CLI Automation (`iiscryptocli`)](#command-line-automation-iiscryptocliexe) • [Custom Templates](#custom-ictpl-template-deployment) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### SChannel Hardening Architecture

IIS Crypto provides a safe, deterministic interface over the Windows `SChannel` registry hives (`HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL`), enforcing cipher suite priority ordering via Windows Cryptography Next Generation (**CNG**):

```text
[ IIS Crypto (GUI / iiscryptocli.exe) ]              [ Windows SChannel & CNG Stack ]
  Selects Preset / Custom .ictpl Template              Registry & Group Policy Store
       │                                                         │
       ├── 1. Disables Legacy Protocols ────────────────────────►│ SSL 2.0 / 3.0, TLS 1.0 / 1.1 = Off
       ├── 2. Enables Modern Protocols (Client & Server) ───────►│ TLS 1.2 & TLS 1.3 = Enabled
       ├── 3. Strips Weak Ciphers & Hashes ─────────────────────►│ Disables RC4, DES, 3DES, NULL, MD5
       ├── 4. Sets Strong Key Exchange Minimums ────────────────►│ Diffie-Hellman / ECDH >= 2048-bit
       └── 5. Reorders CNG Cipher Suite Priority ───────────────►│ ECDHE-RSA / ECDSA AES-GCM First
```

---

### Built-In Security Presets

| Preset Template | Enabled Protocols | Security & Compliance Target |
| :--- | :--- | :--- |
| **`Best Practices`** | **TLS 1.2**, **TLS 1.3** | Recommended baseline for modern Windows Server (`2016–2025`), IIS, Exchange, and SQL Server. |
| **`PCI 3.2` / `PCI 4.0`** | **TLS 1.2**, **TLS 1.3** | Enforces strict payment card industry standards with zero weak fallback ciphers. |
| **`Strict`** | **TLS 1.2**, **TLS 1.3** | Maximum cryptographic hardening (AEAD-only `GCM` / `ChaCha20` suites, disables `SHA-1` & `RSA` key exchange). |
| **`FIPS 140-2 / 140-3`** | **TLS 1.2**, **TLS 1.3** | Restricts SChannel exclusively to NIST FIPS-validated algorithms. |
| **`Server Defaults`** | OS Default State | Reverts all SChannel registry keys back to clean out-of-the-box Windows defaults. |

---

### Command-Line Automation (`iiscryptocli.exe`)

Automate server hardening across fleets via **PowerShell**, **Ansible**, **SCCM**, or **Windows Golden Image (Packer)** pipelines using the standalone `iiscryptocli.exe` binary:

```cmd
:: 1. Apply the recommended "Best Practices" template silently and reboot immediately
iiscryptocli.exe /template best /reboot

:: 2. Apply the Strict cryptographic preset without rebooting yet
iiscryptocli.exe /template strict

:: 3. Apply a custom exported .ictpl security baseline across production web servers
iiscryptocli.exe /template "C:\Hardening\Corp-TLS13-Baseline.ictpl" /reboot

:: 4. Backup current SChannel registry configuration before applying changes
iiscryptocli.exe /backup "C:\Backups\SChannel-PreHardening.reg"

:: 5. Revert SChannel settings back to default Windows Server state
iiscryptocli.exe /template default /reboot
```

---

### Custom `.ictpl` Template Deployment

1. Launch `IISCrypto.exe` on a reference server and fine-tune protocols, cipher suites, and Diffie-Hellman key sizes.
2. Click **Save Template** to export a portable `.ictpl` XML profile.
3. Distribute and enforce the exact same cryptographic policy across all Windows servers using `iiscryptocli.exe /template custom.ictpl`.

---

### Troubleshooting & FAQ

**Do changes made by IIS Crypto take effect immediately without a reboot?**
No. Windows reads `SChannel` protocol and cipher suite registry settings during kernel/LSA initialization. You **must reboot Windows** (or pass `/reboot` to `iiscryptocli.exe`) for updated TLS settings to become active.

**Why did SQL Server, RDP, or legacy .NET Framework apps stop connecting after disabling `TLS 1.0` / `TLS 1.1`?**
Older .NET Framework (`3.5` / `4.5`) applications default to `TLS 1.0` unless strong cryptography (`SchUseStrongCrypto`) is enabled in the registry, and older SQL Server builds require updated ODBC/OLE DB drivers supporting `TLS 1.2`.

**How do I resolve the `Weak Diffie-Hellman (Logjam)` warning on SSL Labs?**
Apply the **Best Practices** or **Strict** template in IIS Crypto, which automatically sets `ClientMinKeyBitLength` and `ServerMinKeyBitLength` to **2048 bits** under `SCHANNEL\KeyExchangeAlgorithms\Diffie-Hellman`.

---

> **Search Keywords & Related Topics:** `IIS Crypto` • `iiscryptocli.exe` • `Windows Server TLS Hardening` • `Disable TLS 1.0 TLS 1.1 Windows Server` • `SChannel Registry Tool` • `SSL Labs A+ IIS` • `Cipher Suite Ordering Windows` • `PCI DSS 4.0 Windows Server` • `Enable TLS 1.3 Windows Server 2022 2025` • `Nartac IIS Crypto CLI` • `DevSecOps Windows Hardening`
