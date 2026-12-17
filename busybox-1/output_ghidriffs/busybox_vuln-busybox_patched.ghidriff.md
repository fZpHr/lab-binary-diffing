# busybox_vuln-busybox_patched Diff

# TOC

* [Visual Chart Diff](#visual-chart-diff)
* [Metadata](#metadata)
	* [Ghidra Diff Engine](#ghidra-diff-engine)
		* [Command Line](#command-line)
	* [Binary Metadata Diff](#binary-metadata-diff)
	* [Program Options](#program-options)
	* [Diff Stats](#diff-stats)
	* [Strings](#strings)
* [Deleted](#deleted)
	* [FUN_0002b41c](#fun_0002b41c)
	* [FUN_000aea24](#fun_000aea24)
	* [FUN_000c9b28](#fun_000c9b28)
	* [FUN_000da404](#fun_000da404)
* [Added](#added)
	* [FUN_000da5bc](#fun_000da5bc)
* [Modified](#modified)
	* [FUN_000df770](#fun_000df770)
* [Modified (No Code Changes)](#modified-no-code-changes)
	* [FUN_0002b358](#fun_0002b358)

# Visual Chart Diff



```mermaid

flowchart LR

FUN_000df770-0-old<--Match 97%-->FUN_000df770-0-new

subgraph busybox_patched
    FUN_000df770-0-new
    subgraph Added
direction LR
FUN_000da5bc
end
end

subgraph busybox_vuln
    FUN_000df770-0-old
    subgraph Deleted
direction LR
FUN_0002b41c
    FUN_000aea24
    FUN_000c9b28
    FUN_000da404
end
end

```


```mermaid
pie showData
    title Function Matches - 99.9388%
"unmatched_funcs_len" : 5
"matched_funcs_len" : 8161
```



```mermaid
pie showData
    title Matched Function Similarity - 99.8162%
"matched_funcs_with_code_changes_len" : 1
"matched_funcs_with_non_code_changes_len" : 14
"matched_funcs_no_changes_len" : 8146
```

# Metadata

## Ghidra Diff Engine

### Command Line

#### Captured Command Line


```
ghidriff --project-location ghidra_projects --project-name ghidriff --symbols-path symbols --gzfs-path gzfs --threaded --log-level INFO --file-log-level INFO --log-path ghidriff.log --min-func-len 10 --max-one-to-many-bucket 100 --switch-repair --gdt [] --bsim --bsim-max-pairs 25000000 --bsim-timeout 1800 --bsim-max-external-pairs 25000000 --max-ram-percent 60.0 --jvm-args [] --decompiler-timeout 60 --max-section-funcs 200 busybox_vuln busybox_patched
```


#### Verbose Args


<details>

```
--old ['./bins/busybox_vuln'] --new [['./bins/busybox_patched']] --engine VersionTrackingDiff --output-path ghidriffs --summary False --project-location ghidra_projects --project-name ghidriff --symbols-path symbols --gzfs-path gzfs --base-address None --program-options None --threaded True --force-analysis False --force-diff False --no-symbols False --log-level INFO --file-log-level INFO --log-path ghidriff.log --va False --min-func-len 10 --use-calling-counts False --max-one-to-many-bucket 100 --emit-asm-diff False --align-names False --align-unresolved False --switch-repair True --pcode-gate False --gdt [] --bsim True --bsim-full False --bsim-max-pairs 25000000 --bsim-accept-seeds False --bsim-timeout 1800 --bsim-max-external-pairs 25000000 --max-ram-percent 60.0 --print-flags False --jvm-args [] --decompiler-timeout 60 --side-by-side False --max-section-funcs 200 --md-title None
```


</details>

## Binary Metadata Diff


```diff
--- busybox_vuln Meta
+++ busybox_patched Meta
@@ -1,37 +1,37 @@
-Program Name: busybox_vuln
+Program Name: busybox_patched
 Language ID: ARM:LE:32:v8 (1.108)
 Compiler ID: default
 Processor: ARM
 Endian: Little
 Address Size: 32
 Minimum Address: 00010000
 Maximum Address: _elfSectionHeaders::00000437
-# of Bytes: 1191249
+# of Bytes: 1191257
 # of Memory Blocks: 29
-# of Instructions: 233727
-# of Defined Data: 23907
-# of Functions: 4085
-# of Symbols: 15246
+# of Instructions: 233551
+# of Defined Data: 23898
+# of Functions: 4081
+# of Symbols: 15244
 # of Data Types: 241
 # of Data Type Categories: 41
 Analyzed: true
 Created With Ghidra Version: 12.2
-Date Created: Thu Dec 17 20:33:05 CET 2026
+Date Created: Thu Dec 17 20:33:06 CET 2026
 ELF File Type: executable
-ELF Note[GNU BuildId]: 0ef971ce6e6de35aab7403a6174a5f9db0b4164d
+ELF Note[GNU BuildId]: 18308f56bc069b86f94f924c4ac3168e1491895e
 ELF Note[required kernel ABI]: Linux 3.2.0
 ELF Original Image Base: 0x10000
 ELF Prelinked: false
 Executable Format: Executable and Linking Format (ELF)
-Executable Location: /root/busybox-patchdiff/bins/busybox_vuln
-Executable MD5: 2264da1264428eb6261c075b2a133ea1
-Executable SHA256: 33e0d3e292dca90b8419779c9faff052a803869cd542244be2a9037529e70b04
-FSRL: file:///root/busybox-patchdiff/bins/busybox_vuln?MD5=2264da1264428eb6261c075b2a133ea1
+Executable Location: /root/busybox-patchdiff/bins/busybox_patched
+Executable MD5: ebb51fa9299ac3deb76644c829805a79
+Executable SHA256: eb4e258cb82fe4ac8db8a9667e37747f725d4d2a3e6ca36a3a3b8b2bef34197c
+FSRL: file:///root/busybox-patchdiff/bins/busybox_patched?MD5=ebb51fa9299ac3deb76644c829805a79
 Preferred Root Namespace Category: 
 Relocatable: false
 Required Library [    0]: libm.so.6
 Required Library [    1]: libresolv.so.2
 Required Library [    2]: libc.so.6
 Required Library [    3]: ld-linux.so.3
 Should Ask To Analyze: false
 Source Languages: 

```


## Program Options


<details>
<summary>Ghidra busybox_vuln Decompiler Options</summary>


|Decompiler Option|Value|
| :---: | :---: |
|Prototype Evaluation|__stdcall|

</details>


<details>
<summary>Ghidra busybox_vuln Specification extensions Options</summary>


|Specification extensions Option|Value|
| :---: | :---: |
|FormatVersion|0|
|VersionCounter|0|

</details>


<details>
<summary>Ghidra busybox_vuln Analyzers Options</summary>


|Analyzers Option|Value|
| :---: | :---: |
|ARM Aggressive Instruction Finder|false|
|ARM Constant Reference Analyzer|true|
|ARM Constant Reference Analyzer.Create Data from pointer|false|
|ARM Constant Reference Analyzer.Function parameter/return Pointer analysis|true|
|ARM Constant Reference Analyzer.Max Threads|2|
|ARM Constant Reference Analyzer.Min absolute reference|4|
|ARM Constant Reference Analyzer.Require pointer param data type|false|
|ARM Constant Reference Analyzer.Speculative reference max|256|
|ARM Constant Reference Analyzer.Speculative reference min|1024|
|ARM Constant Reference Analyzer.Stored Value Pointer analysis|true|
|ARM Constant Reference Analyzer.Switch Table Recovery|false|
|ARM Constant Reference Analyzer.Trust values read from writable memory|true|
|ARM Symbol|true|
|ASCII Strings|true|
|ASCII Strings.Create Strings Containing Existing Strings|true|
|ASCII Strings.Create Strings Containing References|true|
|ASCII Strings.Force Model Reload|false|
|ASCII Strings.Minimum String Length|LEN_5|
|ASCII Strings.Model File|StringModel.sng|
|ASCII Strings.Require Null Termination for String|true|
|ASCII Strings.Search Only in Accessible Memory Blocks|true|
|ASCII Strings.String Start Alignment|ALIGN_1|
|ASCII Strings.String end alignment|4|
|Aggressive Instruction Finder|false|
|Aggressive Instruction Finder.Create Analysis Bookmarks|true|
|Apply Data Archives|true|
|Apply Data Archives.Archive Chooser|[Auto-Detect]|
|Apply Data Archives.Create Analysis Bookmarks|true|
|Apply Data Archives.GDT User File Archive Path|None|
|Apply Data Archives.User Project Archive Path|None|
|Call Convention ID|true|
|Call Convention ID.Analysis Decompiler Timeout (sec)|60|
|Call-Fixup Installer|true|
|Condense Filler Bytes|false|
|Condense Filler Bytes.Filler Value|Auto|
|Condense Filler Bytes.Minimum number of sequential bytes|1|
|Create Address Tables|true|
|Create Address Tables.Allow Offcut References|false|
|Create Address Tables.Auto Label Table|false|
|Create Address Tables.Create Analysis Bookmarks|true|
|Create Address Tables.Maxmimum Pointer Distance|16777215|
|Create Address Tables.Minimum Pointer Address|4132|
|Create Address Tables.Minimum Table Size|3|
|Create Address Tables.Pointer Alignment|1|
|Create Address Tables.Relocation Table Guide|true|
|Create Address Tables.Table Alignment|4|
|DWARF|true|
|DWARF.Add Inlined Functions Comments|false|
|DWARF.Add Lexical Block Comments|false|
|DWARF.Copy External Debug File Symbols|true|
|DWARF.Create Enums from Macros|IGNORE_COMMAND_LINE|
|DWARF.Create Function Signatures|true|
|DWARF.Debug Strings Charset||
|DWARF.Default Calling Convention||
|DWARF.Ignore Parameter Storage Info|false|
|DWARF.Import Data Types|true|
|DWARF.Import Functions|true|
|DWARF.Import Local Variable Info|true|
|DWARF.Import Source Line Info|true|
|DWARF.Maximum Source Map Entry Length|2000|
|DWARF.Output DWARF DIE Info|false|
|DWARF.Output Source Info|false|
|DWARF.Output Storage Info|false|
|DWARF.Try To Pack Structs|true|
|Data Reference|true|
|Data Reference.Address Table Alignment|1|
|Data Reference.Address Table Minimum Size|3|
|Data Reference.Align End of Strings|false|
|Data Reference.Ascii String References|true|
|Data Reference.Create Address Tables|false|
|Data Reference.Minimum String Length|5|
|Data Reference.References to Pointers|false|
|Data Reference.Relocation Table Guide|true|
|Data Reference.Respect Execute Flag|true|
|Data Reference.Subroutine References|true|
|Data Reference.Switch Table References|false|
|Data Reference.Unicode String References|true|
|Decompiler Parameter ID|false|
|Decompiler Parameter ID.Analysis Clear Level|ANALYSIS|
|Decompiler Parameter ID.Analysis Decompiler Timeout (sec)|60|
|Decompiler Parameter ID.Commit Data Types|true|
|Decompiler Parameter ID.Commit Void Return Values|false|
|Decompiler Parameter ID.Prototype Evaluation|__stdcall|
|Decompiler Switch Analysis|true|
|Decompiler Switch Analysis.Analysis Decompiler Timeout (sec)|60|
|Demangler GNU|true|
|Demangler GNU.Apply Function Calling Conventions|true|
|Demangler GNU.Apply Function Signatures|true|
|Demangler GNU.Demangle Only Known Mangled Symbols|false|
|Demangler GNU.Demangler Format|AUTO|
|Demangler GNU.Timeout (seconds)|3|
|Demangler GNU.Use Deprecated Demangler|false|
|Demangler GNU.Use Standard Text Replacements|true|
|Disassemble Entry Points|true|
|Disassemble Entry Points.Respect Execute Flag|true|
|ELF Scalar Operand References|false|
|ELF Scalar Operand References.Relocation Table Guide|true|
|Embedded Media|true|
|Embedded Media.Create Analysis Bookmarks|true|
|External Entry References|true|
|External Symbol Resolver|true|
|Function ID|true|
|Function ID.Always Apply FID Labels|false|
|Function ID.Create Analysis Bookmarks|true|
|Function ID.Ignore Database Filters|false|
|Function ID.Instruction Count Threshold|14.6|
|Function ID.Multiple Match Threshold|30.0|
|Function Start Pre Search|true|
|Function Start Pre Search.Bookmark Functions|false|
|Function Start Pre Search.Search Data Blocks|false|
|Function Start Search|true|
|Function Start Search After Code|true|
|Function Start Search After Code.Bookmark Functions|false|
|Function Start Search After Code.Search Data Blocks|false|
|Function Start Search After Data|true|
|Function Start Search After Data.Bookmark Functions|false|
|Function Start Search After Data.Search Data Blocks|false|
|Function Start Search.Bookmark Functions|false|
|Function Start Search.Search Data Blocks|false|
|GCC Exception Handlers|true|
|GCC Exception Handlers.Create Try Catch Comments|true|
|Non-Returning Functions - Discovered|true|
|Non-Returning Functions - Discovered.Create Analysis Bookmarks|true|
|Non-Returning Functions - Discovered.Function Non-return Threshold|3|
|Non-Returning Functions - Discovered.Repair Flow Damage|true|
|Non-Returning Functions - Known|true|
|Non-Returning Functions - Known.Create Analysis Bookmarks|true|
|Reference|true|
|Reference.Address Table Alignment|1|
|Reference.Address Table Minimum Size|3|
|Reference.Align End of Strings|false|
|Reference.Ascii String References|true|
|Reference.Create Address Tables|false|
|Reference.Minimum String Length|5|
|Reference.References to Pointers|false|
|Reference.Relocation Table Guide|true|
|Reference.Respect Execute Flag|true|
|Reference.Subroutine References|true|
|Reference.Switch Table References|false|
|Reference.Unicode String References|true|
|Shared Return Calls|true|
|Shared Return Calls.Allow Conditional Jumps|false|
|Shared Return Calls.Assume Contiguous Functions Only|false|
|Source Language Support|true|
|Source Language Support.Add specification extensions|true|
|Stack|true|
|Stack.Create Local Variables|true|
|Stack.Create Param Variables|false|
|Stack.Max Threads|2|
|Subroutine References|true|
|Subroutine References.Create Thunks Early|true|
|Variadic Function Signature Override|true|
|Variadic Function Signature Override.Create Analysis Bookmarks|false|

</details>


<details>
<summary>Ghidra busybox_patched Decompiler Options</summary>


|Decompiler Option|Value|
| :---: | :---: |
|Prototype Evaluation|__stdcall|

</details>


<details>
<summary>Ghidra busybox_patched Specification extensions Options</summary>


|Specification extensions Option|Value|
| :---: | :---: |
|FormatVersion|0|
|VersionCounter|0|

</details>


<details>
<summary>Ghidra busybox_patched Analyzers Options</summary>


|Analyzers Option|Value|
| :---: | :---: |
|ARM Aggressive Instruction Finder|false|
|ARM Constant Reference Analyzer|true|
|ARM Constant Reference Analyzer.Create Data from pointer|false|
|ARM Constant Reference Analyzer.Function parameter/return Pointer analysis|true|
|ARM Constant Reference Analyzer.Max Threads|2|
|ARM Constant Reference Analyzer.Min absolute reference|4|
|ARM Constant Reference Analyzer.Require pointer param data type|false|
|ARM Constant Reference Analyzer.Speculative reference max|256|
|ARM Constant Reference Analyzer.Speculative reference min|1024|
|ARM Constant Reference Analyzer.Stored Value Pointer analysis|true|
|ARM Constant Reference Analyzer.Switch Table Recovery|false|
|ARM Constant Reference Analyzer.Trust values read from writable memory|true|
|ARM Symbol|true|
|ASCII Strings|true|
|ASCII Strings.Create Strings Containing Existing Strings|true|
|ASCII Strings.Create Strings Containing References|true|
|ASCII Strings.Force Model Reload|false|
|ASCII Strings.Minimum String Length|LEN_5|
|ASCII Strings.Model File|StringModel.sng|
|ASCII Strings.Require Null Termination for String|true|
|ASCII Strings.Search Only in Accessible Memory Blocks|true|
|ASCII Strings.String Start Alignment|ALIGN_1|
|ASCII Strings.String end alignment|4|
|Aggressive Instruction Finder|false|
|Aggressive Instruction Finder.Create Analysis Bookmarks|true|
|Apply Data Archives|true|
|Apply Data Archives.Archive Chooser|[Auto-Detect]|
|Apply Data Archives.Create Analysis Bookmarks|true|
|Apply Data Archives.GDT User File Archive Path|None|
|Apply Data Archives.User Project Archive Path|None|
|Call Convention ID|true|
|Call Convention ID.Analysis Decompiler Timeout (sec)|60|
|Call-Fixup Installer|true|
|Condense Filler Bytes|false|
|Condense Filler Bytes.Filler Value|Auto|
|Condense Filler Bytes.Minimum number of sequential bytes|1|
|Create Address Tables|true|
|Create Address Tables.Allow Offcut References|false|
|Create Address Tables.Auto Label Table|false|
|Create Address Tables.Create Analysis Bookmarks|true|
|Create Address Tables.Maxmimum Pointer Distance|16777215|
|Create Address Tables.Minimum Pointer Address|4132|
|Create Address Tables.Minimum Table Size|3|
|Create Address Tables.Pointer Alignment|1|
|Create Address Tables.Relocation Table Guide|true|
|Create Address Tables.Table Alignment|4|
|DWARF|true|
|DWARF.Add Inlined Functions Comments|false|
|DWARF.Add Lexical Block Comments|false|
|DWARF.Copy External Debug File Symbols|true|
|DWARF.Create Enums from Macros|IGNORE_COMMAND_LINE|
|DWARF.Create Function Signatures|true|
|DWARF.Debug Strings Charset||
|DWARF.Default Calling Convention||
|DWARF.Ignore Parameter Storage Info|false|
|DWARF.Import Data Types|true|
|DWARF.Import Functions|true|
|DWARF.Import Local Variable Info|true|
|DWARF.Import Source Line Info|true|
|DWARF.Maximum Source Map Entry Length|2000|
|DWARF.Output DWARF DIE Info|false|
|DWARF.Output Source Info|false|
|DWARF.Output Storage Info|false|
|DWARF.Try To Pack Structs|true|
|Data Reference|true|
|Data Reference.Address Table Alignment|1|
|Data Reference.Address Table Minimum Size|3|
|Data Reference.Align End of Strings|false|
|Data Reference.Ascii String References|true|
|Data Reference.Create Address Tables|false|
|Data Reference.Minimum String Length|5|
|Data Reference.References to Pointers|false|
|Data Reference.Relocation Table Guide|true|
|Data Reference.Respect Execute Flag|true|
|Data Reference.Subroutine References|true|
|Data Reference.Switch Table References|false|
|Data Reference.Unicode String References|true|
|Decompiler Parameter ID|false|
|Decompiler Parameter ID.Analysis Clear Level|ANALYSIS|
|Decompiler Parameter ID.Analysis Decompiler Timeout (sec)|60|
|Decompiler Parameter ID.Commit Data Types|true|
|Decompiler Parameter ID.Commit Void Return Values|false|
|Decompiler Parameter ID.Prototype Evaluation|__stdcall|
|Decompiler Switch Analysis|true|
|Decompiler Switch Analysis.Analysis Decompiler Timeout (sec)|60|
|Demangler GNU|true|
|Demangler GNU.Apply Function Calling Conventions|true|
|Demangler GNU.Apply Function Signatures|true|
|Demangler GNU.Demangle Only Known Mangled Symbols|false|
|Demangler GNU.Demangler Format|AUTO|
|Demangler GNU.Timeout (seconds)|3|
|Demangler GNU.Use Deprecated Demangler|false|
|Demangler GNU.Use Standard Text Replacements|true|
|Disassemble Entry Points|true|
|Disassemble Entry Points.Respect Execute Flag|true|
|ELF Scalar Operand References|false|
|ELF Scalar Operand References.Relocation Table Guide|true|
|Embedded Media|true|
|Embedded Media.Create Analysis Bookmarks|true|
|External Entry References|true|
|External Symbol Resolver|true|
|Function ID|true|
|Function ID.Always Apply FID Labels|false|
|Function ID.Create Analysis Bookmarks|true|
|Function ID.Ignore Database Filters|false|
|Function ID.Instruction Count Threshold|14.6|
|Function ID.Multiple Match Threshold|30.0|
|Function Start Pre Search|true|
|Function Start Pre Search.Bookmark Functions|false|
|Function Start Pre Search.Search Data Blocks|false|
|Function Start Search|true|
|Function Start Search After Code|true|
|Function Start Search After Code.Bookmark Functions|false|
|Function Start Search After Code.Search Data Blocks|false|
|Function Start Search After Data|true|
|Function Start Search After Data.Bookmark Functions|false|
|Function Start Search After Data.Search Data Blocks|false|
|Function Start Search.Bookmark Functions|false|
|Function Start Search.Search Data Blocks|false|
|GCC Exception Handlers|true|
|GCC Exception Handlers.Create Try Catch Comments|true|
|Non-Returning Functions - Discovered|true|
|Non-Returning Functions - Discovered.Create Analysis Bookmarks|true|
|Non-Returning Functions - Discovered.Function Non-return Threshold|3|
|Non-Returning Functions - Discovered.Repair Flow Damage|true|
|Non-Returning Functions - Known|true|
|Non-Returning Functions - Known.Create Analysis Bookmarks|true|
|Reference|true|
|Reference.Address Table Alignment|1|
|Reference.Address Table Minimum Size|3|
|Reference.Align End of Strings|false|
|Reference.Ascii String References|true|
|Reference.Create Address Tables|false|
|Reference.Minimum String Length|5|
|Reference.References to Pointers|false|
|Reference.Relocation Table Guide|true|
|Reference.Respect Execute Flag|true|
|Reference.Subroutine References|true|
|Reference.Switch Table References|false|
|Reference.Unicode String References|true|
|Shared Return Calls|true|
|Shared Return Calls.Allow Conditional Jumps|false|
|Shared Return Calls.Assume Contiguous Functions Only|false|
|Source Language Support|true|
|Source Language Support.Add specification extensions|true|
|Stack|true|
|Stack.Create Local Variables|true|
|Stack.Create Param Variables|false|
|Stack.Max Threads|2|
|Subroutine References|true|
|Subroutine References.Create Thunks Early|true|
|Variadic Function Signature Override|true|
|Variadic Function Signature Override.Create Analysis Bookmarks|false|

</details>

## Diff Stats



|Stat|Value|
| :---: | :---: |
|ambiguous_modified_len|0|
|added_funcs_len|1|
|deleted_funcs_len|4|
|modified_funcs_len|15|
|added_symbols_len|0|
|deleted_symbols_len|0|
|diff_time|26.358532190322876|
|deleted_strings_len|1|
|added_strings_len|2|
|match_types|Counter({'ExactBytesFunctionHasher': 1721, 'ExactInstructionsFunctionHasher': 1066, 'SymbolsHash': 408, 'ExternalsName': 403, 'BSIM': 35, 'StructuralGraphHash': 31, 'BulkInstructionHash': 6, 'StringsRefsHasher': 3, 'StructuralGraphExactHash': 1, 'ExactMnemonicsFunctionHasher': 1})|
|items_to_process|20|
|diff_types|Counter({'refcount': 12, 'calling': 12, 'called': 8, 'name': 7, 'fullname': 7, 'sig': 7, 'address': 7, 'length': 5, 'code': 1})|
|unmatched_funcs_len|5|
|total_funcs_len|8166|
|matched_funcs_len|8161|
|matched_funcs_with_code_changes_len|1|
|matched_funcs_with_non_code_changes_len|14|
|matched_funcs_no_changes_len|8146|
|match_func_similarity_percent|99.8162%|
|func_match_overall_percent|99.9388%|
|first_matches|Counter({'ExactBytesFunctionHasher': 1721, 'ExactInstructionsFunctionHasher': 1066, 'SymbolsHash': 408, 'StructuralGraphHash': 31, 'BSIM': 22, 'BulkInstructionHash': 6, 'StringsRefsHasher': 3, 'StructuralGraphExactHash': 1, 'ExactMnemonicsFunctionHasher': 1})|
|bsim|{'status': 'ran', 'nodes': [486, 482], 'phase_seconds': {'vectors': 5.1, 'count': 0.1, 'discover': 0.8, 'seeds': 0.1, 'matching': 0.0}, 'candidate_pairs': 162887, 'matches': 35, 'seconds': 6.3}|



```mermaid
pie showData
    title All Matches
"SymbolsHash" : 408
"ExternalsName" : 403
"BSIM" : 35
"ExactBytesFunctionHasher" : 1721
"ExactInstructionsFunctionHasher" : 1066
"StructuralGraphExactHash" : 1
"ExactMnemonicsFunctionHasher" : 1
"BulkInstructionHash" : 6
"StringsRefsHasher" : 3
"StructuralGraphHash" : 31
```



```mermaid
pie showData
    title First Matches
"SymbolsHash" : 408
"ExactBytesFunctionHasher" : 1721
"ExactInstructionsFunctionHasher" : 1066
"StructuralGraphExactHash" : 1
"ExactMnemonicsFunctionHasher" : 1
"BSIM" : 22
"BulkInstructionHash" : 6
"StringsRefsHasher" : 3
"StructuralGraphHash" : 31
```



```mermaid
pie showData
    title Diff Stats
"added_funcs_len" : 1
"deleted_funcs_len" : 4
"modified_funcs_len" : 15
```



```mermaid
pie showData
    title Symbols
"added_symbols_len" : 0
"deleted_symbols_len" : 0
```

## Strings



```mermaid
pie showData
    title Strings
"deleted_strings_len" : 1
"added_strings_len" : 2
```

### Strings Diff


```diff
--- deleted strings
+++ added strings
@@ -1 +1,2 @@
-s_FIN_WAIT2
+s_CLOSE
+s_STREAM

```


### String References

#### Old



|String|Ref Count|Ref Func|
| :---: | :---: | :---: |
|s_FIN_WAIT2_00111c0a|1||

#### New



|String|Ref Count|Ref Func|
| :---: | :---: | :---: |
|s_CLOSE_00111c26|1||
|s_STREAM_00111bdb|1||

# Deleted

## FUN_0002b41c

### Function Meta



|Key|busybox_vuln|
| :---: | :---: |
|name|FUN_0002b41c|
|fullname|FUN_0002b41c|
|refcount|1|
|length|368|
|called|<EXTERNAL>::__printf_chk<br><EXTERNAL>::listxattr<br><EXTERNAL>::llistxattr<br><EXTERNAL>::putchar_unlocked<br><EXTERNAL>::strlen<br>FUN_00018398<br>FUN_00019024<br>FUN_0002b358<br>FUN_000f651c<br>FUN_000f7664|
|calling||
|paramcount|0|
|address|0002b41c|
|sig|undefined FUN_0002b41c(void)|
|sym_type|Function|
|sym_source|DEFAULT|
|external|False|


```diff
--- FUN_0002b41c
+++ FUN_0002b41c
@@ -1,77 +0,0 @@
-
-void FUN_0002b41c(undefined4 param_1,int param_2)
-
-{
-  uint uVar1;
-  int iVar2;
-  size_t sVar3;
-  code *pcVar4;
-  int iVar5;
-  int *piVar6;
-  char *pcVar7;
-  undefined4 uVar8;
-  int iVar9;
-  char *__s;
-  undefined4 local_38;
-  undefined4 local_34;
-  undefined4 local_30;
-  undefined4 local_2c;
-  
-  iVar5 = 0;
-  local_2c = 0;
-  local_34 = 0;
-  local_30 = 0;
-  uVar1 = FUN_000f7664(param_2,"^hdn:",&local_38,0);
-  pcVar7 = (char *)0x0;
-  uVar8 = 0;
-  piVar6 = (int *)(param_2 + optind * 4);
-LAB_0002b474:
-  iVar9 = *piVar6;
-  if ((uVar1 & 4) != 0) {
-    __printf_chk(2,"# file: %s\n",iVar9);
-    iVar9 = FUN_0002b358(*piVar6,local_38,&local_34,&local_30);
-    if (iVar9 != 0) goto LAB_0002b56c;
-    goto LAB_0002b534;
-  }
-  if (iVar5 == 0) goto LAB_0002b4c8;
-  while( true ) {
-    pcVar4 = llistxattr;
-    if ((DAT_00150cdc & 1) == 0) {
-      pcVar4 = listxattr;
-    }
-    iVar2 = (*pcVar4)(iVar9,pcVar7,iVar5);
-    if (-1 < iVar2) {
-      if (iVar2 == 0) goto LAB_0002b578;
-      __printf_chk(2,"# file: %s\n",*piVar6);
-      __s = pcVar7;
-      goto LAB_0002b4fc;
-    }
-    if (*DAT_00150bcc != 0x22) break;
-LAB_0002b4c8:
-    iVar5 = (iVar5 + 0x200) * 2;
-    pcVar7 = (char *)FUN_00019024(pcVar7,iVar5);
-  }
-LAB_0002b56c:
-  FUN_00018398(*piVar6);
-  uVar8 = 1;
-  goto LAB_0002b578;
-  while( true ) {
-    sVar3 = strlen(__s);
-    iVar2 = iVar2 - (sVar3 + 1);
-    __s = __s + sVar3 + 1;
-    if (iVar2 < 1) break;
-LAB_0002b4fc:
-    iVar9 = FUN_0002b358(*piVar6,__s,&local_34,&local_30);
-    if (iVar9 != 0) goto LAB_0002b56c;
-  }
-LAB_0002b534:
-  putchar_unlocked(10);
-LAB_0002b578:
-  piVar6 = piVar6 + 1;
-  if (*piVar6 == 0) {
-                    /* WARNING: Subroutine does not return */
-    FUN_000f651c(uVar8);
-  }
-  goto LAB_0002b474;
-}
-

```


## FUN_000aea24

### Function Meta



|Key|busybox_vuln|
| :---: | :---: |
|name|FUN_000aea24|
|fullname|FUN_000aea24|
|refcount|1|
|length|380|
|called|<details><summary>Expand for full list:<br><EXTERNAL>::fclose<br><EXTERNAL>::feof_unlocked<br><EXTERNAL>::fgets_unlocked<br><EXTERNAL>::free<br>FUN_00018ffc<br>FUN_00019024<br>FUN_000193e8<br>FUN_000f651c<br>FUN_000f7664<br>FUN_00102260<br>FUN_00102330</summary>FUN_001034f4</details>|
|calling||
|paramcount|0|
|address|000aea24|
|sig|undefined FUN_000aea24(void)|
|sym_type|Function|
|sym_source|DEFAULT|
|external|False|


```diff
--- FUN_000aea24
+++ FUN_000aea24
@@ -1,82 +0,0 @@
-
-void FUN_000aea24(undefined4 param_1,int param_2)
-
-{
-  int iVar1;
-  FILE *__stream;
-  int iVar2;
-  void *__ptr;
-  undefined4 *puVar3;
-  char *pcVar4;
-  undefined4 *puVar5;
-  uint uVar6;
-  int *piVar8;
-  int *piVar7;
-  undefined4 uVar9;
-  int iVar10;
-  undefined4 uVar11;
-  
-  FUN_000f7664(param_2,&DAT_001200d9);
-  uVar6 = 0x100;
-  piVar7 = (int *)(param_2 + optind * 4);
-  if (*(int *)(param_2 + optind * 4) == 0) {
-    piVar7 = &DAT_00109f00;
-  }
-  iVar1 = FUN_00018ffc(0x100);
-  uVar9 = 0;
-  do {
-    piVar8 = piVar7 + 1;
-    __stream = (FILE *)FUN_001034f4(*piVar7);
-    if (__stream == (FILE *)0x0) {
-      uVar9 = 1;
-    }
-    else {
-      iVar2 = 0;
-      while( true ) {
-        iVar10 = uVar6 - 1;
-        *(undefined1 *)(iVar1 + iVar10) = 1;
-        pcVar4 = fgets_unlocked((char *)(iVar1 + iVar2),uVar6 - iVar2,__stream);
-        if (pcVar4 == (char *)0x0) break;
-        if (((*(char *)(iVar1 + iVar10) == '\0') && (*(char *)(iVar1 + uVar6 + -2) != '\n')) &&
-           (iVar2 = feof_unlocked(__stream), iVar2 == 0)) {
-          uVar6 = uVar6 + 0x40 + (uVar6 >> 3);
-          iVar1 = FUN_00019024(iVar1,uVar6);
-          iVar2 = iVar10;
-        }
-        else {
-          __ptr = (void *)FUN_00018ffc(uVar6 << 2);
-          iVar2 = FUN_00102330(__ptr,iVar1,uVar6);
-          if (-1 < iVar2) {
-            if (iVar2 == 0) {
-              iVar10 = 0;
-            }
-            else {
-              iVar10 = iVar2 + -1;
-              if ((iVar10 != 0) && (*(int *)((int)__ptr + iVar10 * 4) == 10)) {
-                iVar10 = iVar2 + -2;
-              }
-            }
-            puVar3 = (undefined4 *)((int)__ptr + -4);
-            puVar5 = (undefined4 *)((int)__ptr + iVar10 * 4);
-            for (iVar2 = 0; iVar2 < iVar10 - iVar2; iVar2 = iVar2 + 1) {
-              puVar3 = puVar3 + 1;
-              uVar11 = *puVar3;
-              *puVar3 = *puVar5;
-              *puVar5 = uVar11;
-              puVar5 = puVar5 + -1;
-            }
-            FUN_00102260(iVar1,__ptr,uVar6);
-          }
-          free(__ptr);
-          FUN_000193e8(iVar1);
-          iVar2 = 0;
-        }
-      }
-      fclose(__stream);
-    }
-    piVar7 = piVar8;
-  } while (*piVar8 != 0);
-                    /* WARNING: Subroutine does not return */
-  FUN_000f651c(uVar9);
-}
-

```


## FUN_000c9b28

### Function Meta



|Key|busybox_vuln|
| :---: | :---: |
|name|FUN_000c9b28|
|fullname|FUN_000c9b28|
|refcount|1|
|length|16|
|called||
|calling||
|paramcount|0|
|address|000c9b28|
|sig|undefined FUN_000c9b28(void)|
|sym_type|Function|
|sym_source|DEFAULT|
|external|False|


```diff
--- FUN_000c9b28
+++ FUN_000c9b28
@@ -1,7 +0,0 @@
-
-int FUN_000c9b28(int *param_1,int *param_2)
-
-{
-  return *param_1 - *param_2;
-}
-

```


## FUN_000da404

### Function Meta



|Key|busybox_vuln|
| :---: | :---: |
|name|FUN_000da404|
|fullname|FUN_000da404|
|refcount|1|
|length|96|
|called|<EXTERNAL>::puts<br>FUN_000199b4<br>FUN_000f651c<br>FUN_000f7664<br>FUN_001034e0|
|calling||
|paramcount|0|
|address|000da404|
|sig|undefined FUN_000da404(void)|
|sym_type|Function|
|sym_source|DEFAULT|
|external|False|


```diff
--- FUN_000da404
+++ FUN_000da404
@@ -1,23 +0,0 @@
-
-void FUN_000da404(undefined4 param_1,int param_2)
-
-{
-  int iVar1;
-  char *__s;
-  bool bVar2;
-  
-  DAT_00150794 = 2;
-  iVar1 = FUN_000f7664(param_2,"s");
-  FUN_001034e0(*(undefined4 *)(param_2 + optind * 4));
-  __s = (char *)FUN_000199b4(0);
-  bVar2 = __s == (char *)0x0;
-  if (bVar2) {
-    __s = "not a tty";
-  }
-  if (iVar1 == 0) {
-    puts(__s);
-  }
-                    /* WARNING: Subroutine does not return */
-  FUN_000f651c(bVar2);
-}
-

```


# Added

## FUN_000da5bc

### Function Meta



|Key|busybox_patched|
| :---: | :---: |
|name|FUN_000da5bc|
|fullname|FUN_000da5bc|
|refcount|1|
|length|536|
|called|<details><summary>Expand for full list:<br><EXTERNAL>::__printf_chk<br><EXTERNAL>::close<br><EXTERNAL>::free<br><EXTERNAL>::strncasecmp<br><EXTERNAL>::strncmp<br>FUN_000172b0<br>FUN_000183bc<br>FUN_000183dc<br>FUN_00019190<br>FUN_0001929c<br>FUN_000193a0</summary>FUN_000f6560<br>FUN_000f6e74<br>FUN_000f766c</details>|
|calling||
|paramcount|0|
|address|000da5bc|
|sig|undefined FUN_000da5bc(void)|
|sym_type|Function|
|sym_source|DEFAULT|
|external|False|


```diff
--- FUN_000da5bc
+++ FUN_000da5bc
@@ -0,0 +1,99 @@
+
+void FUN_000da5bc(undefined4 param_1,int param_2)
+
+{
+  uint uVar1;
+  char *pcVar2;
+  undefined4 uVar3;
+  char *__ptr;
+  int iVar4;
+  char *pcVar5;
+  uint uVar6;
+  char *__s2;
+  char *__s1;
+  char *pcVar7;
+  int iVar8;
+  int local_38;
+  int local_34;
+  size_t local_30;
+  undefined4 local_2c;
+  
+  local_2c = 0;
+  local_34 = 0;
+  local_38 = 0;
+  local_30 = 0x7fffffff;
+  uVar1 = FUN_000f766c(param_2,"cduf:+s:+w:+iz",&local_38,&local_34,&local_30);
+  pcVar7 = *(char **)(param_2 + optind * 4);
+  param_2 = param_2 + optind * 4;
+  if (pcVar7 != (char *)0x0) {
+    if ((*pcVar7 != '-') || (pcVar7[1] != '\0')) {
+      close(0);
+      FUN_00019190(pcVar7,0);
+    }
+    pcVar2 = *(char **)(param_2 + 4);
+    if (pcVar2 != (char *)0x0) {
+      if (*(int *)(param_2 + 8) != 0) {
+        pcVar2 = (char *)FUN_000172b0();
+      }
+      if ((*pcVar2 != '-') || (pcVar2[1] != '\0')) {
+        uVar3 = FUN_00019190(pcVar2,0x241);
+        FUN_0001929c(uVar3,1);
+      }
+    }
+  }
+  if ((uVar1 & 0x80) == 0) {
+    uVar3 = 10;
+  }
+  else {
+    uVar3 = 0;
+  }
+  pcVar2 = (char *)0x0;
+  __s1 = (char *)0x0;
+  while( true ) {
+    iVar8 = 0;
+    __s2 = __s1;
+    while (__ptr = (char *)FUN_000f6e74(stdin), __ptr != (char *)0x0) {
+      __s2 = __ptr;
+      for (iVar4 = local_38; iVar4 != 0; iVar4 = iVar4 + -1) {
+        FUN_000183bc();
+        __s2 = (char *)FUN_000183dc();
+      }
+      pcVar5 = __s2 + local_34;
+      for (; *__s2 != '\0' && __s2 != pcVar5; __s2 = __s2 + 1) {
+      }
+      if (pcVar2 == (char *)0x0) goto LAB_000da7c8;
+      if ((uVar1 & 0x40) == 0) {
+        iVar4 = strncmp(__s1,__s2,local_30);
+      }
+      else {
+        iVar4 = strncasecmp(__s1,__s2,local_30);
+      }
+      if (iVar4 != 0) goto LAB_000da778;
+      free(__ptr);
+      iVar8 = iVar8 + 1;
+    }
+    if (pcVar2 == (char *)0x0) break;
+LAB_000da778:
+    if (iVar8 == 0) {
+      uVar6 = 2;
+    }
+    else {
+      uVar6 = 4;
+    }
+    if ((uVar6 & uVar1) == 0) {
+      if ((uVar1 & 1) != 0) {
+        __printf_chk(2,"%7lu ",iVar8 + 1);
+      }
+      __printf_chk(2,"%s%c",pcVar2,uVar3);
+    }
+    free(pcVar2);
+    if (__ptr == (char *)0x0) break;
+LAB_000da7c8:
+    pcVar2 = __ptr;
+    __s1 = __s2;
+  }
+  FUN_000193a0(stdin,pcVar7);
+                    /* WARNING: Subroutine does not return */
+  FUN_000f6560();
+}
+

```


# Modified


*Modified functions contain code changes*
## FUN_000df770

### Match Info



|Key|busybox_vuln - busybox_patched|
| :---: | :---: |
|diff_type|code,length,calling,called|
|ratio|0.96|
|i_ratio|0.79|
|m_ratio|0.97|
|b_ratio|0.97|
|match_types|BSIM|

### Function Meta Diff



|Key|busybox_vuln|busybox_patched|
| :---: | :---: | :---: |
|name|FUN_000df770|FUN_000df770|
|fullname|FUN_000df770|FUN_000df770|
|refcount|16|16|
|`length`|1192|1200|
|`called`|<EXTERNAL>::__isoc23_strtoull<br><EXTERNAL>::__stack_chk_fail<br><EXTERNAL>::strncmp<br><EXTERNAL>::strtod<br>FUN_000deae0<br>FUN_000def0c<br>FUN_000df2b4<br>FUN_000fdcc0<br>FUN_001069cc|<EXTERNAL>::__isoc23_strtoull<br><EXTERNAL>::__stack_chk_fail<br><EXTERNAL>::strncmp<br><EXTERNAL>::strtod<br>FUN_000deae0<br>FUN_000def0c<br>FUN_000df2b4<br>FUN_000fdcc8<br>FUN_001069d4|
|`calling`|FUN_000e06e4<br>FUN_000e0b14<br>FUN_000e0b84<br>FUN_000e0e48<br>FUN_000e0f0c|FUN_000e06ec<br>FUN_000e0b1c<br>FUN_000e0b8c<br>FUN_000e0e50<br>FUN_000e0f14|
|paramcount|0|0|
|address|000df770|000df770|
|sig|undefined FUN_000df770(void)|undefined FUN_000df770(void)|
|sym_type|Function|Function|
|sym_source|DEFAULT|DEFAULT|
|external|False|False|

### FUN_000df770 Called Diff


```diff
--- FUN_000df770 called
+++ FUN_000df770 called
@@ -8,2 +8,2 @@
-FUN_000fdcc0
-FUN_001069cc
+FUN_000fdcc8
+FUN_001069d4
```


### FUN_000df770 Calling Diff


```diff
--- FUN_000df770 calling
+++ FUN_000df770 calling
@@ -1,5 +1,5 @@
-FUN_000e06e4
-FUN_000e0b14
-FUN_000e0b84
-FUN_000e0e48
-FUN_000e0f0c
+FUN_000e06ec
+FUN_000e0b1c
+FUN_000e0b8c
+FUN_000e0e50
+FUN_000e0f14
```


### FUN_000df770 Diff


```diff
--- FUN_000df770
+++ FUN_000df770
@@ -1,297 +1,298 @@
 
 uint FUN_000df770(uint param_1)
 
 {
   int iVar1;
   byte bVar2;
   byte *pbVar3;
   char *pcVar4;
   undefined4 extraout_r0;
   uint uVar5;
   undefined4 extraout_r1;
   byte *pbVar6;
   int iVar7;
   undefined4 uVar8;
   uint uVar9;
   byte *pbVar10;
   byte *pbVar11;
   uint uVar12;
   byte *pbVar13;
   byte *pbVar14;
   uint uVar15;
   undefined4 *puVar16;
   uint uVar17;
   bool bVar18;
   undefined8 uVar19;
   byte *local_30;
   int local_2c;
   
   iVar1 = DAT_0;
   local_2c = 0;
   uVar15 = *(uint *)(DAT_0 + 0x90);
   if (*(int *)(DAT_0 + 0x7c) == 0) {
     if (*(int *)(DAT_0 + 0x80) == 0) {
       bVar2 = *(byte *)(DAT_0 + 0x60);
       pbVar11 = *(byte **)(DAT_0 + 0x5c);
       if (bVar2 != 0) {
         *pbVar11 = bVar2;
       }
       if (bVar2 != 0) {
         *(undefined1 *)(iVar1 + 0x60) = 0;
       }
       do {
         pbVar3 = (byte *)FUN_000deae0(pbVar11);
         iVar7 = *(int *)(iVar1 + 0x98);
         *(int *)(iVar1 + 0x4c) = iVar7;
         uVar9 = (uint)*pbVar3;
         if (uVar9 == 0x23) {
           pbVar11 = pbVar3;
           do {
             pbVar3 = pbVar11;
             bVar2 = *pbVar3;
             pbVar11 = pbVar3 + 1;
           } while (bVar2 != 10 && bVar2 != 0);
           if (bVar2 != 0) {
             uVar9 = 10;
 LAB_1:
             if (uVar9 == 0x2f) {
               uVar12 = param_1 >> 2 & 1;
             }
             else {
               uVar12 = 0;
             }
             if (uVar12 != 0) {
               pbVar3 = pbVar3 + 1;
               *(byte **)(iVar1 + 0x94) = pbVar3;
               pbVar6 = pbVar3;
               while( true ) {
                 pbVar11 = pbVar3 + 1;
                 bVar2 = *pbVar3;
                 if (bVar2 == 0x2f) break;
                 if (bVar2 == 10 || bVar2 == 0) goto LAB_2;
                 pbVar13 = pbVar6 + 1;
                 *pbVar6 = bVar2;
                 pbVar10 = pbVar11;
                 pbVar14 = pbVar13;
                 if (bVar2 == 0x5c) {
                   local_30 = pbVar11;
-                  bVar2 = FUN_000fdcc0(&local_30);
+                  bVar2 = FUN_000fdcc8(&local_30);
                   *pbVar6 = bVar2;
                   if (*pbVar11 == 0x5c) {
                     pbVar6[1] = 0x5c;
                     pbVar13 = pbVar6 + 2;
                   }
                   pbVar10 = local_30;
                   pbVar14 = pbVar13;
                   if (local_30 == pbVar11) {
                     pbVar10 = pbVar3 + 2;
                     pbVar14 = pbVar13 + 1;
                     *pbVar13 = *pbVar11;
                   }
                 }
                 pbVar3 = pbVar10;
                 pbVar6 = pbVar14;
               }
               uVar12 = 4;
               *pbVar6 = 0;
               goto LAB_3;
             }
             bVar18 = 0x2d < uVar9;
             if (uVar9 != 0x2e) {
               bVar18 = 8 < uVar9 - 0x30;
             }
             if (bVar18 && (uVar9 != 0x2e && uVar9 - 0x30 != 9)) {
               uVar12 = 1;
               if (uVar9 == 10) {
                 iVar7 = iVar7 + 1;
               }
               puVar16 = &DAT_4;
               pbVar6 = &DAT_5;
               if (uVar9 == 10) {
                 *(int *)(iVar1 + 0x98) = iVar7;
               }
               while (uVar9 = (uint)*pbVar6, uVar9 != 0) {
                 pbVar6 = pbVar6 + 1;
                 if (uVar9 == 0xff) {
                   uVar12 = uVar12 << 1;
                 }
                 else {
                   if ((((param_1 | 0x1ff8080) & uVar12) != 0) &&
                      (iVar7 = strncmp((char *)pbVar3,(char *)pbVar6,uVar9), iVar7 == 0)) {
                     pbVar11 = pbVar3 + uVar9;
                     if ((uVar12 & 0x1ff0080) == 0) {
 LAB_6:
                       *(undefined4 *)(iVar1 + 0x8c) = *puVar16;
                       goto LAB_3;
                     }
                     uVar5 = (uint)pbVar3[uVar9];
                     if (9 < uVar5 - 0x30) {
                       uVar17 = (uVar5 | 0x20) - 0x61;
                       bVar18 = 0x5e < uVar5;
                       if (uVar5 != 0x5f) {
                         bVar18 = 0x18 < uVar17;
                       }
                       if (bVar18 && (uVar5 != 0x5f && uVar17 != 0x19)) goto LAB_6;
                     }
                   }
                   puVar16 = puVar16 + 1;
                   pbVar6 = pbVar6 + uVar9;
                 }
               }
               uVar12 = (uint)*pbVar3;
               if (uVar12 - 0x30 < 10) {
 LAB_7:
                 *(byte **)(iVar1 + 0x94) = pbVar3;
                 do {
                   do {
                     pbVar11 = pbVar3;
                     uVar12 = (uint)*pbVar11;
                     pbVar3 = pbVar11 + 1;
                   } while (uVar12 - 0x30 < 10);
                   uVar9 = (uVar12 | 0x20) - 0x61;
                   bVar18 = 0x5e < uVar12;
                   if (uVar12 != 0x5f) {
                     bVar18 = 0x18 < uVar9;
                   }
                 } while (!bVar18 || (uVar12 == 0x5f || uVar9 == 0x19));
                 if (uVar15 == 0x400000) {
                   uVar19 = FUN_000deae0(pbVar11);
                 }
                 else {
                   if ((param_1 & 0x8000000) != 0) {
                     uVar19 = FUN_000deae0(pbVar11);
                     pbVar11 = (byte *)((ulonglong)uVar19 >> 0x20);
                     if (*(char *)uVar19 == '[') goto LAB_8;
                   }
                   uVar19 = CONCAT44(pbVar11,pbVar11);
                 }
 LAB_8:
                 pbVar3 = (byte *)((ulonglong)uVar19 >> 0x20);
                 pbVar11 = (byte *)uVar19;
                 bVar2 = *pbVar11;
                 if (bVar2 == 0x28) {
                   uVar12 = 0x10000000;
                   pbVar11 = pbVar11 + 1;
                 }
                 else if (bVar2 == 0x5b) {
                   uVar12 = 0x8000000;
                   pbVar11 = pbVar11 + 1;
                 }
                 else {
                   uVar12 = 0x4000000;
                   if (pbVar3 == pbVar11) {
                     *(byte *)(iVar1 + 0x60) = bVar2;
                   }
                 }
                 *pbVar3 = 0;
                 goto LAB_3;
               }
               uVar9 = (uVar12 | 0x20) - 0x61;
               bVar18 = 0x5e < uVar12;
               if (uVar12 != 0x5f) {
                 bVar18 = 0x18 < uVar9;
               }
               if (!bVar18 || (uVar12 == 0x5f || uVar9 == 0x19)) goto LAB_7;
             }
             else {
               local_30 = pbVar3;
               if (*pbVar3 == 0x30) {
                 uVar12 = pbVar3[1] | 0x20;
                 if ((uVar12 != 0x78) && (9 < pbVar3[1] - 0x30)) goto LAB_9;
                 __isoc23_strtoull(pbVar3,&local_30,0);
                 if (uVar12 != 0x78) {
                   uVar12 = (uint)*local_30;
                   bVar18 = 0x2d < uVar12;
                   if (uVar12 != 0x2e) {
                     bVar18 = 8 < uVar12 - 0x30;
                   }
                   if (!bVar18 || (uVar12 == 0x2e || uVar12 - 0x30 == 9)) goto LAB_9;
                 }
-                uVar19 = FUN_001069cc();
+                uVar19 = FUN_001069d4();
               }
               else {
 LAB_9:
                 strtod((char *)pbVar3,(char **)&local_30);
                 uVar19 = CONCAT44(extraout_r1,extraout_r0);
               }
               *(undefined8 *)(iVar1 + 0x28) = uVar19;
               if (*local_30 != 0x2e) {
                 uVar12 = 0x40000000;
                 pbVar11 = local_30;
                 goto LAB_3;
               }
             }
             pcVar4 = "Unexpected token";
             goto LAB_10;
           }
 LAB_11:
           uVar12 = 0x2000000;
           pbVar11 = pbVar3;
         }
         else {
           if (uVar9 == 0) goto LAB_11;
           if (uVar9 != 0x22) goto LAB_1;
           pbVar3 = pbVar3 + 1;
           *(byte **)(iVar1 + 0x94) = pbVar3;
           pbVar11 = pbVar3;
-          while (bVar2 = *pbVar3, bVar2 != 0x22) {
-            if (bVar2 == 10 || bVar2 == 0) goto LAB_2;
-            local_30 = pbVar3;
-            bVar2 = FUN_000def0c(&local_30);
-            *pbVar11 = bVar2;
-            pbVar3 = local_30;
-            pbVar11 = pbVar11 + 1;
+          while (*pbVar11 != 0x22) {
+            if (*pbVar11 == 10) goto LAB_2;
+            local_30 = pbVar11;
+            iVar7 = FUN_000def0c(&local_30);
+            *pbVar3 = (byte)iVar7;
+            if (iVar7 == 0) goto LAB_2;
+            pbVar3 = pbVar3 + 1;
+            pbVar11 = local_30;
           }
-          *pbVar11 = 0;
+          *pbVar3 = 0;
           uVar12 = 0x20000000;
-          pbVar11 = pbVar3 + 1;
+          pbVar11 = pbVar11 + 1;
         }
 LAB_3:
         *(byte **)(iVar1 + 0x5c) = pbVar11;
       } while (((uVar15 & 0xf3c0) != 0) && ((uVar12 & 0x8000) != 0));
       if (((uVar15 & 0x64100812) != 0) && (((uVar12 & 0x7c380421) != 0 && ((param_1 & 0x3c0) != 0)))
          ) {
         if (uVar12 == 1 && uVar15 == 0x100000) {
           uVar12 = 1;
         }
         else {
           *(uint *)(iVar1 + 0x84) = uVar12;
           uVar12 = 0x40;
           *(undefined4 *)(iVar1 + 0x80) = 1;
           *(undefined4 *)(iVar1 + 0x88) = *(undefined4 *)(iVar1 + 0x8c);
           *(undefined4 *)(iVar1 + 0x8c) = 0x230f1500;
         }
       }
       *(uint *)(iVar1 + 0x90) = uVar12;
     }
     else {
       uVar12 = *(uint *)(DAT_0 + 0x84);
       uVar8 = *(undefined4 *)(DAT_0 + 0x88);
       *(undefined4 *)(DAT_0 + 0x80) = 0;
       *(uint *)(iVar1 + 0x90) = uVar12;
       *(undefined4 *)(iVar1 + 0x8c) = uVar8;
     }
   }
   else {
     *(undefined4 *)(DAT_0 + 0x7c) = 0;
     uVar12 = uVar15;
   }
   if ((param_1 & uVar12) != 0) {
     if (local_2c != 0) {
                     /* WARNING: Subroutine does not return */
       __stack_chk_fail();
     }
     return uVar12;
   }
   pcVar4 = "Unexpected token";
   if ((uVar15 & 0x2008000) != 0) {
     pcVar4 = "Unexpected end of string";
   }
 LAB_10:
                     /* WARNING: Subroutine does not return */
   FUN_000df2b4(pcVar4);
 LAB_2:
   pcVar4 = "Unexpected end of string";
   goto LAB_10;
 }
 

```


# Modified (No Code Changes)


*Slightly modified functions have no code changes, rather differnces in:*
- refcount
- length
- called
- calling
- name
- fullname

## FUN_0002b358

### Match Info



|Key|busybox_vuln - busybox_patched|
| :---: | :---: |
|diff_type|refcount,calling|
|ratio|1.0|
|i_ratio|1.0|
|m_ratio|1.0|
|b_ratio|1.0|
|match_types|ExactBytesFunctionHasher|

### Function Meta Diff



|Key|busybox_vuln|busybox_patched|
| :---: | :---: | :---: |
|name|FUN_0002b358|FUN_0002b358|
|fullname|FUN_0002b358|FUN_0002b358|
|`refcount`|2|0|
|length|176|176|
|called|<EXTERNAL>::__printf_chk<br><EXTERNAL>::getxattr<br><EXTERNAL>::lgetxattr<br>FUN_00019024|<EXTERNAL>::__printf_chk<br><EXTERNAL>::getxattr<br><EXTERNAL>::lgetxattr<br>FUN_00019024|
|`calling`|FUN_0002b41c||
|paramcount|0|0|
|address|0002b358|0002b358|
|sig|undefined FUN_0002b358(void)|undefined FUN_0002b358(void)|
|sym_type|Function|Function|
|sym_source|DEFAULT|DEFAULT|
|external|False|False|

### FUN_0002b358 Calling Diff


```diff
--- FUN_0002b358 calling
+++ FUN_0002b358 calling
@@ -1 +0,0 @@
-FUN_0002b41c
```




<sub>Generated with `ghidriff` version: 1.1.0 on 2026-12-17T20:35:42</sub>