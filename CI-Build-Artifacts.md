This is a quick table of the artifacts produced automatically by Github Actions. For more information on compiler support in K95, see [Compiler Support](../blob/master/doc/compilers.md).

Some of these artifacts are used for release builds for modern windows systems, while the builds for vintage windows (95, NT 3.x) are done manually with Visual C++ 6.0 and 2.0. Due to licensing restrictions these compilers can't be run from Github Actions (though they do work fine on modern Windows). The rest are just to detect accidental breakage in unusual build configurations or compilers that would otherwise be rarely tested.

Abbreviations in this table:
* CPU: CPU Architecture. One of: x86, x64, Itanium/IA64, ARM32, ARM64
* OS: Minimum Windows (or OS/2) version
* DLR: The graphical dialer/connection manager
* K4W: MIT Kerberos for Windows
* SLAT: Meridian SuperLAT

<table>
<tr>
<th>Name</th>
<th>Compiler</th>
<th>Job</th>
<th>CPU</th>
<th>OS</th>
<th>ZLIB</th>
<th>SSH</th>
<th>SSL</th>
<th>DLR</th>
<th>SRP</th>
<th>K4W</th>
<th>SLAT</th>
<th>Notes</th>
</tr>

<tr>
<td>k2-ow1.9-x86</td> <!-- name -->
<td>OW 1.9</td> <!-- compiler -->
<td>Build-OpenWatcom19-OS2</td> <!-- job -->
<td>x86</td> <!-- CPU -->
<td>32bit OS/2</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>❌</td> <!-- ssh? -->
<td>❌</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>Zip of full build result</td> <!-- Notes-->
</tr>
<tr>
<td>k2-full-install</td> <!-- name -->
<td>OW 1.9</td> <!-- compiler -->
<td>Build-OpenWatcom19-OS2</td> <!-- job -->
<td>x86</td> <!-- CPU -->
<td>32bit OS/2</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>❌</td> <!-- ssh? -->
<td>❌</td> <!-- ssl? -->
<td>✅</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>OS/2 install distribution. Excludes IBM TCP/IP 2.0-4.0 interface DLL (SDK licensing issues).</td> <!-- Notes-->
</tr>
<tr>
<td>k2-full-install</td> <!-- name -->
<td>OW 1.9</td> <!-- compiler -->
<td>Build-OpenWatcom19-OS2</td> <!-- job -->
<td>x86</td> <!-- CPU -->
<td>32bit OS/2</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>❌</td> <!-- ssh? -->
<td>❌</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>OS/2 install distribution. Excludes the dialer (broken), and IBM TCP/IP 2.0-4.0 interface DLL (SDK licensing issues).</td> <!-- Notes-->
</tr>

<tr>
<td>k95-mingw64-cross</td> <!-- name -->
<td>MinGW-w64</td> <!-- compiler -->
<td>Build-MinGW64-Linux</td> <!-- job -->
<td>x64</td> <!-- CPU -->
<td>XP 64bit SP3 ?</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>❌</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>for confirming MinGW builds still work</td> <!-- Notes-->
</tr>

<tr>
<td>k95-ow1.9-x86, dialer-ow1.9-x86</td> <!-- name -->
<td>OW 1.9</td> <!-- compiler -->
<td>Build-OpenWatcom19-Win32</td> <!-- job -->
<td>x86</td> <!-- CPU -->
<td>NT 3.51</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>❌</td> <!-- ssh? -->
<td>❌</td> <!-- ssl? -->
<td>✅</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>Dialer is in separate artifact</td> <!-- Notes-->
</tr>

<tr>
<td>k95-ow1.9-x86-nt350</td> <!-- name -->
<td>OW 1.9</td> <!-- compiler -->
<td>Built-OpenWatcom19-Win32-NT-Legacy</td> <!-- job -->
<td>x86</td> <!-- CPU -->
<td>NT 3.50</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>❌</td> <!-- ssh? -->
<td>❌</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>Test build of NT 3.1/3.50 code. Artifact doesn't actually run (OpenWatcom RTL issue)</td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc10-ia64</td> <!-- name -->
<td>Visual C++ 2010</td> <!-- compiler -->
<td>Build-PSDK71 (ia64)</td> <!-- job -->
<td>IA64</td> <!-- CPU -->
<td>?</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>❌</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>Used for IA64 Release Builds</td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc14-x64</td> <!-- name -->
<td>Visual C++ 2015</td> <!-- compiler -->
<td>Build-VisualCxx (x64, 14)</td> <!-- job -->
<td>x64</td> <!-- CPU -->
<td>?</td> <!-- Min Windows -->
<td>✅</td> <!-- zlib? -->
<td>✅</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td></td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc14-x86</td> <!-- name -->
<td>Visual C++ 2015</td> <!-- compiler -->
<td>Build-VisualCxx (x86, 14)</td> <!-- job -->
<td>x86</td> <!-- CPU -->
<td>?</td> <!-- Min Windows -->
<td>✅</td> <!-- zlib? -->
<td>✅</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td></td> <!-- Notes-->
</tr>


