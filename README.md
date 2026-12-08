# ACPI NBCI USRG Fix

A Linux DSDT override for the NVIDIA NBCI method exposed by ASUS PRIME H610I-PLUS D4 firmware. It fixes this ACPI namespace collision:

```text
ACPI BIOS Error (bug): Failure creating named object [\_SB.PC00.PEG1.PEGP._DSM.USRG], AE_ALREADY_EXISTS
```

Verified on ASUS PRIME H610I-PLUS D4, BIOS **4007**, Intel Core i5-12400F, NVIDIA RTX 3060, and Arch Linux with kernel `7.3.7-zen1-1-zen`. Both an isolated test boot and the normal Limine Linux Zen entry loaded the override successfully. The regular Arch Linux entry was configured separately and has no recorded boot verification here.

Similar messages have been reported on other ASUS boards. Inspect the DSDT from the target machine before adapting the patch. The published reports establish a shared symptom. [ASUS Z790 report](https://rog-forum.asus.com/t5/intel-700-600-series/bios-1837-breaks-all-display-output-nvidia-igpu-on-ubuntu-test/m-p/1161376/highlight/true) · [ASUS B860-G report](https://forum.manjaro.org/t/asus-rog-strix-b860-g-gaming-wifi-manjaro-kde-installation/184118)

## Cause and fix

The serialized method `\_SB.PC00.PEG1.PEGP._DSM` handles NVIDIA NBCI UUID `d4a50b75-65c7-46f7-bfb7-41514cea0244`. Function `0x10` (`GETOBJBYTYPE`) creates two named fields in the request buffer. It returns the 162-byte `NBSH` if the word at byte offset 2 is `0x4452` and the four bits starting at bit offset 12 are zero. On either mismatch it reaches the end of `While (One)` and executes `CreateWordField (..., USRG)` again. A method-created namespace object lives until the invocation exits, so the second creation fails. [NVIDIA function definitions](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/main/src/common/inc/nbci.h) · [ACPI ASL reference](https://uefi.org/specs/ACPI/6.6/19_ASL_Reference.html) · [ACPICA field creation](https://github.com/acpica/acpica/blob/master/source/components/dispatcher/dsfield.c)

The [patch](patches/prime-h610i-plus-d4-bios-4007.patch) ends the mismatch path with `Return (Buffer (0x04) { 0x03, 0x00, 0x00, 0x80 })`. The little-endian value `0x80000003` is the invalid-parameter status recognized by NVIDIA's published code. The patch also increments the DSDT OEM Revision from `0x01072009` to `0x0107200A` so Linux selects the override. [NVIDIA error definitions](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/main/src/common/inc/nvhybridacpi.h) · [Linux ACPI table override](https://docs.kernel.org/admin-guide/acpi/initrd_table_override.html)

## Build from your firmware dump

1. Dump your own DSDT and SSDTs with ACPICA tools and keep the originals. The reference DSDT has OEM ID `ALASKA`, OEM Table ID `A M I` with its original padding, and SHA-256 `8f25759f7d58cf40608e12d7bcf6a0c5d92316cdf3d95e5631a1a5430c992ba2`.
2. Disassemble the DSDT with `iasl`. Use the matching SSDTs as external references as needed and inspect the target method. For the reference dump, save a separate copy as `dsdt.dsl`. From this repository, with that copy in the working directory, run:

   ```sh
   patch --dry-run --fuzz=0 dsdt.dsl patches/prime-h610i-plus-d4-bios-4007.patch
   patch --fuzz=0 dsdt.dsl patches/prime-h610i-plus-d4-bios-4007.patch
   iasl dsdt.dsl
   ```

   Use the diff as a reference for a manual edit if the dry run fails. For another dump, verify the UUID, function, field offsets, return paths, and OEM revision against that dump. Stop if compilation reports errors.
3. Validate the AML before booting. With the original and patched DSDT, use the same SSDTs and call the method using `acpiexec -di`. For example, with the DSDT at `dsdt.aml` and matching SSDTs copied under `ssdts/` with an `.aml` extension:

   ```sh
   acpiexec -di -b 'evaluate \_SB.PC00.PEG1.PEGP._DSM (75 0B A5 D4 C7 65 F7 46 BF B7 41 51 4C EA 02 44) 0 0x10 (00 00 52 44)' dsdt.aml ssdts/*.aml
   ```

   Repeat with the cases below. Check the returned bytes, including a repeated valid request after the mismatches. On the tested machine both runs loaded the same 19 SSDTs.

   | Function and request buffer | Original AML | Patched AML |
   | --- | --- | --- |
   | `0`, `00` | `21 00 11 00` | Same bytes |
   | `0x10`, `00 00 52 44` | 162-byte `NBSH` | Same bytes before and after invalid requests |
   | `0x10`, `00 00 00 00` | `AE_ALREADY_EXISTS` | `03 00 00 80` |
   | `0x10`, `00 10 52 44` | `AE_ALREADY_EXISTS` | `03 00 00 80` |
   | `0x10`, `00 00 52` | `AE_AML_BUFFER_LIMIT` | Same error |

## Test a boot

Build the early, uncompressed `newc` archive in a separate staging directory:

```sh
mkdir -p staging/kernel/firmware/acpi
cp dsdt.aml staging/kernel/firmware/acpi/DSDT.aml
(cd staging && printf '%s\n' kernel/firmware/acpi/DSDT.aml | cpio -o -H newc) > acpi-override.cpio
cpio -it < acpi-override.cpio
```

Use a kernel with `CONFIG_ACPI_TABLE_UPGRADE=y`. Kernel lockdown may reject the override. On Limine, use a separate test entry with `protocol: linux`, the same kernel and arguments, and an additional `module_path` for the CPIO before the compressed initramfs. Preserve existing microcode loading. If Limine checks file hashes, include the new archive's BLAKE2b digest (`b2sum acpi-override.cpio`) and follow your existing config enrollment and signing procedure. Keep a known-good boot entry for rollback. [Linux early archive requirements](https://docs.kernel.org/admin-guide/acpi/initrd_table_override.html) · [Limine configuration](https://github.com/limine-bootloader/limine/blob/v12.x/CONFIG.md) · [Limine Secure Boot](https://github.com/limine-bootloader/limine/blob/v12.x/USAGE.md#secure-boot)

After boot, look for `Table Upgrade: override` for DSDT and check the targeted error in the full kernel journal:

```sh
journalctl -k -b -g 'Table Upgrade|_DSM.USRG|lockdown'
sudo cmp /sys/firmware/acpi/tables/DSDT dsdt.aml
```

On the verified boot, Linux reported OEM Revision `0107200A`, the active DSDT matched the compiled AML byte for byte, and the kernel journal had no `_DSM.USRG` or `AE_ALREADY_EXISTS` entries. A BIOS update may change the original method or the DSDT revision. Recheck against a fresh dump before reusing the override.

## Credits

This work was developed jointly by Sergey and OpenAI Codex. Sergey supplied the firmware dumps, provided access to the test machine, and performed the boot tests. Codex traced the AML control flow, prepared the patch, ran the offline regression checks, and documented the results.

## License

The original patch changes and documentation are available under the [MIT License](LICENSE). Firmware-derived ASL shown as context in the patch remains subject to its original terms.
