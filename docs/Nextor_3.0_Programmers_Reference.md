# Nextor 3.0 Programmers Reference

## Index

[1. Introduction](#1-introduction)

[2. Changes in existing function calls](#2-changes-in-existing-function-calls)

[2.1. _STROUT (09h)](#21-_strout-09h)

[2.2. _BUFIN (0Ah)](#22-_bufin-0ah)

[2.3. _ALLOC (1Bh)](#23-_alloc-1bh)

[2.4. _RDABS (2Fh) and _WRABS (30h)](#24-_rdabs-2fh-and-_wrabs-30h)

[2.5. _DPARM (31h)](#25-_dparm-31h)

[2.6. _DEFER (64h)](#26-_defer-64h)

[2.7. _EXPLAIN (66h)](#27-_explain-66h)

[2.8. _FORMAT (67h)](#28-_format-67h)

[2.9. _DOSVER (6Fh)](#29-_dosver-6fh)

[2.9.1. Detecting Nextor in MSX-DOS 1 mode](#291-detecting-nextor-in-msx-dos-1-mode)

[3. New function calls](#3-new-function-calls)

[3.1. Get/set fast STROUT mode (_FOUT, 71h)](#31-getset-fast-strout-mode-_fout-71h)

[3.2. Print a zero-terminated string (_ZSTROUT, 72h)](#32-print-a-zero-terminated-string-_zstrout-72h)

[3.3. Read absolute sectors from drive (_RDDRV, 73h)](#33-read-absolute-sectors-from-drive-_rddrv-73h)

[3.4. Write absolute sectors to drive (_WRDRV, 74h)](#34-write-absolute-sectors-to-drive-_wrdrv-74h)

[3.5. Get/set reduced allocation information mode vector (_RALLOC, 75h)](#35-getset-reduced-allocation-information-mode-vector-_ralloc-75h)

[3.6. Get drive space information (_DSPACE, 76h)](#36-get-drive-space-information-_dspace-76h)

[3.7. Lock/unlock a drive, or get lock state for a drive (_LOCK, 77h)](#37-lockunlock-a-drive-or-get-lock-state-for-a-drive-_lock-77h)

[3.8. Get information about a device driver (_GDRVR, 78h)](#38-get-information-about-a-device-driver-_gdrvr-78h)

[3.9. Get information about a drive letter (_GDLI, 79h)](#39-get-information-about-a-drive-letter-_gdli-79h)

[3.10. Get information about a device partition (_GPART, 7Ah)](#310-get-information-about-a-device-partition-_gpart-7ah)

[3.11. Call a routine in a device driver (_CDRVR, 7Bh)](#311-call-a-routine-in-a-device-driver-_cdrvr-7bh)

[3.12. Map a drive letter to a driver and device (_MAPDRV, 7Ch)](#312-map-a-drive-letter-to-a-driver-and-device-_mapdrv-7ch)

[3.13. Enable or disable the Z80 access mode for a driver (_Z80MODE, 7Dh)](#313-enable-or-disable-the-z80-access-mode-for-a-driver-_z80mode-7dh)

[3.14. Get information for a cluster on a FAT drive (_GETCLUS, 7Eh)](#314-get-information-for-a-cluster-on-a-fat-drive-_getclus-7eh)

[3.15. Driver operations (_DRVRO, 7Fh)](#315-driver-operations-_drvro-7fh)

[3.16. Persistent storage operations (_PSOPS, 80h)](#316-persistent-storage-operations-_psops-80h)

[3.15.1. Initializing a driver loaded in RAM](#3151-initializing-a-driver-loaded-in-ram)

[3.15.2. Shutting down a driver loaded in RAM](#3152-shutting-down-a-driver-loaded-in-ram)

[4. New error codes](#4-new-error-codes)

[5. Extended mapper support routines](#5-extended-mapper-support-routines)

[5.1. CALL_MAP: Call a routine in a mapped RAM segment](#51-call_map-call-a-routine-in-a-mapped-ram-segment)

[5.2. RD_MAP: Read a byte from a RAM segment](#52-rd_map-read-a-byte-from-a-ram-segment)

[5.3. CALL_MAPI: Call a routine in a mapped RAM segment, with inline routine identification](#53-call_mapi-call-a-routine-in-a-mapped-ram-segment-with-inline-routine-identification)

[5.4. WR_MAP: Write a byte to a RAM segment](#54-wr_map-write-a-byte-to-a-ram-segment)

[5.5. The UNAPI RAM Helper discovery procedure](#55-the-unapi-ram-helper-discovery-procedure)

[5.6. Breaking change notice](#56-breaking-change-notice)

[6. Other features](#6-other-features)

[6.1. Correction of the ESC-Y escape sequence bug in STROUT function](#61-correction-of-the-esc-y-escape-sequence-bug-in-strout-function)

[6.2. Changing the NEXTOR.SYS version number](#62-changing-the-nextorsys-version-number)

[7. Nextor internals](#7-nextor-internals)

[7.1. One-time boot keys](#71-one-time-boot-keys)

[7.2. Disk emulation mode](#72-disk-emulation-mode)

[7.2.1. Disk emulation data file format](#721-disk-emulation-data-file-format)

[7.2.2. Entering disk emulation mode](#722-entering-disk-emulation-mode)

[7.2.3. Emulation flags](#723-emulation-flags)

[7.3. DOS environment load errors](#73-dos-environment-load-errors)

[7.4. Persistent storage](#74-persistent-storage)

[8. Development helpers](#8-development-helpers)

[8.1. The Nextor SDK](#81-the-nextor-sdk)

[8.2. The Docker development image](#82-the-docker-development-image)


## 1. Introduction

Nextor is an enhanced version of MSX-DOS 2, the disk operating system for MSX computers. It is based on MSX-DOS 2.31, with which it is 100% compatible.

This document provides a reference of the new features that Nextor adds to MSX-DOS 2 from a developer point of view (basically the new function calls provided, but also some other useful information). The development of device drivers for Nextor is not covered in this document; this topic has a separate document devoted to itself, _[Nextor 3.0 Driver Development Guide](Nextor_3.0_Driver_Development_Guide.md)_.

The reader of this document is assumed to have experience developing applications for MSX in general and for MSX-DOS 2 in particular (specifically, familiarity with the information covered by [chapter 3 of _MSX2 Technical Handbook_](https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Chapter3.md) and the _[MSX-DOS 2 Program Interface Specification](DOS2-PIS.TXT)_ and _[MSX-DOS 2 Function Codes Specification](DOS2-FCS.TXT)_ documents is assumed). Also, it is a good idea to get acquainted with Nextor by reading _[Nextor 3.0 User Manual](Nextor_3.0_User_Manual.md)_ prior to this document.

If you are already familiar with developing for Nextor 2 you may want to take a look at [what's new in Nextor 3](Nextor_3.0_Whats_New.md).

## 2. Changes in existing function calls

This section details what Nextor has changed in the function calls already existing in MSX-DOS 2. All the changes are non-breaking except a minor issue with 16 bit sector numbers in function `_DPARM`.

Only the changes introduced in Nextor are explained, the complete description of the functions is not provided here. See the _[MSX-DOS 2 Function Codes Specification](DOS2-FCS.TXT)_ document for more details on these function calls.

### 2.1. _STROUT (09h)

When the fast STROUT mode is enabled, the maximum printable string length is 511 characters; if the string is longer, only the first 511 characters will be printed. The fast STROUT mode is disabled by default, it must be explicitly enabled by using the new _FOUT function.

### 2.2. _BUFIN (0Ah)

The line editor of this function starts every line in overwrite mode, with the INS key toggling to insert mode. Starting at Nextor 3.0, if an environment item named `BUFINSERT` exists with value `ON` (case insensitive), the editor starts every line in insert mode instead; the INS key still toggles between the two modes, and the keys that clear the line being edited (ESC, CTRL-U and CTRL-X) restore the initial mode. The same applies to the `CON` device when it is read in ASCII mode, since it uses the same line editor.

The kernel checks this item when it is set or deleted (that is, in `_SENV`), not on every line input, so it can be set and removed at will; no other function is affected. See _[2.17. The BUFINSERT environment variable](Nextor_3.0_User_Manual.md#217-the-bufinsert-environment-variable)_ in the user manual.

### 2.3. _ALLOC (1Bh)

**Note:** This function call is deprecated. New Nextor-aware applications should use [the new `_DSPACE` function](#36-get-drive-space-information-_dspace-76h) instead.

When the reduced allocation information mode is enabled for a drive, this function will return a false total and/or free cluster count when necessary so that when multiplied by the sectors per cluster amount, the result will give 32MB or less when called for that drive. The reduced allocation information mode is disabled by default for all drives, it must be explicitly enabled for each desired drive by using the new `_RALLOC` function.

Moreover, starting at Nextor 2.0.3 the reduced allocation information mode can be turned into a zero allocation information mode by simply creating an environment item named `ZALLOC` with value `ON` (case insensitive). When this item exists, `_ALLOC` returns zero clusters free for all the drives in reduced allocation information mode.

### 2.4. _RDABS (2Fh) and _WRABS (30h)

**Note:** These function calls are deprecated. New Nextor-aware applications should use the new functions [_RDDRV](#33-read-absolute-sectors-from-drive-_rddrv-73h) and [_WRDRV](#34-write-absolute-sectors-to-drive-_wrdrv-74h) instead.

These functions will work only when the accessed drive contains a FAT12 filesystem. They will return a "Not a DOS disk" error when a drive containing a FAT16 filesystem or an unknown filesystem is accessed.

Strictly speaking, this is not a change from the behavior in MSX-DOS, since FAT12 was the only filesystem supported by that operating system. However, when a drive containing a FAT16 filesystem is read in MSX-DOS, its boot sector is mistaken for a FAT12 boot sector, and the functions succeed. In Nextor FAT16 filesystems are explicitly rejected by these functions; this is done on purpose to prevent programs that do low-level processing on drives assuming that they have a FAT12 filesystem (such as the original MSX-DOS 2 CHKDSK, or IMPROVE) from causing data corruption when accidentally run on these drives. Note that the CHKDSK supplied with Nextor 3 is FAT16 aware and uses the `_RDDRV`/`_WRDRV` functions instead.

The new [_RDDRV](#33-read-absolute-sectors-from-drive-_rddrv-73h) and [_WRDRV](#34-write-absolute-sectors-to-drive-_wrdrv-74h) functions, on the other hand, accept 32 bit sector numbers and allow access to any drive regardless of the contained filesystem.

### 2.5. _DPARM (31h)

This function now returns the total number of logical sectors as a 32 bit value at position +24..27 in the returned parameter block. Moreover, when this number is greater than 65535, the 16 bit sector count returned at position +9,10 will be zero.

Also, position +28 of the returned parameter block contains the filesystem type:

```
0: FAT12
1: FAT16
255: Other
```

Remember that Nextor can currently handle FAT12 and FAT16 filesystems only.

### 2.6. _DEFER (64h)

The parameters passed to the user routine in case of disk error are extended to support 32 bit sector numbers. In MSX-DOS 2, part of these parameters was as follows:

```
C:b3 - set if sector number is valid
DE = Sector number (if b3 of C is set)
```

In Nextor, these parameters are:

```
C:b3 - set if sector number is valid and fits in 16 bits (that is, b4 is set and HL=0)
C:b4 - set if sector number is valid
HL:DE = Sector number (if b4 of C is set)
```

### 2.7. _EXPLAIN (66h)

If an environment variable named `ERRLANG` exists with value `EN` (`SET ERRLANG=EN` from the command interpreter prompt), this function will return error messages in English even if the kanji mode is active (`CALL KANJI` from the BASIC interpreter). This feature is available since Nextor 2.0.4.

### 2.8. _FORMAT (67h)

This is the shape of this function in Nextor:

```
Entry:     A  = Choice number:
                00h = get choice string pointer
                      (deprecated, works on MSX-DOS drivers only)
                80h = get choice string into buffer
                01h..09h = do format with given choice
                FBh..FFh = new boot sector / quick format
           B  = Logical drive number
           HL = Pointer to working buffer area (if A=01h..09h)
           DE = Size of working buffer area (if A=01h..09h)
           HL = Pointer for the choice string (if A=80h)
           DE = Size of buffer for choice string (if A=80h, max 512)
Returns:    A = Error code
            B = Slot address of choice string (if A=0 on entry)
           HL = Pointer to choice string (if A=0 on entry)
```

MSX-DOS drivers provide the choice string hardcoded in ROM, but Nextor drivers that support floppy disks (and formatting them) return the choice string into a buffer in RAM. Option 80h is added for that and this is the recommended approach to get format choice strings for floppy disk drives (it works on drives mapped to MSX-DOS drivers too). The original 00h option will work for MSX-DOS drivers only (it will always return an `.IFORM` error for drives mapped to Nextor drivers) and is considered deprecated.

In MSX-DOS 2 this function accepts two special choice parameters, FFh and FEh, that do not actually format the disk but generate an MSX-DOS 2 boot sector, including the disk parameters, based on the media ID of the disk. This feature is used by the FIXDISK program to convert old MSX-DOS 1 disks into MSX-DOS 2 disks.

Nextor adds three new similar choice parameters:

* FDh: Assuming that the disk has a FAT12 or FAT16 filesystem with valid disk parameters on the boot sector (otherwise a "Not a DOS disk" error will be returned), a standard boot sector will be composed for the disk by (1) setting the manufacturer name as "NEXTOR", and (2) generating an extended block (byte 29h, plus volume ID, plus volume name, plus "FAT12" or "FAT16" mark). The disk parameters will not be modified. If the disk contains an extended block already, only the manufacturer name will be changed (thus maintaining the existing volume ID). This choice is useful for using the dirty disk flag feature on disks already formatted by another system.

* FCh: It is the same as FDh, but if the disk filesystem is FAT12, an MSX-DOS 2 boot sector (with the "VOL_ID" string) will be composed instead of a standard boot sector. If the disk filesystem is FAT16, this choice works the same way as FDh. This choice is useful if the disk is to be used on MSX-DOS 2 systems.

* FBh: Will perform a "quick format" on the disk, by simply clearing the FAT and root directory areas. As with the other two new choices, the disk must have a valid FAT12 or FAT16 boot sector, otherwise a "Not a DOS disk" error will be returned. 

When the disk is actually formatted (choice 1..9) in MSX-DOS 2 mode, an MSX-DOS 2 boot sector will be generated once the physical format completes.

Not all the choices are available on all the drives (an `.IFORM` error is returned otherwise):

* Choice 00h works for drives mapped to MSX-DOS drivers only.
* Choices 01h..09h work for drives mapped to MSX-DOS drivers and for drives mapped to floppy disk devices on Nextor drivers.
* Choices FEh and FFh work for the same drives as 01h..09h, and also for drives with a mounted file (a disk image).
* Choices FBh..FDh work for any drive with a FAT12 or FAT16 filesystem.

On drives mapped to Nextor drivers (including mounted files) the FEh and FFh choices keep the disk parameters already present in the boot sector, since Nextor drivers can't provide disk parameters for a media ID: if the boot sector doesn't contain valid disk parameters a "Not a DOS disk" error is returned, FEh leaves the boot sector unchanged, and FFh adds the MSX-DOS 2 boot code and volume id. On these drives FEh and FFh are available for FAT12 disks only (an `.IFORM` error is returned for FAT16 disks).

In MSX-DOS 1 mode this function behaves differently in a few aspects:

* The FBh..FFh choices are not available (they are passed to the driver as if they were regular format choice numbers, and will therefore just fail).

* Choice 00h acts as a "does this drive support formatting?" probe: it returns no error if the drive is mapped to an MSX-DOS driver or to a floppy disk device on a Nextor driver, and an `.IFORM` error otherwise. Use choice 80h to get the choice string, as in MSX-DOS 2 mode.

* After an actual format (choices 01h..09h) the disk keeps the MSX-DOS 1 compatible boot sector that is written as part of the format process (by the driver itself in the case of drives mapped to Nextor drivers, see _[4.6.6. Device query 6: Format a floppy disk device](Nextor_3.0_Driver_Development_Guide.md#466-device-query-6-format-a-floppy-disk-device)_); it is not converted into an MSX-DOS 2 boot sector.

See _[2.5. Support for floppy disks](Nextor_3.0_User_Manual.md#25-support-for-floppy-disks)_ in the user manual for details on support for floppy disks in Nextor.

### 2.9. _DOSVER (6Fh)

This function call has been expanded in order to allow applications to detect whether they are running MSX-DOS 2 or Nextor (both in Normal or MSX-DOS 1 mode), while at the same time still working for applications that expect the operating system to be MSX-DOS.

The procedure for detecting Nextor is as follows. The application must invoke the _DOSVER function with the following “magic numbers” as input parameters:

```
B = 5Ah
HL = 1234h
DE = ABCDh
IX = 0
```

When the operating system is MSX-DOS 2, then this function call will return IX = 0 (since MSX-DOS does not modify the IX and IY registers unless they return a result, and no result is returned in these registers by this function). When running Nextor and the magic numbers are NOT supplied, the function call will return IX and IY unmodified as well, to maintain compatibility with MSX-DOS 2.

When the operating system is Nextor and the magic numbers are provided, then the following information is returned:

```
B = Emulated MSX-DOS kernel major version number (always 2)
C = Emulated MSX-DOS kernel minor version number (always 31h)
D = NEXTOR.SYS major version number in BCD format
E = NEXTOR.SYS minor version number in BCD format
HL = Address of an operating system descriptive string in kernel ROM
IXh = 1
IXl = Nextor major version number (2-15)
IYh = Nextor secondary version number (0-15)
IYl = Nextor revision number (0-255)
```

The procedure for detecting the operating system for Nextor aware applications is then as follows:

1.  Call the DOSVER function with the magic numbers set.
2.  If there is an error (A<>0) then the operating system is neither MSX-DOS nor Nextor.
3.  If B<2 then the operating system is MSX-DOS 1.
4.  If IX is 0 then the operating system is MSX-DOS 2. Look at registers B and C for the version number.
5.  If IXh is 1 then the operating system is Nextor. Look at registers IXl, IYh and IYl for the version number.
6.  If IXh is neither 0 nor 1 then the operating system is neither MSX-DOS nor Nextor.

The value returned in HL is a pointer to a zero-terminated printable string that describes the operating system running, for example "Nextor kernel version 3.0". The string resides in the kernel master slot (slot number is available at 0F348h) and can be read via standard RDSLT calls.

#### 2.9.1. Detecting Nextor in MSX-DOS 1 mode

The `DOSVER` function has been made available in MSX-DOS 1 mode, so you can detect Nextor in this mode.

The results of the `DOSVER` function when invoked in MSX-DOS 1 mode are the same returned in normal mode, except that BC=0100h and no meaningful value is returned in HL. However, since the function can be called via the 0F37Dh hook only (see _[3. New function calls](#3-new-function-calls)_), index registers get corrupted, therefore the "check that IX=0" method can't be used to detect Nextor. Instead, `DOSVER` will return A=1 when run in MSX-DOS 1 mode.

Therefore, if your application can work in MSX-DOS 1 mode but you still want to know if you are running in Nextor or in an old MSX-DOS 1 kernel, the detection procedure is as follows:

1.  Set the magic numbers as in the normal mode detection case.
2.  Call the `DOSVER` function via the F37Dh entry point. Do NOT use the 0005h entry point.
3.  If A=1, B=1 and IXh=1, then you are running Nextor in MSX-DOS 1 mode. Look at registers IXl, IYh and IYl for the Nextor version number.
4.  Otherwise, follow the procedure for the normal mode, as described in the previous section.

## 3. New function calls

This section details the new function calls introduced by Nextor. These are invoked the same way as the existing MSX-DOS calls, by setting the function number in register C and calling address 0005h or F37Dh. The specified short name for each function (for example `_FOUT`) is the suggested name for referring to the function call in code, and is also the name used in [the Nextor SDK](#81-the-nextor-sdk) and for function cross references in this manual.

Some of the new function calls can be invoked in MSX-DOS 1 mode as well; in the current version, these functions are [_GDRVR](#38-get-information-about-a-device-driver-_gdrvr-78h), [_GPART](#310-get-information-about-a-device-partition-_gpart-7ah), [_CDRVR](#311-call-a-routine-in-a-device-driver-_cdrvr-7bh), [_GDLI](#39-get-information-about-a-drive-letter-_gdli-79h), [_MAPDRV](#312-map-a-drive-letter-to-a-driver-and-device-_mapdrv-7ch) (with the restrictions explained in the corresponding section), [_PSOPS](#316-persistent-storage-operations-_psops-80h) and [_FORMAT](#28-_format-67h) (with the differences explained in the corresponding section). Also, the _DOSVER function behaves specially in this mode (see _[2.9.1. Detecting Nextor in MSX-DOS 1 mode](#291-detecting-nextor-in-msx-dos-1-mode)_). When invoked in MSX-DOS 1 mode, all the new Nextor function calls have the following restrictions:

* They must be called by using the F37Dh entry point. The 0005h entry point is not supported, since there is no special version of `MSXDOS.SYS` for Nextor.

* When data is exchanged with the invoking application program by using a buffer in RAM, the buffer cannot be in page 1 (addresses 4000h-7FFFh).

Additional restrictions apply for some of the functions. See the functions descriptions for more details.

### 3.1. Get/set fast STROUT mode (_FOUT, 71h)

```
Parameters:  C = 71H (_FOUT)
             A =  00H => get fast STROUT mode
                  01H => set fast STROUT mode
             B =  00H => disable (only if A=01H)
                  FFH => enable (only if A=01H)

Results:     A = Error
             B = Current fast STROUT mode
```

This function enables or disables the fast STROUT mode. When enabled, the `_STROUT` and `_ZSTROUT` functions will work faster, but the maximum printable string length will be 511 characters; if the string is longer, only the first 511 characters will be printed.

### 3.2. Print a zero-terminated string (_ZSTROUT, 72h)

```
Parameters:  C = 72H (_ZSTROUT)
             DE = Address of string

Results:     A = 0 (never returns an error)
```

Prints on the screen the string pointed by DE, the string must be terminated with a zero character. This function is affected by the fast STROUT mode.

### 3.3. Read absolute sectors from drive (_RDDRV, 73h)

```
Parameters:  C = 73H (_RDDRV)
             A = Drive number (0=A: etc.)
             B = Number of sectors to read
             HL:DE = Sector number

Results:     A = Error code (0=> no error)
```

This function reads sectors directly from a drive. Unlike `_RDABS`, this function is able to read sectors regardless of the filesystem viewed through the drive (FAT12, FAT16 or an unknown filesystem), and even when there is no filesystem at all.

The sectors will be read to the current disk transfer address. Any disk error will be reported by the system in the usual way.

### 3.4. Write absolute sectors to drive (_WRDRV, 74h)

```
Parameters:  C = 74H (_WRDRV)
             A = Drive number (0=A: etc.)
             B = Number of sectors to write
             HL:DE = Sector number

Results:     A = Error code (0=> no error)
```

This function writes sectors directly to a drive. Unlike `_WRABS`, this function is able to write sectors regardless of the filesystem viewed through the drive (FAT12, FAT16 or an unknown filesystem), and even when there is no filesystem at all.

The sectors will be written from the current disk transfer address. Any disk error will be reported by the system in the usual way.

### 3.5. Get/set reduced allocation information mode vector (_RALLOC, 75h)

```
Parameters:  C = 75H (_RALLOC)
             A =  00H => get current vector
                  01H => set vector
             HL = new vector (only if A=01H)

Results:     A = 0 (never returns an error)
             HL = Current vector
```

This function obtains or sets the reduced allocation information mode vector. The vector assigns one bit for each drive; bit 0 of L is for A:, bit 1 of L is for B:, etc. This bit is 1 if the reduced allocation mode is currently enabled (when getting vector) or to be enabled (when setting vector) for the drive, 0 when the mode is disabled or to be disabled.

### 3.6. Get drive space information (_DSPACE, 76h)

```
Parameters:  C = 76H (_DSPACE)
             E = drive number (0 = default, 1 = A:, etc)
             A =  00H => get free space
                  01H => get total space

Results:     A = error code
             HL:DE = space in kilobytes
             BC = extra space in bytes
```

This function returns the total or free space for a drive. The space information in HL:DE is always returned in Kilobytes, regardless of the type and the cluster size of the filesystem mapped to the drive.

The "extra space in bytes" result will be different from zero only when the minimum allocation unit of the drive is not a whole number of kilobytes. In case of FAT drives, it will be non-zero (specifically, it will be 512) only when the drive uses one sector per cluster and the cluster count is odd. For example, for a drive having one sector per cluster and 15 free clusters, this function will return HL=0, DE=7 and BC=512 when called with A=0 for that drive.

The total space returned by this function is always real. The free space returned is also real even if the drive has the reduced allocation information mode active; however, if the drive has the zero allocation information mode active, then the free space returned will be zero.

### 3.7. Lock/unlock a drive, or get lock state for a drive (_LOCK, 77h)

```
Parameters:  C = 77H (_LOCK)
             E = physical drive (0=A:, 1=B:, etc)
             A =  00H => get lock status
                  01H => set lock status
             B =  00H => unlock drive (only if A=01H)
                  FFH => lock drive (only if A=01H)

Results:     A = Error code
             B = Current lock status, same as input
```

This function locks or unlocks a drive, or gets the current lock state for a drive. When a drive is locked, Nextor will assume that the media on that drive will never be changed, and therefore will never ask the associated driver for media change status; thus resulting in an overall increase in media access speed. This is useful when using removable devices, such as multimedia cards, as the main storage device.

In order to be locked, the drive must be mapped to a valid filesystem (that is, the drive must be accessible); otherwise an error will be returned and the drive will not be locked.

Once a drive is locked, any disk error that is aborted will automatically unlock the drive.

Locking and unlocking operations cause all the buffers for the drive to be flushed and invalidated. Also, cached disk parameters for the media are deleted so the next access to the media will re-read them.

It is possible to lock non-removable devices associated to Nextor drivers, however it makes no sense to do that, since Nextor will never ask for media change status for this kind of device.

The locking feature must be used with care. Changing the device of a locked drive without first unlocking it may result in data corruption, both in the original (locked) media and in the newly inserted media.

### 3.8. Get information about a device driver (_GDRVR, 78h)

```
Parameters:  C = 78H (_GDRVR)
             A = Driver index, or 0 to specify slot and segment
                 Bit 7 is the extended driver name flag
             D = Driver slot number (only if A=0)
             E = Driver segment number, FFh for drivers in ROM
                 (only if A=0)
             HL = Pointer to 64 byte data buffer

Results:     A = Error code
             HL = Filled with data about driver
```

Returns information about a device driver present in the system. This function works in MSX-DOS 1 mode.

The device driver can be specified by index or by slot and segment number pair. To specify the driver by index, set the index number (starting at 1) in register A; the slot and segment numbers for the driver are returned in the data buffer together with other driver information. This is useful to discover which drivers are present in the system.

If you know already the slot and segment numbers of the driver you want to gather information about, set these parameters in registers D and E, and set A=0. The slot and segment numbers are returned anyway in the data buffer, as in the case of specifying a driver index.

An `.IDRVR` error will be returned if there is no driver associated to the specified index, or if there is no driver with the specified slot and segment pair. There is no way to know in advance how many drivers are present in the system, so to discover all the drivers this function must be invoked several times, starting with driver index 1 and increasing the index number until an `.IDRVR` error is obtained.

The information returned in the data buffer is as follows:

```
+0: Driver slot number
+1: Driver segment number,
    FFh if the driver is embedded within a Nextor
    or MSX-DOS kernel ROM
+2: Number of drive letters assigned to this driver at boot time
+3: First drive letter assigned to this driver at boot time (A:=0, etc), 
    unused if no drives are assigned at boot time
+4: Driver flags:
    bit 7: 1 => the driver is a Nextor driver
           0 => the driver is an MSX-DOS driver
                (embedded within an MSX-DOS kernel ROM)
    bits 6-3: Unused, always zero
    bit 2: Always 1 (was "the driver implements the DRV_CONFIG routine" in Nextor 2)
    bit 1: Unused, always zero
    bit 0: Always 1 (was "device-based driver" in Nextor 2)
+5: Driver main version number
+6: Driver secondary version number
+7: Driver revision number

If the extended driver name flag is 0:

+8: Driver name, left justified, padded with spaces (32 bytes)
+40-+63: Always zero

If the extended driver name flag is 1:

+8-+63: Driver name, zero-terminated
```

In the case of MSX-DOS drivers, the driver flags byte is always zero, and no information about driver version number or driver name is returned.

For Nextor 3 drivers, bits 0 and 2 of the driver flags will always be returned as set. These bits reflect Nextor 2 concepts that no longer apply: in Nextor 2 a driver could be "drive-based" or "device-based" (all Nextor 3 drivers follow the model that was called "device-based"), and could optionally implement a `DRV_CONFIG` routine (which doesn't exist in Nextor 3); both bits are kept always set for compatibility with existing applications.

In Nextor 2 a driver name was at most 32 characters long, but in Nextor 3 it can be up to 255 bytes. The "extended driver name flag" determines how the driver name is returned:

- If not set: if the driver name has 32 characters or less, its name is returned padded with spaces to the right up to 32 characters; otherwise, only the first 32 characters are returned (Nextor 2 compatible format).
- If set: the full name of the driver is returned if it has 55 characters or less, zero-terminated; otherwise, the first 55 characters of the driver name, plus a terminating zero.

There's no way to know if the driver name returned by this function call is truncated (longer than 32 or 55 characters depending on the extended driver name flag value used). If you need to retrieve the full driver name you should use [_CDRVR](#311-call-a-routine-in-a-device-driver-_cdrvr-7bh) to invoke the "get driver information string" driver query directly on the driver; see _[4.5.2. Driver query 2: Get driver information string](Nextor_3.0_Driver_Development_Guide.md#452-driver-query-2-get-driver-information-string)_ in the Nextor 3.0 Driver Development Guide for the details about this query.


### 3.9. Get information about a drive letter (_GDLI, 79h)

```
Parameters:  C = 79H (_GDLI)
             A = physical drive (0=A:, 1=B:, etc)
             HL = Pointer to 64 byte data buffer

Results:     A  = Error code
             HL = Filled with data about the drive
```

Returns information about a given drive letter. This function works in MSX-DOS 1 mode.

The information returned in the data buffer is as follows:

```
+0: Drive status
    0: Unassigned
    1: Assigned to a storage device attached to a Nextor or MSX-DOS driver
    2: Unused
    3: A file is mounted in the drive
    4: Assigned to the RAM disk (all other fields will be zero)
    5: Assigned to a ghost drive    
+1: Driver slot number
+2: Driver segment number,
    FFh if the driver is embedded within a Nextor 
    or MSX-DOS kernel ROM
+3: Relative drive number within the driver 
    (for legacy MSX-DOS drivers only; FFh for Nextor drivers)
+4: Device index (for Nextor drivers only; 0 for MSX-DOS drivers)
+5: Always 1 for Nextor drivers (was "LUN index" in Nextor 2);
    always 0 for MSX-DOS drivers.
+6..+9: First device sector number (for Nextor drivers only;
        always zero for MSX-DOS drivers)
+10..+63: Reserved (currently always zero)
```

If a file is mounted in the drive (status byte is 3), the information returned in the data buffer is instead as follows:

```
+1: Drive where the mounted file is located (0 = A:, etc)
+2: Flags:
    bit 0: mount mode, 0 = read and write, 1 = read-only
+3: Always 0
+4: Filename in printable format (up to 12 characters, plus a terminating zero)
+17: Start cluster of the file, 2 bytes (0 if not available)
+19: Start sector of the file, 4 bytes (0 if not available)
```

If the drive is assigned to a ghost drive (status byte is 5), the information returned in the data buffer is instead as follows:

```
+1: Main drive that's being ghosted (0 = A:, etc)
```

If a drive number larger than the maximum drive number supported by the system is specified, an `.IDRV` error will be returned. Note that if a drive number is specified which is legal in Nextor, but is currently not assigned to any driver, then no error will be returned, but an empty information block will be returned (the drive status byte should be checked).

The "first device sector number" is the absolute device sector number that is treated as the first logical sector for the drive; usually it is either the starting sector of a device partition, or the device absolute sector zero, if the device has no partitions. Note that you can't test this value against zero to check whether the drive is assigned to a block device on a Nextor driver or not (use the “drive status” field for this purpose).

A drive can also be attached to a device with no partition assigned yet: this happens at boot time for removable devices that are offline and for devices that don't hold any mappable filesystem (a partition is then searched automatically on each access to the drive until one is found), and also when [the `_MAPDRV` function](#312-map-a-drive-letter-to-a-driver-and-device-_mapdrv-7ch) is used to map a drive to its default value if the chosen device has no mappable filesystem. For such drives the "first device sector number" field contains the special value FFFFFFFFh, which doesn't represent an actual device sector number.

The "start cluster" and "start sector" fields for mounted files were introduced in Nextor 2.1.1. Currently, they will always contain meaningful information, but in future versions of Nextor this might not be true (because non-FAT filesystems with no concept of "clusters" get supported, or for any other reason) and in these cases the fields will have a value of zero. These fields will also be returned as zero in versions of Nextor older than 2.1.1, therefore application programs using this function call should always verify that the values of these fields are non-zero before using them.

When a drive is assigned to a "ghost drive", the corresponding main drive is always a floppy disk drive, and both drives refer to the same actual device (accessing both drives in sequence will cause "Insert disk for drive..." messages to appear). Currently a ghost drive will always be the drive immediately following the main drive (e.g. the ghost drive of C: will always be D:) but this could change in future versions of Nextor so it shouldn't be assumed. See _[2.5.1. Ghost drives](Nextor_3.0_User_Manual.md#251-ghost-drives)_ in the user manual.


### 3.10. Get information about a device partition (_GPART, 7Ah)

```
Parameters:  C = 7AH (_GPART)
             A = Driver slot number
             B = Driver segment number, FFh for drivers in ROM
             D = Device index
             H = Primary partition number (1 to 4)
             H:7 = 0: Get information about the partition
                   1: Get the device sector number that holds
                      the partition table entry
             L = Extended partition number
                 (0 for an entry in the primary partition table)

Results:     A = Error code
             If partition information is requested:
                 B = Partition type code
                 C = Status byte of the partition
                 HL:DE = Starting device absolute sector number of the partition
                 IX:IY = Partition size in sectors
             If the sector number of the partition table entry is requested:
                 HL:DE = Device sector number that holds the partition table entry
```

Returns information about a device partition. This function works in MSX-DOS 1 mode.

This function only works on Nextor drivers; if a non-existing driver or an MSX-DOS driver is specified in A and B, then an `.IDRVR` error will be returned. If the specified device does not exist in the driver, an `.IDEVN` error will be returned.

Storage devices are usually divided in partitions, each one being an independent logical volume residing in a contiguous block of sectors in the media. This function allows finding the starting sector of a given partition in the media, usually in order to map it to a drive letter by using the MAPDRV function, so that the contained filesystem can be accessed by Nextor.

The partition type code returns information about the filesystem that the partition holds. The code may be one of the following:

```
0: None (the partition with the specified number does not exist)
1: FAT12
4: FAT16, smaller than 32MB (obsolete)
5: Extended (CHS) (see below)
6: FAT16 (CHS)
14: FAT16 (LBA)
15: Extended (LBA)
```

**Note:** Prior to version 2.1.2, Nextor would only recognize a partition as extended if it had the partition type code 5 (extended CHS), and FDISK would use this code when creating extended partitions. Starting with Nextor 2.1.2, FDISK will use partition type code 15 (extended LBA) when creating extended partitions, and both 5 and 15 will be recognized as valid extended partition type codes when scanning existing partitions with `_GPART`. In the description below, "Extended" means "Either extended CHS or extended LBA".

There are many more partition type codes defined, but they refer to filesystems that can't be handled by Nextor so they are not listed here.

A device can have up to four primary partitions, numbered 1 to 4. In order to accommodate more than four partitions, one of the primary partitions may be of a special type named "Extended". An extended partition is actually a container for more partitions; there is no limit in the number of extra partitions that a partition of type "Extended" can contain. Any primary partition can be the extended one: the built-in partitioning tool always uses partition 2, while other partitioning tools may use a different one (for example, partition 4 when the device has three primary partitions besides the extended one). Nextor doesn't support primary partitions placed after the extended partition in the partition table: they are ignored by the automatic mapping procedure and can't be mapped with the `MAPDRV` tool or the `CALL MAPDRV` command.

In order to enumerate all the partitions existing in a device, the following procedure should be followed, to take into account the possible presence of extended partitions:

1.  Search partitions 1-0, 2-0, 3-0 and 4-0 (primary numbers 1 to 4, extended number 0) in this order.

2.  When one of them, say P-0, is of type "Extended", search partitions P-1, P-2, P-3, etc, until a partition code 0 is returned.

Prior to version 3.0, Nextor only recognized extended partitions in primary partition 2, and the recommended procedure was "search partition 1-0, then 2-0; if partition 2-0 is extended search 2-1, 2-2, etc, otherwise search 3-0 and 4-0". Applications that follow that procedure will work with any device partitioned with the built-in partitioning tool, but they won't find the logical partitions of an extended partition placed elsewhere.

Note that it is possible that a device has no partitions at all. In this case, it is still possible that the device contains a valid filesystem, mapped to the absolute device sector zero; this is indeed the case of floppy disks and devices with very small capacity.

When a partition is mapped to a drive letter, the partition first sector will always be examined in order to determine the actual filesystem held by the partition. Nextor will never rely on the partition type code to determine the filesystem type.

Nextor needs to read the device in order to search for partitions. If there is any error when accessing the device (for example, not ready), an error code will be returned. The standard system error handling routine (or the user error handling routine, if one is defined with `_DEFER`) will NOT be invoked.

When the specified partition does not exist in the device (for example, when a primary partition number larger than 4 is specified, or when an extended partition number is specified for a non-extended primary partition), then an `.IPART` error will be returned.

Starting with Nextor 2.1.0, it is possible to request the device sector number that holds the partition table, instead of requesting information about the partition; this is useful for applications intended for modifying the partition table entries. The way to locate the partition table entry in the returned sector is as follows:

* If a primary partition was requested (extended number was 0), then the sector number returned is always 0, and the offset for the partition table entry in the sector is 1BEh, 1CEh, 1DEh and 1EEh for primary partition numbers 1, 2, 3 and 4 respectively.

* If an extended partition is requested (extended partition number is not 0) then the partition table entry is the first one in the returned sector (at offset 1BEh).

For more information on the partition table structure see [Master Boot Record on Wikipedia](https://en.wikipedia.org/wiki/Master_boot_record).


### 3.11. Call a routine in a device driver (_CDRVR, 7Bh)

```
Parameters:  C = 7BH (_CDRVR)
             A = Driver slot number, bits 6-4 must be 001
             B = Driver segment number, FFh for drivers in ROM
             DE = Routine address
             HL = Address of an 8 byte buffer with the input register
                  values for the routine

Results:     A = Error code
             BC, DE, HL = Results from the routine
             IX = Value of AF returned by the routine
```

Allows direct invocation of a routine in a device driver. This function works in MSX-DOS 1 mode.

Routines for any driver type (MSX-DOS and Nextor) can be invoked with this function, however it is intended primarily for Nextor drivers, in order to enumerate devices and to directly access the device absolute sectors, for example to develop device partitioning tools. The available routines for device drivers are enumerated and described in detail in the _[Nextor 3.0 Driver Development Guide](Nextor_3.0_Driver_Development_Guide.md)_ document.

The input values of registers AF, BC, DE and HL for the routine must be provided in an 8 byte buffer pointed by HL. The order of the register values in the buffer is as follows: F, A, C, B, E, D, L, H. The output values of these registers, on the other hand, are returned directly in the registers themselves; except the output value of AF which is returned in IX.

Some routines accept data from, or write data to, memory buffers supplied by the user. There are two limitations for exchanging data with the driver routines in this way: first, the buffer must be in the primary mapper slot; and second, the buffer may not be partially or totally in page-1. These limitations do not apply for the 8 byte register buffer (remember however that when invoking Nextor function calls via the F37Dh hook, no parameters can be passed in page-1). The register buffer is only used before effectively executing the driver routine, therefore there is no problem if it overlaps with any buffer used by the routine to return data.

An `.IDRVR` error will be returned by this function call if a non-existing driver is supplied in A and B. Use the Nextor function `_GDRVR` to discover the location of the existing drivers.

Note that bits 6-4 of the driver slot number passed in A must be set to `001`, so that the value has the form `x001sspp` (where `x` is the extended slot flag, `ss` is the secondary slot number, and `pp` is the primary slot number). If these bits hold any other value, the function returns an "Invalid driver" error. This check is a safeguard against using Nextor 2-aware tools unchanged in Nextor 3. The driver structure, and therefore the set of routines that a driver exposes, is different in Nextor 2 and Nextor 3; so a tool written for Nextor 2 that called `_CDRVR` on a Nextor 3 driver as if it were a Nextor 2 driver would misbehave, most likely crashing. Such tools must be adapted to the new driver structure before they can be used with Nextor 3.

### 3.12. Map a drive letter to a driver and device (_MAPDRV, 7Ch)

```
Parameters:  C = 7CH (_MAPDRV)
             A = Physical drive (0=A:, 1=B:, etc)
             B = Action to perform
                 0: Unmap the drive
                 1: Map the drive to its default state
                 2: Map the drive by using specific mapping data
                 3: Mount a file in the drive
             HL = Address of an 8 byte buffer with mapping data (if B=2)
                  Address of the file name or FIB (if B=3)
             D = File mount type (if B=3)
                 0: Automatic (read-only if the file has that attribute set, read and write otherwise)
                 1: Read-only
Results:     A = Error code
```

Allows mapping a drive number to a specific combination of device number and starting absolute device sector number, within a Nextor driver. It also allows reverting the drive mapping to its default state (the state at boot time), and completely unmapping the drive. This function works in MSX-DOS 1 mode with some restrictions (see below).

If B=0 at input, the drive will be unmapped. This means that the drive will be unavailable from that moment, and any attempt to access it will result in an "Invalid drive" error. If the drive is already unmapped, nothing will happen and no error will be returned.

If B=1 at input, the drive will be reverted to its default state. If at boot time the drive was unmapped (not assigned to any driver), or was mapped to a drive on an MSX-DOS driver, then the drive will be reverted to the same state. If at boot time the drive was assigned to a Nextor driver, then an auto-assign procedure will be performed for this drive, using the same rules as the automatic mapping procedure performed at boot time (the automatic mapping procedure is described in the _[Nextor 3.0 User Manual](Nextor_3.0_User_Manual.md)_ document). This may or may not result in the drive having the same mapping as it had at boot time: the devices of the driver are examined in device number order and partitions that are currently mapped to other drives are skipped by the procedure, so the drive will be mapped to the first device that still has a suitable partition available for it (preferably an active one, as at boot time); a device that has no active partitions and has already one partition mapped to another drive is skipped altogether. Unlike at boot time, this is so even if the 5 key was pressed while booting.

As at boot time, if no suitable partition is found in any device, the drive can end up attached to a device with no partition assigned; this happens for devices that are offline and removable, or online but without any mappable filesystem. In that case a partition will be searched automatically on the first access to the drive.

If the automatic mapping procedure resulting from invoking this function with B=1 fails (because there are no suitable devices or partitions, and no device that qualifies for an assignment with no partition), the drive will be unmapped, regardless of its previous mapping state. An `.IDEVN` error will be returned in this case.

If B=2 at input, the drive will be mapped according to the mapping data provided in the buffer pointed by HL. It is possible to map any system drive to any Nextor driver by using this method, even drives that were unmapped or were mapped to a different driver at boot time. The contents of the mapping data buffer must be as follows:

```
+0: Driver slot number
+1: Driver segment number,
    FFh if the driver is embedded within a Nextor kernel ROM
+2: Device number
+3: Unused (was "LUN index" in Nextor 2)
+4..+7: Starting sector
```

An `.IDRVR` error will be returned if the specified driver does not exist or is not a Nextor driver. An `.IDEVN` error will be returned if the specified device does not exist in the driver. In these cases, the previous drive mapping will not be modified.

A `.RAMDX` error will be returned if the drive specified is H: and a RAM disk exists.

The "starting sector" parameter is the device absolute sector number that will be used as the sector zero for the drive. Usually this will be the starting sector of a device partition, obtained via a call to [the `_GPART` function](#310-get-information-about-a-device-partition-_gpart-7ah). Note however that no checking is done for the presence of an actual (and recognized by Nextor) filesystem starting in the specified sector; if no valid filesystem is found, the `_MAPDRV` function will succeed, but the next access to the drive will return a "Not a DOS disk" error.

A starting sector of FFFFFFFFh has a special meaning: the drive is attached to the device with no partition assigned, and the first suitable partition will be searched automatically on each access to the drive until one is found. This is useful to map a drive to a device without having to care about its partition layout, or to a device that doesn't hold any mappable filesystem yet (e.g. because it will be partitioned later, or because it's a removable device that is currently offline). The `MAPDRV.COM` tool and the `CALL MAPDRV` command expose this feature as the "s" and -3 partition parameter values, respectively.

Also, it is possible to map a drive to a removable device which has no media inserted. In this case, the `_MAPDRV` function will succeed, but the next access to the drive will return a "Disk offline" error.

It is not possible to map two drives to the same combination of driver, device and start sector; this is to prevent data corruption resulting from dealing with unsynchronized sector buffers. A `.PUSED` error will be returned in this case. In order to change the drive letter for a given mapping, the old drive letter must be first unmapped.

Also, note that it is not possible to explicitly map a drive to an MSX-DOS driver.

Before changing the mapping state of a drive, any open file handles relative to that drive will be closed by this function. This is equivalent to invoking the `_CLOSE` function call for each of these file handles, so disk errors may arise if there are dirty buffers for that drive and there are errors when flushing them to the device.

When invoked in MSX-DOS 1 mode, the following restrictions apply to this function:

* The specified drive must have been mapped to a Nextor driver at boot time. It is not possible to change the mapping of a drive that was unmapped or mapped to an MSX-DOS driver at boot time.

* The new mapping information may specify a different partition and/or device, but the driver slot must be the same that was assigned to the drive at boot time. This is not an issue if there is only one Nextor kernel in the system.

These restrictions are imposed by the Nextor architecture.

If B=3 at input, the file whose name or FIB is passed in HL will be mounted in the drive; file mounting is available since Nextor 2.1.0, and since Nextor 2.1.1 a file needs to be stored across consecutive sectors in its host filesystem to be mountable. A `.BFSZ` error will be returned if the file is too small (less than 512 bytes) or too big (more than 32 MBytes). An `.ICLUS` error will be returned if the file is not stored across consecutive sectors.

When mapping a drive to a device that's a floppy disk drive (flagged as such by the driver), the next drive will be mapped as its ghost drive if all of the following are true:

- The drive being mapped is not H:.
- The next drive letter is free (unassigned). In MSX-DOS 1 mode this condition is replaced by the following one: the next drive letter is assigned to the same driver (but not assigned to any device).
- No other drive has already been assigned as a ghost drive of a floppy disk (for any device on any driver).

Unmapping a drive will also cause its associated ghost drive (if there's one) to be unmapped. Unmapping a ghost drive has no effect on the mapping of its main drive.

See _[2.5. Support for floppy disks](Nextor_3.0_User_Manual.md#25-support-for-floppy-disks)_ in the user manual for more details on how Nextor handles floppy disk drives.


### 3.13. Enable or disable the Z80 access mode for a driver (_Z80MODE, 7Dh)

```
Parameters:  C = 7DH (_Z80MODE)
             A = Driver slot number
             B =  00H => get current Z80 access mode
                  01H => set Z80 access mode
             D =  00H => disable Z80 access mode (only if B=01H)
                  FFH => enable Z80 access mode (only if B=01H)

Results:     A = Error code
             D = Current Z80 access mode for the specified driver,
                 same as input
```

This function works on MSX Turbo-R computers only. On MSX1/2/2+ it will always return an `.IDRVR` error.

This function allows enabling or disabling the Z80 access mode for an MSX-DOS driver (a driver embedded within an MSX-DOS kernel ROM). When the Z80 access mode for a driver is enabled, Nextor will switch to the Z80 CPU prior to accessing any drive associated to the driver. When the Z80 access mode for a driver is disabled, no CPU switching is performed, making it therefore possible to access the drives on the driver in R800 mode.

When the computer boots, the Z80 access mode is enabled for all MSX-DOS drivers. This is necessary because some old device drivers do not work when accessed in R800 mode, and it would not be possible to boot from a device on one of these drivers. Once the system boot has finished, this function can be used to disable (and later re-enable if necessary) the Z80 access mode for any MSX-DOS driver.

Note that the Z80 access mode is enabled or disabled for a whole driver, affecting all the drives associated to the driver. It is not possible to selectively enable or disable the Z80 access mode for individual drives.

The Z80 access mode applies to MSX-DOS drivers only. Nextor will never change the CPU when accessing Nextor drivers.


### 3.14. Get information for a cluster on a FAT drive (_GETCLUS, 7Eh)

```
Parameters:  C = 7EH (_GETCLUS)
             A = Drive number (0=default, 1=A: etc.)
             DE = Cluster number
             HL = Pointer to a 16 byte buffer
Results:     A = Error code
```

This function fills a user buffer with information related to a given cluster number for a given drive,
provided that the drive is mapped to a FAT12 or FAT16 filesystem. This function, in combination with
[_RDDRV](#33-read-absolute-sectors-from-drive-_rddrv-73h) and [_WRDRV](#34-write-absolute-sectors-to-drive-_wrdrv-74h),
can be useful for tools that perform low-level disk manipulation such as defragmenters.

The information returned in the buffer is as follows:

* +0: FAT sector number that contains the entry for the cluster (2 bytes)
* +2: Offset in the FAT sector where the entry for the cluster is located (0-511) (2 bytes)
* +4: First data sector number the cluster refers to (4 bytes)
* +8: Value of the FAT entry for the cluster (2 bytes)
* +10: Size of a cluster in sectors for the drive (1 byte)
* +11: Flags (1 byte)
  * bit 0: set if the drive is FAT12
  * bit 1: set if the drive is FAT16
  * bit 2: set if the FAT entry for the cluster is an odd entry (FAT12 only)
  * bit 3: set if the cluster is the last one of a file
  * bit 4: set if the cluster is free
  * bits 5-7: unused, always zero
* +12-+15: Unused, always zero

If the drive is neither FAT12 nor FAT16, this function will return a `.NDOS` error; this means that either the FAT12 flag or the FAT16 flag will always be set if the function returns no error. Note however that this might not be true in future versions of Nextor (in case that support for other FAT variants is added), therefore you should always check both flags and not assume that one being clear means that the other one is set.

If the supplied cluster number doesn't exist in the specified drive, an `.ICLUS` error will be returned.
Note that 0 and 1 are always invalid cluster numbers (the bytes for these entries in the first FAT sector are unused).

The value of the FAT entry for the cluster has the usual meaning in a FAT filesystem:

* 0 means that the cluster is free.
* 0FF8h-0FFFh for FAT12 and FFF8h-FFFFh for FAT16 mean that the cluster is the last one of a file.
* Other value is the number of the next cluster where the data for a file continues.

For convenience, the "cluster is free" and "cluster is the last one of a file" flags are provided so that
the first two cases can be easily detected without checking the value of the FAT entry itself.

FAT entries for FAT12 can be even or odd, as indicated by the "entry is odd" flag. The value is stored differently in each case; 
if "X" is the value of "offset in the FAT sector" and "peek(X)" is the byte value stored in X, then the value is:

* For even entries: `peek(X) + ((peek(X+1) and &HF) * 256)`
* For odd entries: `((peek(X) \ 16) and &HF) + (peek(X+1) * 16)`

For convenience here's a diagram showing an example of FAT12 even and odd entries, based on the one present at 
[MSX2 Technical Handbook, chapter 3](https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Chapter3.md):

```
                |4 bits |4 bits |
     FAT        -----------------
start address ->|   F       0   |  Media ID
                |---------------|
             +1 |   F       F   |  dummy entry
                |---------------|
             +2 |   F       F   |  dummy entry
                |---------------|
             +3 |   1       2   |  Entry for cluster 2 : offset = 3, value = 412h (even entry)
                |---------------|
             +4 |   3   |   4   |  Entry for cluster 3 : offset = 4, value = 563h (odd entry)
                |---------------|
             +5 |   5       6   |
                |---------------|
             +6 |   7   |   8   |  Entry for cluster 4 : offset = 6, value = 978h (even entry)
                |---------------|
             +7 |       |   9   |
                        ---------
```

For FAT16 entries it's much simpler: these are stored in the byte at the specified offset and the next one in little endian, so `peek(X) + (256 * peek(X+1))`.

Note that if the offset in the FAT sector is 511, then the entry is split between the last byte in "FAT sector number that contains the entry" and the first byte of the next sector.
This can happen on FAT12 only.


### 3.15. Driver operations (_DRVRO, 7Fh)

```
Parameters:  C = 7FH (_DRVRO)
             A = Driver slot number
             B = Driver segment number (FFh for drivers in ROM)
             DE = Address of a routine for printing a character,
                  or 0 for no output
             H = Operation to perform:
                 1: Initialize and register a driver loaded in RAM
                 2: Shut down and unregister a driver loaded in RAM
Results:     A = Error code
```

This function call is used to perform miscellaneous operations on Nextor drivers. Currently it's used only to initialize and shut down drivers loaded in RAM, but additional operations could be added in future versions of Nextor. Consequently, specifying a valid driver segment number is currently always mandatory.

The routine whose address is passed in DE is handed over to the driver so that it can print its own initialization messages; it must have the same semantics as the BIOS routine `CHPUT` (print the character passed in A, modify AF only). Pass DE=0 if the operation must be silent. The routine may be located in the TPA, since Nextor pages the caller's TPA in before invoking the driver. See _[4.5.4. Driver query 4: Initialize driver](Nextor_3.0_Driver_Development_Guide.md#454-driver-query-4-initialize-driver)_ in the driver development guide for the details.

Note that this function is NOT available in MSX-DOS 1 mode.

An `.ISBFN` error will be returned if an unsupported value is passed in H.

#### 3.15.1. Initializing a driver loaded in RAM

Before the functionality exposed by a driver loaded in RAM can be used, the driver needs to run its own initialization query and Nextor needs to register it in its own internal list of available drivers; this operation does both things.

This function **only** initializes and registers the driver already placed in RAM: it is the caller's responsibility to allocate a RAM segment, to load the driver on it, and to free the segment if the function call reports an error. More precisely, this is the complete procedure to load and initialize a RAM driver:

1. Allocate a RAM segment in system mode using the mapper support routines. Abort if no free segments are available.
2. Map the RAM segment in page 1 or 2 and load the code of the RAM driver at offset 0100h (so address 4100h for page 1 and 8100h for page 2).
3. Optional: set up initialization data for the driver, usually in the area at offset 0-FFh of the RAM segment but it can be at any address within the segment.
4. Execute the `_DRVRO` function passing the driver slot and segment number and H=1.
5. If an error was reported, free the RAM segment.

The meaning and location of the initialization data (if any) depends on each driver. When [`DRVROP.COM`](Nextor_3.0_User_Manual.md#3413-drvrop-the-driver-operations-tool) or [`CALL IDRIVER`](Nextor_3.0_User_Manual.md#3612-the-call-idriver-command) is used to install a driver the supplied initialization data is copied to the RAM segment starting at offset 1 and the length of this data is put at offset 0, but note that this is exclusively a convention used by these tools, and the kernel (and thus this function call) is completely unconcerned about how initialization data is passed to the driver. Driver developers can create their own driver install tools (making use of `_DRVRO` as explained above) if the standard tools (`DRVROP.COM` and `CALL IDRIVER`) don't suit their needs.

A driver can't, in principle, use more than one RAM segment. If a driver needs more memory, additional RAM segments should be allocated by the driver installer tool, which can then pass the allocated segment numbers to the driver as initialization data. Note that only the segment containing the driver header is known to (and managed by) the kernel, so it's the installer tool's responsibility to free any extra segments after the driver is shut down.

This operation can return three errors: `.IDRVR` if the driver doesn't have the `NEXTORv3_DRIVER` signature at the expected address, or if a driver with the same slot and segment number is registered already; `.INITE` if the driver's initialization routine reports an error; and `.NORAM` if there isn't enough free memory in the kernel to register one more driver. In all these cases the driver won't have been registered and thus its RAM segment should be freed.

#### 3.15.2. Shutting down a driver loaded in RAM

This function will invoke the "shut down driver" query of a driver loaded in RAM and then it will unregister it. The handling of the RAM segment freeing is the responsibility of the caller. Thus the usage sequence is:

1. Execute the `_DRVRO` function passing the driver slot and segment number and H=2.
2. If no error was reported, free the RAM segment of the driver.

A driver can't report an error on its shut down query and the unregistration will always happen; in other words, a driver can't prevent its own unregistration.

Prior to invoking the "shut down driver" query the kernel will check if the `NEXTORv3_DRIVER` signature is still present at the expected address in the segment of the driver: if that's not the case, the shut down query won't be invoked (this is a lightweight way to check if the driver code has been corrupted). However, even in this case the driver will be unregistered.

The only error this operation can return is `.IDRVR` when the combination of slot and segment passed doesn't correspond to any of the registered drivers loaded in RAM. The [`_GDRVR`](#38-get-information-about-a-device-driver-_gdrvr-78h) function can be used to list the registered drivers (both ROM and RAM) and their locations.


### 3.16. Persistent storage operations (_PSOPS, 80h)

```
Parameters:  C  = 80H (_PSOPS)
             A  = Operation to perform:
                  0: Get information about the persistent storage
                  1: Read sectors from the persistent storage
                  2: Write sectors to the persistent storage
             HL = Memory address (must be in the primary mapper)
             DE = First sector (operations 1 and 2)
             B  = Number of sectors (operations 1 and 2)
Results:     A  = Error code
```

This function gives access to the persistent storage of the primary controller. See _[7.4. Persistent storage](#74-persistent-storage)_ for an explanation of what the persistent storage is, what Nextor keeps in it, and the rules that programs must follow when they use it.

The read and write operations are raw: the function is unconcerned about the format of the stored data. The storage is made of sectors, numbered from zero; the sector size and the sector count are obtained with the "get information" operation.

The "get information" operation fills 7 bytes at the address passed in HL:

```
+0: Slot number of the driver that provides the storage
    (always the primary controller in the current version of Nextor)
+1: Flags, currently always zero
+2: Device number where the storage file is, never zero
+3: Sector size in bytes, 1 to 512 (2 bytes)
+5: Sector count, at least 1 (2 bytes)
```

In Nextor 3.0 the storage is always a file in one of the devices of the driver, so the flags are always zero, the sector size is always 512 and the sector count is always 1. Read these fields instead of assuming those values, since a later version may let a controller keep the data in non-volatile memory of its own, and the block is shaped for that.

In particular, **a device number of zero is not currently returned**: it's always the number of an existing device of the driver, which Nextor finds by trying the devices in order starting at device 1. A program should still accept a zero gracefully rather than e.g. using it as an index or printing it as a device, since it's what such a later version would report for a storage that isn't a file in a device, together with a flag saying so.

Error codes returned:

* `.ISBFN`: the operation number is not valid.
* `.IDRVR`: there's no persistent storage available: none of the devices of the primary controller is suitable for the storage file. A suitable device is the first one that exists, that the driver doesn't exclude from this usage, and that is available (has a medium inserted); and it must have a FAT12 or FAT16 filesystem, either in the partition of the first entry of its partition table, or starting at its sector zero.
* `.IPARM`: the requested sectors are beyond the end of the storage.
* `.NOFIL`: read operation: the storage file doesn't exist yet.
* `.DRFUL` or `.DKFUL`: write operation: the storage file doesn't exist and it can't be created, because the root directory or the disk is full.
* Any of the disk errors (`.WPROT`, `.NRDY`, `.DISK`...) if there's an error when accessing the device. These are returned as the error code of the function, the disk error handling routine is never invoked.

A write operation creates the storage file if it doesn't exist. Nextor does this by itself, not through the regular file handling code, and thus before doing it all the disk buffers are flushed and invalidated, for all the drives, as if `_FLUSH` had been executed with B=FFh and D=FFh. In MSX-DOS 1 mode, where there's no such function, the creation fails with a `.FOPEN` error if there are changes not yet written to disk for some drive (this happens only while a file that has been written to is still open).

This function works in MSX-DOS 1 mode too. In that mode the memory address can't be in page 1.

## 4. New error codes

New error codes are defined to handle error conditions when managing the new features of Nextor. These errors are returned in MSX-DOS 1 mode as well by the new functions supported in this mode.

The error codes and descriptions are the following:

* Invalid device driver (.IDRVR, 0B6h)

An operation involving a device driver has been requested but the specified driver does not exist, or is not of the valid type (for example, the driver is an MSX-DOS driver but a Nextor driver is required).

* Invalid device number (.IDEVN, 0B5h)

An operation involving a device on a Nextor driver has been requested but the specified device does not exist in the driver.

* Invalid partition number (.IPART, 0B4h)

Information about a disk partition on a device has been requested, but the specified partition does not exist in the device.

* Partition is already in use (.PUSED, 0B3h)

An attempt has been made to map a drive to a driver, device and starting sector number; but there is already another drive which is mapped to the same combination of driver, device and starting sector number.

* File is mounted (.FMNT, 0B2h)

An attempt to open or alter a mounted file, or to perform any other disallowed operation involving a mounted file, has been made.

* Bad file size (.BFSZ, 0B1h)

An attempt has been made to mount a file that is smaller than 512 bytes or larger than 32 MBytes.

* Invalid cluster number or sequence (.ICLUS, 0B0h)

The cluster number supplied to the [_GETCLUS](#314-get-information-for-a-cluster-on-a-fat-drive-_getclus-7eh) function doesn't exist in the drive, or a file was supplied to [_MAPDRV](#312-map-a-drive-letter-to-a-driver-and-device-_mapdrv-7ch) to be mounted but the file is not stored across consecutive sectors in its host filesystem.

* Initialization error (.INITE, 0AFh)

Returned by [the `_DRVRO` function](#315-driver-operations-_drvro-7fh) when the driver's initialization routine returns an error (and thus the driver install failed).

* Command interpreter not found (.NOCMD, 0AEh)

Used by `NEXTOR.SYS` to signal that no command interpreter (neither `COMMAND3.COM` nor `COMMAND2.COM`) was found and thus a jump to the BASIC environment was forced.

* Incompatible DOS version (.IDOSV, 0ADh)

Used by `NEXTOR.SYS` to signal that the kernel version is incompatible and thus a jump to the BASIC environment was forced.


## 5. Extended mapper support routines

The original MSX-DOS 2 mapper support routines (see "5. Mapper support routines" in [MSX-DOS 2 Program Interface Specification](DOS2-PIS.TXT))
have been extended with four new routines that allow reading data, writing data and calling routines placed in another RAM segment; they work
much like the existing routines `RD_SEG`, `WR_SEG`, `CAL_SEG` and `CALLS` but they accept a pair of slot number + RAM segment number as input instead of only the RAM segment number.
These routines are compatible with the [UNAPI RAM helper specification](https://github.com/Konamiman/MSX-UNAPI-specification/blob/master/docs/MSX%20UNAPI%20specification%201.1.md#4-the-ram-helper),
including the extended BIOS based discovery mechanism; this means that any application program that relies on the presence of the UNAPI RAM helper will work out of the box
with Nextor, without needing to first install a standalone helper.

The mapper support routines, and thus these new routines, are not available when Nextor runs in MSX-DOS 1 mode (the extended BIOS calls described in "5.2 Mapper variables and routines" in the MSX-DOS 2 Program Interface Specification and in _[5.5. The UNAPI RAM Helper discovery procedure](#55-the-unapi-ram-helper-discovery-procedure)_ aren't answered by the kernel in this mode). The `MSR.COM` tool can be used to install them in MSX-DOS 1 (Nextor's MSX-DOS 1 mode included): it installs the same page-3 routines that the kernel uses, the extended routines included, with the same jump table layout, and answers the extended BIOS calls that return the mapper variable table, the mapper support routines jump table and the RAM helper jump table (D=4 with E=1 or 2, and the RAM helper discovery) the same way as Nextor does in MSX-DOS 2 mode. See _[3.4.16. MSR: the mapper support routines installer for MSX-DOS 1](Nextor_3.0_User_Manual.md#3416-msr-the-mapper-support-routines-installer-for-msx-dos-1)_ in the user manual.

The names and locations of these routines in the mapper support routines jump table are as follows:

```
+30h: CALL_MAP
+33h: RD_MAP
+36h: CALL_MAPI
+39h: WR_MAP
```


### 5.1. CALL_MAP: Call a routine in a mapped RAM segment

* Input:
  * IYh = Slot number
  * IYl = Segment number
  * IX = Target routine address (must be a page 1 address)
  * AF, BC, DE, HL = Parameters for the target routine
* Output:
  * AF, BC, DE, HL, IX, IY = Parameters returned from the target routine

The routine will be called by switching the specified slot and segment in page 1, therefore the routine address must be in page 1 as well.


### 5.2. RD_MAP: Read a byte from a RAM segment

* Input:
  * A = Slot number
  * B = Segment number
  * HL = Address to be read from (higher two bits will be ignored)
* Output:
  * A = Data read from the specified address
  * F, BC, DE, HL, IX, IY preserved


### 5.3. CALL_MAPI: Call a routine in a mapped RAM segment, with inline routine identification

* Input:
  * AF, BC, DE, HL = Parameters for the target routine
* Output:
  * AF, BC, DE, HL, IX, IY = Parameters returned from the target routine

The routine is to be called as follows:

    CALL CALLSEG

    CALLSEG:
      CALL <address of CALL_MAPI>
      DB &Bmmeeeeee
      DB <segment number>
      ;no RET is needed here

 where

* `mm` is the mapper slot, as an index (0 to 3) in the mapper variables table provided by the standard mapper support routines
(see "5.2 Mapper variables and routines" in [MSX-DOS 2 Program Interface Specification](DOS2-PIS.TXT)).

* `eeeeee` is the routine to be called, as an index (0 to 63) of a jump table that starts at address 4000h of the segment. That is, 0 means 4000h, 1 means 4003h, 2 means 4006h, etc.

The way to specify the mapper slot and the segment number is weird, but it allows packing the entire call in five bytes. This makes it possible to use this routine with hooks in the same way it's usually done with the BIOS routine `CALLF`.


### 5.4. WR_MAP: Write a byte to a RAM segment

* Input:
  * A = Slot number
  * B = Segment number
  * E = Byte to write
  * HL = Address to be written to (higher two bits will be ignored)
* Output:
  * None (BC, DE and HL are preserved)


### 5.5. The UNAPI RAM Helper discovery procedure

Nextor implements the UNAPI RAM Helper discovery procedure in order to make these new mapper support routines compatible with the already existing 
[UNAPI RAM Helper specification](https://github.com/Konamiman/MSX-UNAPI-specification/blob/master/docs/MSX%20UNAPI%20specification%201.1.md#4-the-ram-helper).
For reference, the discovery procedure is repeated here:

> To check for the presence of a RAM helper, and to obtain the address of its routines, `EXTBIO` (0FFCAh) must be called with DE=2222h, HL=0, and A=FFh. If the RAM helper is not installed, then HL=0
> at output; otherwise the following register values will be returned:
>
> * HL = Address of a jump table in page 3
> * BC = Address of the reduced mappers table in page 3 (zero if not provided)
> * A = Number of entries in the jump table

In the case of Nextor the following applies:

* HL will point to the location of `CALL_MAP` (offset +30h from the start of the mapper support routines jump table).
* BC will always be returned as zero (the reduced mappers table is mandatory for UNAPI RAM Helpers only when the mapper support routines are not present).
* A will always be 4 (in the MSX UNAPI specification it's 3 since the `WR_MAP` routine is not defined - this is a non-breaking change).


### 5.6. Breaking change notice

In versions of Nextor older than 2.1.0 the mapper support routines jump table area that is now used for the `RD_MAP`, `WR_MAP`, `CALL_MAP` and `CALL_MAPI` entry points was used for two different routines that are not available anymore, `BLK_ALLOC` and `BLK_FREE`; this represents a breaking change and existing applications making use of them will need changes.

Although not used by Nextor anymore, the source code of these removed routines is kept as part of the Nextor code base
(at [source/kernel/bank4/bkalloc.mac](https://github.com/Konamiman/Nextor/blob/HEAD/source/kernel/bank4/bkalloc.mac)). This way, if you have an application that makes use of these routines you can simply incorporate the code from that file to your application and call the routines directly.

You can read the documentation for the removed routines in [the Programmers Reference for Nextor 2.0](https://github.com/Konamiman/Nextor/blob/v2.0/docs/Nextor%202.0%20Programmers%20Reference.md#5-extended-mapper-support-routines).


## 6. Other features

This section describes other miscellaneous new features offered by Nextor.

### 6.1. Correction of the ESC-Y escape sequence bug in STROUT function

The `_STROUT` function prints a string finished with a "$" character. There is an escape sequence that allows positioning the cursor at any location on the screen, the sequence is: ESC (27) "Y" (89) x+32 y+32, where (x,y) is the desired character position.

The bug appears when this escape sequence is used and either the x or the y coordinate is 4. In this case, the third or fourth byte of the sequence becomes 36, which is the ASCII code of "$"; then MSX-DOS incorrectly assumes that this is the end of string mark and the string is truncated.

This bug is corrected in Nextor, so the ESC-Y escape sequence can be safely used.

### 6.2. Changing the NEXTOR.SYS version number

Some MSX-DOS command line applications are known to check the version number of `MSXDOS2.SYS` (`NEXTOR.SYS` in the case of Nextor) and refuse to work if this number doesn't meet certain expectations, for example being at least 2.20, or having 2 as the major version number. This can be a problem since the `NEXTOR.SYS` version number is 3.x in Nextor 3.

As a workaround for this issue, the `NEXTOR.SYS` version number returned by the `_DOSVER` function call is stored in RAM and can be changed as needed. There is a command line tool, `NSYSVER.COM`, that makes it easy to do this change (see the _[Nextor 3.0 User Manual](Nextor_3.0_User_Manual.md)_ for more details) but if you want to do the change programmatically, here is the procedure:

1.  When in MSX-DOS mode (page 0 mapped to TPA RAM), read the 16 bit value stored at address 0001h.
2.  Add 32h to the obtained value.
3.  The resulting value is an address where a 16 bit number is stored. This is the number that the `_DOSVER` function call returns in register DE, that is, the reported `NEXTOR.SYS` version.

For example, the code for changing the `NEXTOR.SYS` version to 2.31 would be as follows:

```
ld ix,(0001h)
ld bc,32h
add ix,bc
ld (ix),31h
ld (ix+1),2
```

Of course this change is temporary and it will cease to have effect (that is, the `NEXTOR.SYS` version number will revert to its real value) when `NEXTOR.SYS` is reloaded, either because the BASIC prompt is entered and exited via `CALL SYSTEM`, or because the computer is rebooted.

## 7. Nextor internals

This section details how some of the Nextor features work internally. This may be useful to develop applications that make use of these features as an alternative to the supplied Nextor tools.

### 7.1. One-time boot keys

The one-time boot keys mechanism (see _[2.10.2. One-time boot keys](Nextor_3.0_User_Manual.md#2102-one-time-boot-keys)_ in the user manual) kicks in at boot time when the zero-terminated signature string `NEXTOR_BOOT_KEYS` is found at address A100h. In that case, the status of the alphanumeric keys is taken from the bytes that follow the signature, instead of being read from the keyboard, as the following table shows; a bit set to 1 means that the key is considered to be pressed.

| Address | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|:-------:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| A111h   | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| A112h   | F | E | D | C | B | A | 9 | 8 |
| A113h   | N | M | L | K | J | I | H | G |
| A114h   | V | U | T | S | R | Q | P | O |
| A115h   |   |   |CTRL|SHFT| Z | Y | X | W |

Note that currently not all keys are actually used by Nextor at boot time (e.g. numbers 8 and 9); but if any future version of Nextor makes use of any of the currently unused keys in the table, the key status will be expected to be at the position defined in this table when using the one-time boot keys mechanism.

The N key is ignored when the keys come from RAM: it doesn't show the boot menu, and unlike in Nextor 2.1, it doesn't disable all the Nextor kernels either. To disable all of them, set the slot keys of all the slots (UIOP, QWER, ASDF and ZXCV, see _[2.10. Boot keys and the boot menu](Nextor_3.0_User_Manual.md#210-boot-keys-and-the-boot-menu)_ in the user manual), as the boot menu does.

Each Nextor kernel that gets disabled this way clears its own slot key bit, and the first Nextor kernel that boots normally erases the signature. If no Nextor kernel boots, the signature stays in RAM with the remaining bits, so it is used again in the next boot.

A program that sets the one-time boot keys just needs to write them at A100h of the TPA, and then reset the computer. The TPA is in the primary memory mapper, which isn't necessarily the RAM that the BIOS enables in page 2 at boot time (e.g. a big mapper in a cartridge, when the computer has a smaller amount of RAM in another slot). That's why, if the signature isn't in the page 2 RAM at boot time, Nextor looks for it at A100h of the page 2 of all the other slots.

### 7.2. Disk emulation mode

This section explains some details about the disk emulation mode (see _[3.9. Disk emulation mode](Nextor_3.0_User_Manual.md#39-disk-emulation-mode)_ in the user manual).

#### 7.2.1. Disk emulation data file format

The disk emulation data file, used by Nextor to know which disk image files must be used during an emulation session, consists of a header followed by a table with information about each of the disk image files. The header has the following contents:

| Offset | Meaning |
|:------:|---------|
|   +0   | Signature string `NEXTOR_EMU_DATA`, zero terminated |
|   +16  | Number of entries in the disk image files table (1 to 32) |
|   +17  | 1-based index of the file to mount at boot time (1 to the number of entries) |
|   +18  | Address to use as work area during the emulation session, or 0 if this area must be allocated (2 bytes, little endian); if not zero, it must be an address in page 3 (C000h or higher) |
|   +20  | Emulation flags, see _[7.2.3. Emulation flags](#723-emulation-flags)_ |
|   +21  | Reserved, must be zero (3 bytes)                    |

Nextor checks the signature, the number of entries, the index of the file to mount at boot time and the work area address when it finds an emulation data file; if any of them is invalid it boots normally, without entering disk emulation mode.

The disk image files table starts right after the header, at offset 24. Each entry in the table is as follows:

| Offset | Meaning |
|:------:|---------|
|   +0   | Number of the device that contains the file (0 = same as emulation data file) |
|   +1   | Unused, was "LUN number" in Nextor 2  |
|   +2   | Absolute device sector number where the file starts (4 bytes, little endian) |
|   +6   | Size of the file in sectors (2 bytes, little endian) |

If the device number in a disk image files table entry is zero, then Nextor will assume that the disk image file is located at the same device as the emulation data file. The `EMUFILE.COM` tool sets the device number to 0 for all entries if all the disk image files are located in the same device as the emulation data file that is being created.

Any contents in the emulation data file past the last entry in the disk image files table are ignored by the Nextor kernel. The `EMUFILE.COM` tool places here a printable list of the disk image filenames, it can be displayed by executing `TYPE /B datafile` in the command prompt.

#### 7.2.2. Entering disk emulation mode

At boot time Nextor will enter disk emulation mode if it finds a pointer to the disk emulation data file. This pointer consists simply of a device number and an absolute device sector number.

Note that although this documentation and the user manual (in _[3.9. Disk emulation mode](Nextor_3.0_User_Manual.md#39-disk-emulation-mode)_) use the term "emulation data file", an actual file isn't required - the Nextor kernel is only concerned about the sector number where the emulation data is located, regardless of whether this sector is part of a file or not. Using a file is usually the most convenient way to store this information, but a tool could be developed to use e.g. a reserved sector right before the FAT for this purpose.

Nextor will enter the one-time disk emulation mode if it finds the following information in RAM at boot time:

| Address | Contents |
|:-------:|---------|
| A000h   | Signature string `NEXTOR_EMU_DATA`, zero terminated        |
| A010h   | Number of the device that contains the emulation data      |
| A011h   | Emulation flags, see _[7.2.3. Emulation flags](#723-emulation-flags)_ (was the logical unit number in Nextor 2) |
| A012h   | Absolute device sector number that contains the emulation data (4 bytes, little endian) |

When this information is found, Nextor sets the first byte of the signature to zero before entering disk emulation mode, so that the emulation mode isn't entered again after a reset (RAM contents survive a reset, but not a power cycle).

As with the one-time boot keys (see _[7.1. One-time boot keys](#71-one-time-boot-keys)_), this information is to be written in the TPA, and Nextor finds it even if the TPA isn't the RAM that the BIOS enables in page 2 at boot time.

If the above information is not found, Nextor will enter the persistent disk emulation mode if it finds an emulation data pointer in the persistent storage of the primary controller, see _[7.4. Persistent storage](#74-persistent-storage)_ (the pointer consists of a device number, a sector number and the emulation flags, as in the one-time variant). The pointer can be removed with `CALL EMUKILL` in BASIC or with `EMUFILE k`. If the 0 key is pressed while booting the persistent storage is not read at all, so the computer boots normally, but the pointer is not removed.

Note that older versions of Nextor (the ones that don't have the persistent storage) kept this pointer in the first entry of the partition table of a device (in the CHS fields, with bit 0 of the status byte as the "enter disk emulation mode" flag), and that removing it was done by pressing the 0 key while booting. Nextor no longer reads nor modifies that information. If a device still has it, it's harmless for Nextor (it can be removed by booting once with such an older version and the 0 key pressed).

Also worth noting: Nextor will check that the emulation data actually starts with the `NEXTOR_EMU_DATA` signature, and if that's not the case then it will boot normally without entering disk emulation mode.

#### 7.2.3. Emulation flags

The emulation flags byte tells Nextor to force a VDP frequency and/or the R800 CPU mode right after entering disk emulation mode and before the emulated disk is loaded, and to force the state of the CTRL, SHIFT and 7 boot keys. The byte has the same format in the three places where it exists: the emulation data file header, the one-time emulation data in RAM, and the emulation data pointer in the persistent storage.

| Bit | Meaning |
|:---:|---------|
|  0  | Ignored by Nextor (see below), must be written as 0 |
|  1  | Set to force the VDP to 50Hz |
|  2  | Set to force the VDP to 60Hz |
|  3  | Disable the ghost floppy disk drive: force the CTRL boot key |
|  4  | Disable the MSX-DOS kernels: force the SHIFT boot key |
|  5  | Boot the emulation in R800 mode on a turbo R |
|  6  | Disable the built-in software of the computer: force the 7 boot key |
|  7  | Reserved, must be zero |

Bits 1 and 2 must not be both set; if they are, Nextor currently forces 50Hz, but this shouldn't be relied upon.

The kernel reads the flags **only from the emulation data pointer** (the one in RAM for one-time emulation, or the one in the persistent storage for persistent emulation), never from the emulation data file header. `EMUFILE.COM` is responsible for putting the effective values into the pointer: when it sets up an emulation session it combines the flags stored in the data file header with the options requested in its command line (`-5`/`-6`/`-8`/`-c`/`-s`/`-f`), and writes the result to the pointer. The header flags are thus a stored default that `EMUFILE.COM` reads, not something the kernel reads directly. The `-x` option of `EMUFILE.COM` tells it to ignore the stored flags and use only the ones from the command line.

Bits 3 and 4 exist to save memory in the emulation session: disabling the ghost floppy disk drive (bit 3) and/or the MSX-DOS kernels (bit 4) saves, for each, the 1.5 KB that are allocated in RAM for a drive's FAT copy in MSX-DOS 1 mode. These must take effect before the drives are set up, which is much earlier than the moment when the emulation is entered. So at the very beginning of the boot process, when the state of the boot keys is calculated, Nextor looks for the emulation data pointer that is going to be used (the one in RAM, else the one in the persistent storage) and if one of these bits is set in its flags, the corresponding boot key is handled as pressed. Bit 6 is handled in the same way: the 7 key is handled as pressed, so that the built-in software of the computers that have it is disabled before it can interfere with the boot process (see the 7 key in _[2.10. Boot keys and the boot menu](Nextor_3.0_User_Manual.md#210-boot-keys-and-the-boot-menu)_ in the user manual). The keys are only ever forced to "pressed": a flag that is not set has no effect, whatever the state of the key is otherwise (after applying the boot key inverters, or as set in the one-time boot keys). The user can still change the state of these keys in the boot menu.

For the persistent variant this requires that the driver of the primary controller allows the persistent storage to be read before the driver is initialized; otherwise bits 3, 4 and 6 have no effect for that variant (see ["Supporting the persistent storage" in the Driver Development Guide](Nextor_3.0_Driver_Development_Guide.md#472-supporting-the-persistent-storage)). Also, if the emulation data pointer turns out not to point to an actual emulation data file, the computer boots normally but with the keys forced anyway.

As explained in the previous section, the one-time emulation data in RAM takes precedence over the pointer in the persistent storage.

Bit 0 is ignored because Nextor 2, and the Nextor 3 version of `EMUFILE.COM` prior to the introduction of this byte, stored the logical unit number of the device (which was 1 in practice) in the pointer locations. Thus emulation data pointers written by older versions of `EMUFILE.COM` are handled as having no flags set.

The VDP frequency flags don't have any effect on MSX1 computers, whose VDP has no such setting, and the R800 flag has no effect except on a Turbo-R.

### 7.3. DOS environment load errors

When the Nextor kernel fails to load the DOS environment at boot time, it stores the corresponding DOS error code in the one byte variable `ERR_TO_BASIC`, located at address F245h (a value of zero means "no error"). At the next entry to the BASIC environment the kernel will print the error message that corresponds to the stored code, and then it will clear the variable.

The error codes currently used by the kernel for this mechanism are `.NOCMD` (0AEh) and `.IDOSV` (0ADh), described in _[4. New error codes](#4-new-error-codes)_; but any DOS error code will work, and application programs may make use of this mechanism too.


### 7.4. Persistent storage

The persistent storage is a small non-volatile data area provided by the primary Nextor controller. Nextor uses it to keep the settings that must be known at the very beginning of the boot process, before the device drivers are initialized: which boot keys are inverted, and the emulation data pointer for the persistent disk emulation mode; and also the screen parameters, for computers whose clock chip battery is dead. Programs access it with [the `_PSOPS` function call](#316-persistent-storage-operations-_psops-80h).

The storage is the first 512 bytes of a file named `_NEXTOR.PSF`, with the hidden, system and read only attributes, in the root directory of the first partition of a device of the controller. Some controllers offer none. See ["Supporting the persistent storage" in the Driver Development Guide](Nextor_3.0_Driver_Development_Guide.md#472-supporting-the-persistent-storage) for the details. The settings therefore belong to the storage medium, not to the computer or the cartridge: a different medium has different settings, or none.

The data stored by Nextor is at the very beginning of the storage, and it has the following format:

| Offset | Size | Contents |
|:------:|:----:|----------|
|   +0   |  7   | Signature string `NEXTOR`, zero terminated |
|   +7   |  2   | Size of the data in bytes, including the signature and the checksum (little endian) |
|   +9   |  1   | Version of the data format, currently 1 |
|  +10   |  2   | Boot key inverters, FFFFh if not set. First byte: bits 1 to 7 for the keys 1 to 7. Second byte: bit 4 for SHIFT, bit 5 for CTRL. This is the same format of the two boot key inverter bytes of the kernel ROM. |
|  +12   |  1   | Persistent disk emulation: number of the device that contains the emulation data, 0 or FFh if persistent emulation is not set |
|  +13   |  4   | Persistent disk emulation: absolute device sector number that contains the emulation data (little endian) |
|  +17   |  1   | Persistent disk emulation: emulation flags, see _[7.2.3. Emulation flags](#723-emulation-flags)_ |
|  +18   |  1   | Stored items: bit 0 is set if the screen parameters are stored, the other bits are reserved and must be zero |
|  +19   |  5   | Screen parameters, see below |
|  +24   |  1   | Checksum: the value that makes the sum of all the bytes of the data (as many as the size field says), modulo 256, equal to zero |

Nextor ignores the data (it behaves as if nothing was set) if the signature is not there, if the size is smaller than 25 or bigger than 512, or if the checksum is wrong. Nothing else is required: the storage doesn't need to be initialized in any way before it's used for the first time.

When the boot key inverters are not set, the ones in the kernel ROM are used. When they are set they fully replace the ones in the kernel ROM, they aren't combined. Unused bits should be zero.

The screen parameters are registers 1 to 10 of block 2 of the clock chip, in the same format (see "Contents of block 2" in chapter 5 of the MSX2 Technical Handbook): two registers per byte, the odd numbered one in the low nibble. Thus:

| Offset | Low nibble | High nibble |
|:------:|------------|-------------|
|  +19   | Adjust X   | Adjust Y    |
|  +20   | Bit 0: screen mode (0 or 1), bit 1: interlace mode | Width, low nibble |
|  +21   | Width, high nibble | Foreground color |
|  +22   | Background color | Border color |
|  +23   | Bit 0: function keys displayed, bit 1: key click, bit 2: non-MSX printer, bit 3: cassette at 2400 bauds | Beep: bits 3-2 are the tone minus 1, bits 1-0 are the volume minus 1 |

The adjust values are the opposite of the ones passed to `SET ADJUST` (so `SET ADJUST(2,-3)` is stored as X=-2 and Y=3, in two's complement), which makes the byte at +19 have the same format as VDP register 18. The parameters are stored with `CALL SETSCREEN` (see _[3.6.18. The CALL SETSCREEN command](Nextor_3.0_User_Manual.md#3618-the-call-setscreen-command)_ in the user manual), and applied at boot time: on MSX2 and newer by writing them to the clock chip (and to VDP register 18), on MSX1 by setting the corresponding system variables. They are ignored if the width is 0 or bigger than 80 (32 for screen mode 1).

The size of the data is stored explicitly because future versions of Nextor might store more data. When that happens the new fields will be added after the existing ones, right before the checksum, and the version number will be increased; the existing fields will never change their position nor their meaning. Thus a program that manipulates this data must follow these rules:

* Accept a version number higher than the one it knows about, and use the fields it knows about.
* When modifying the data, keep the size field and all the bytes that it doesn't know about, and recalculate the checksum (over as many bytes as the size field says).
* When there's no valid data, create it from scratch: the signature, a size of 25, version 1, FFFFh for the boot key inverters, zeros for the emulation data pointer, the stored items and the screen parameters, and the checksum.

Programs can use the rest of the storage, past the data stored by Nextor, for whatever they want (as programs have always done with the non-volatile memory of the clock chip); Nextor never reads nor modifies it. Since the data stored by Nextor could grow in future versions, it's recommended to use first the space at the end of the storage. Keep in mind that the storage is small: 512 bytes in total, of which Nextor uses the first 25.

The persistent storage is read at boot time unless the 0 key is pressed. Nextor writes to it only when `CALL BOOTKEYS`, `CALL EMUKILL` or `CALL SETSCREEN` are executed.

## 8. Development helpers

### 8.1. The Nextor SDK

Nextor ships with a Software Development Kit (SDK): a collection of files containing constants, macros, data structure definitions and ready to use helper routines that make it easier to write Nextor-aware drivers and programs. It lives in the [`sdk`](https://github.com/Konamiman/Nextor/tree/HEAD/sdk) directory of the Nextor source repository, and it supports development in both assembler (for [Nestor80](https://github.com/Konamiman/Nestor80)) and C (for [SDCC](https://sdcc.sourceforge.net/)).

The [SDK's README file](https://github.com/Konamiman/Nextor/blob/HEAD/sdk/README.md) explains the general organization of the SDK files and how to bring it into your projects. You can look at the code comments in the SDK files themselves to know what kind of code, constants or macros each holds. Finally, if you are starting from scratch, [the `templates` directory in the SDK](https://github.com/Konamiman/Nextor/tree/HEAD/sdk/templates) can be useful for you in order to bootstrap your project.

### 8.2. The Docker development image

As an alternative to installing Nestor80 and SDCC in your machine, you can use the dedicated Nextor development Docker image. The image is published as `ghcr.io/konamiman/nextor-dev`. See [the README file in the `docker` directory](https://github.com/Konamiman/Nextor/blob/HEAD/docker/README.md) for usage details.