<tr>
<td>k95-vc14.2-x64</td> <!-- name -->
<td>Visual C++ 2019</td> <!-- compiler -->
<td>Build-VisualCxx (x64, 14.2)</td> <!-- job -->
<td>x64</td> <!-- CPU -->
<td>XP SP3</td> <!-- Min Windows -->
<td>✅</td> <!-- zlib? -->
<td>✅</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>Used for x86-64 Release Builds</td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc14.2-x86</td> <!-- name -->
<td>Visual C++ 2019</td> <!-- compiler -->
<td>Build-VisualCxx (x86, 14.2)</td> <!-- job -->
<td>x86</td> <!-- CPU -->
<td>XP SP3</td> <!-- Min Windows -->
<td>✅</td> <!-- zlib? -->
<td>✅</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>Used for x86 Release Builds</td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc14.3-x64</td> <!-- name -->
<td>Visual C++ 2022</td> <!-- compiler -->
<td>Build-VisualCxx (x64, 14.3)</td> <!-- job -->
<td>x64</td> <!-- CPU -->
<td>Vista?</td> <!-- Min Windows -->
<td>✅</td> <!-- zlib? -->
<td>✅</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td></td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc14.3-x64</td> <!-- name -->
<td>Visual C++ 2022</td> <!-- compiler -->
<td>Build-VisualCxx (x64_arm, 14.3)</td> <!-- job -->
<td>ARM32</td> <!-- CPU -->
<td>?</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>✅</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>Used for ARM32 Release Builds</td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc14.3-x64</td> <!-- name -->
<td>Visual C++ 2022</td> <!-- compiler -->
<td>Build-VisualCxx (x64_arm64, 14.3)</td> <!-- job -->
<td>ARM64</td> <!-- CPU -->
<td>?</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>✅</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>Used for ARM64 Release Builds</td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc14.3-x86</td> <!-- name -->
<td>Visual C++ 2022</td> <!-- compiler -->
<td>Build-VisualCxx (x86, 14.3)</td> <!-- job -->
<td>x86</td> <!-- CPU -->
<td>Vista?</td> <!-- Min Windows -->
<td>✅</td> <!-- zlib? -->
<td>✅</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td></td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc7.1-x86</td> <!-- name -->
<td>Visual C++ 2003 Toolkit</td> <!-- compiler -->
<td>Build-VCT2003-PSDK2003 (no)</td> <!-- job -->
<td>x86</td> <!-- CPU -->
<td>NT4</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>❌</td> <!-- ssh? -->
<td>❌</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td>For confirming compatibility with the Visual C++ 2003 Toolkit, oldest free Visual C++</td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc7.1-x86-insecure</td> <!-- name -->
<td>Visual C++ 2003 Toolkit</td> <!-- compiler -->
<td>Build-VCT2003-PSDK2003 (yes)</td> <!-- job -->
<td>x86</td> <!-- CPU -->
<td>NT4</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>❌</td> <!-- ssh? -->
<td>✅</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>✅</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>✅</td> <!-- SuperLAT -->
<td>Only for checking build status of insecure legacy dependencies. SuperLAT may have license issues.</td> <!-- Notes-->
</tr>

<tr>
<td>k95-vc8-ia64</td> <!-- name -->
<td>Visual C++ 2005</td> <!-- compiler -->
<td>Build-PSDK2003SP1-IA64</td> <!-- job -->
<td>IA64</td> <!-- CPU -->
<td>XP 64-bit?</td> <!-- Min Windows -->
<td>❌</td> <!-- zlib? -->
<td>❌</td> <!-- ssh? -->
<td>❌</td> <!-- ssl? -->
<td>❌</td> <!-- dialer? -->
<td>❌</td> <!-- srp? -->
<td>❌</td> <!-- Kerberos -->
<td>❌</td> <!-- SuperLAT -->
<td></td> <!-- Notes-->
</tr>

</table>