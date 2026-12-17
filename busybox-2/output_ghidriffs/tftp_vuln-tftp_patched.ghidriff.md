# tftp_vuln-tftp_patched Diff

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
* [Added](#added)
* [Modified](#modified)
	* [FUN_000541e4](#fun_000541e4)
* [Modified (No Code Changes)](#modified-no-code-changes)

# Visual Chart Diff



```mermaid

flowchart LR

FUN_000541e4-0-old<--Match 96%-->FUN_000541e4-0-new

subgraph tftp_patched
    FUN_000541e4-0-new
    
end

subgraph tftp_vuln
    FUN_000541e4-0-old
    
end

```


```mermaid
pie showData
    title Function Matches - 100.0000%
"unmatched_funcs_len" : 0
"matched_funcs_len" : 8172
```



```mermaid
pie showData
    title Matched Function Similarity - 99.9266%
"matched_funcs_with_code_changes_len" : 1
"matched_funcs_with_non_code_changes_len" : 5
"matched_funcs_no_changes_len" : 8166
```

# Metadata

## Ghidra Diff Engine

### Command Line

#### Captured Command Line


```
ghidriff --project-location ghidra_projects --project-name ghidriff --symbols-path symbols --gzfs-path gzfs --threaded --log-level INFO --file-log-level INFO --log-path ghidriff.log --min-func-len 10 --max-one-to-many-bucket 100 --switch-repair --gdt [] --bsim --bsim-max-pairs 25000000 --bsim-timeout 1800 --bsim-max-external-pairs 25000000 --max-ram-percent 60.0 --jvm-args [] --decompiler-timeout 60 --max-section-funcs 200 tftp_vuln tftp_patched
```


#### Verbose Args


<details>

```
--old ['bins/tftp_vuln'] --new [['bins/tftp_patched']] --engine VersionTrackingDiff --output-path ghidriffs --summary False --project-location ghidra_projects --project-name ghidriff --symbols-path symbols --gzfs-path gzfs --base-address None --program-options None --threaded True --force-analysis False --force-diff False --no-symbols False --log-level INFO --file-log-level INFO --log-path ghidriff.log --va False --min-func-len 10 --use-calling-counts False --max-one-to-many-bucket 100 --emit-asm-diff False --align-names False --align-unresolved False --switch-repair True --pcode-gate False --gdt [] --bsim True --bsim-full False --bsim-max-pairs 25000000 --bsim-accept-seeds False --bsim-timeout 1800 --bsim-max-external-pairs 25000000 --max-ram-percent 60.0 --print-flags False --jvm-args [] --decompiler-timeout 60 --side-by-side False --max-section-funcs 200 --md-title None
```


</details>

## Binary Metadata Diff


```diff
--- tftp_vuln Meta
+++ tftp_patched Meta
@@ -1,37 +1,37 @@
-Program Name: tftp_vuln
+Program Name: tftp_patched
 Language ID: ARM:LE:32:v8 (1.108)
 Compiler ID: default
 Processor: ARM
 Endian: Little
 Address Size: 32
 Minimum Address: 00010000
 Maximum Address: _elfSectionHeaders::00000437
-# of Bytes: 1193966
+# of Bytes: 1193998
 # of Memory Blocks: 29
-# of Instructions: 234232
+# of Instructions: 234230
 # of Defined Data: 23950
 # of Functions: 4086
 # of Symbols: 15278
 # of Data Types: 241
 # of Data Type Categories: 41
 Analyzed: true
 Created With Ghidra Version: 12.2
-Date Created: Thu Dec 17 22:07:41 CET 2026
+Date Created: Thu Dec 17 22:07:43 CET 2026
 ELF File Type: executable
-ELF Note[GNU BuildId]: e1aad43fd396a19564fc9e12e719ee3d87674e80
+ELF Note[GNU BuildId]: db8ddb78912a1810cef53f1aa35c9b3c35fef3aa
 ELF Note[required kernel ABI]: Linux 3.2.0
 ELF Original Image Base: 0x10000
 ELF Prelinked: false
 Executable Format: Executable and Linking Format (ELF)
-Executable Location: /root/busybox-patchdiff/bins/tftp_vuln
-Executable MD5: a1ba2cc62300ea4510f6a994bfc5c40b
-Executable SHA256: fba8cceda7711446b4459471789e29b2ecddc5a8dbd0a392a37e32fa26d7f1a6
-FSRL: file:///root/busybox-patchdiff/bins/tftp_vuln?MD5=a1ba2cc62300ea4510f6a994bfc5c40b
+Executable Location: /root/busybox-patchdiff/bins/tftp_patched
+Executable MD5: 499b54125937feb800a444dd64a45496
+Executable SHA256: c30bcc9f97196db85620ec2d8901ad0cf76c78bf5a6f7850b38e43225117f992
+FSRL: file:///root/busybox-patchdiff/bins/tftp_patched?MD5=499b54125937feb800a444dd64a45496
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
<summary>Ghidra tftp_vuln Decompiler Options</summary>


|Decompiler Option|Value|
| :---: | :---: |
|Prototype Evaluation|__stdcall|

</details>


<details>
<summary>Ghidra tftp_vuln Specification extensions Options</summary>


|Specification extensions Option|Value|
| :---: | :---: |
|FormatVersion|0|
|VersionCounter|0|

</details>


<details>
<summary>Ghidra tftp_vuln Analyzers Options</summary>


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
<summary>Ghidra tftp_patched Decompiler Options</summary>


|Decompiler Option|Value|
| :---: | :---: |
|Prototype Evaluation|__stdcall|

</details>


<details>
<summary>Ghidra tftp_patched Specification extensions Options</summary>


|Specification extensions Option|Value|
| :---: | :---: |
|FormatVersion|0|
|VersionCounter|0|

</details>


<details>
<summary>Ghidra tftp_patched Analyzers Options</summary>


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
|added_funcs_len|0|
|deleted_funcs_len|0|
|modified_funcs_len|6|
|added_symbols_len|0|
|deleted_symbols_len|0|
|diff_time|27.55640411376953|
|deleted_strings_len|0|
|added_strings_len|0|
|match_types|Counter({'ExactInstructionsFunctionHasher': 1754, 'ExactBytesFunctionHasher': 1014, 'SymbolsHash': 408, 'ExternalsName': 403, 'StructuralGraphHash': 70, 'BSIM': 33, 'StringsRefsHasher': 8, 'BulkInstructionHash': 4, 'StructuralGraphExactHash': 1})|
|items_to_process|6|
|diff_types|Counter({'refcount': 5, 'calling': 5, 'name': 2, 'fullname': 2, 'sig': 2, 'address': 2, 'called': 2, 'code': 1, 'length': 1})|
|unmatched_funcs_len|0|
|total_funcs_len|8172|
|matched_funcs_len|8172|
|matched_funcs_with_code_changes_len|1|
|matched_funcs_with_non_code_changes_len|5|
|matched_funcs_no_changes_len|8166|
|match_func_similarity_percent|99.9266%|
|func_match_overall_percent|100.0000%|
|first_matches|Counter({'ExactInstructionsFunctionHasher': 1754, 'ExactBytesFunctionHasher': 1014, 'SymbolsHash': 408, 'StructuralGraphHash': 70, 'BSIM': 21, 'StringsRefsHasher': 8, 'BulkInstructionHash': 4, 'StructuralGraphExactHash': 1})|
|bsim|{'status': 'ran', 'nodes': [507, 507], 'phase_seconds': {'vectors': 5.0, 'count': 0.1, 'discover': 1.1, 'seeds': 0.1, 'matching': 0.1}, 'candidate_pairs': 163061, 'matches': 33, 'seconds': 6.6}|



```mermaid
pie showData
    title All Matches
"SymbolsHash" : 408
"ExternalsName" : 403
"BSIM" : 33
"ExactBytesFunctionHasher" : 1014
"ExactInstructionsFunctionHasher" : 1754
"StructuralGraphExactHash" : 1
"BulkInstructionHash" : 4
"StringsRefsHasher" : 8
"StructuralGraphHash" : 70
```



```mermaid
pie showData
    title First Matches
"SymbolsHash" : 408
"ExactBytesFunctionHasher" : 1014
"ExactInstructionsFunctionHasher" : 1754
"StructuralGraphExactHash" : 1
"BSIM" : 21
"BulkInstructionHash" : 4
"StringsRefsHasher" : 8
"StructuralGraphHash" : 70
```



```mermaid
pie showData
    title Diff Stats
"added_funcs_len" : 0
"deleted_funcs_len" : 0
"modified_funcs_len" : 6
```



```mermaid
pie showData
    title Symbols
"added_symbols_len" : 0
"deleted_symbols_len" : 0
```

## Strings


*No string differences found*

# Deleted

# Added

# Modified


*Modified functions contain code changes*
## FUN_000541e4

### Match Info



|Key|tftp_vuln - tftp_patched|
| :---: | :---: |
|diff_type|code,length,called|
|ratio|0.61|
|i_ratio|0.69|
|m_ratio|0.96|
|b_ratio|0.96|
|match_types|BSIM|

### Function Meta Diff



|Key|tftp_vuln|tftp_patched|
| :---: | :---: | :---: |
|name|FUN_000541e4|FUN_000541e4|
|fullname|FUN_000541e4|FUN_000541e4|
|refcount|1|1|
|`length`|728|760|
|`called`|<details><summary>Expand for full list:<br><EXTERNAL>::__stack_chk_fail<br><EXTERNAL>::close<br><EXTERNAL>::openlog<br><EXTERNAL>::strcasecmp<br><EXTERNAL>::strcpy<br><EXTERNAL>::strlen<br><EXTERNAL>::strstr<br>FUN_000172b8<br>FUN_00019064<br>FUN_00019734<br>FUN_00053390</summary>FUN_00053488<br>FUN_0005357c<br>FUN_000f4948<br>FUN_000f7fcc<br>FUN_0010297c<br>FUN_001048a8</details>|<details><summary>Expand for full list:<br><EXTERNAL>::__stack_chk_fail<br><EXTERNAL>::chroot<br><EXTERNAL>::close<br><EXTERNAL>::openlog<br><EXTERNAL>::strcasecmp<br><EXTERNAL>::strcpy<br><EXTERNAL>::strlen<br><EXTERNAL>::strstr<br>FUN_000172b8<br>FUN_00019064<br>FUN_00019704</summary>FUN_00053390<br>FUN_00053488<br>FUN_0005357c<br>FUN_000f4968<br>FUN_000f7fec<br>FUN_0010299c<br>FUN_001048c8</details>|
|calling|||
|paramcount|0|0|
|address|000541e4|000541e4|
|sig|undefined FUN_000541e4(void)|undefined FUN_000541e4(void)|
|sym_type|Function|Function|
|sym_source|DEFAULT|DEFAULT|
|external|False|False|

### FUN_000541e4 Called Diff


```diff
--- FUN_000541e4 called
+++ FUN_000541e4 called
@@ -1,0 +2 @@
+<EXTERNAL>::chroot
@@ -10 +11 @@
-FUN_00019734
+FUN_00019704
@@ -14,4 +15,4 @@
-FUN_000f4948
-FUN_000f7fcc
-FUN_0010297c
-FUN_001048a8
+FUN_000f4968
+FUN_000f7fec
+FUN_0010299c
+FUN_001048c8
```


### FUN_000541e4 Diff


```diff
--- FUN_000541e4
+++ FUN_000541e4
@@ -1,124 +1,133 @@
 
 /* WARNING: Globals starting with '_' overlap smaller symbols at the same address */
 
 void FUN_000541e4(undefined4 param_1,int param_2,undefined4 param_3)
 
 {
   uint uVar1;
   uint uVar2;
   int *piVar3;
   int *piVar4;
   int iVar5;
   undefined4 uVar6;
   int iVar7;
-  char *pcVar8;
-  size_t sVar9;
-  undefined1 *puVar10;
-  undefined1 *puVar11;
+  size_t sVar8;
+  char *pcVar9;
+  char *pcVar10;
   undefined4 local_30;
   int local_2c;
   
   local_2c = 0;
-  piVar3 = (int *)FUN_001048a8(0,param_2,param_3,0);
+  piVar3 = (int *)FUN_001048c8(0,param_2,param_3,0);
   if (piVar3 == (int *)0x0) {
     FUN_000172b8();
   }
   piVar4 = (int *)FUN_00019064(*piVar3 + 4);
   *piVar4 = *piVar3;
-  iVar5 = FUN_000f7fcc(param_2,"rcu:l",&local_30);
+  iVar5 = FUN_000f7fec(param_2,"rcu:l",&local_30);
   iVar7 = optind;
   uVar1 = iVar5 << 8;
   DAT_0 = uVar1 | 0x80;
   if ((uVar1 & 0x800) != 0) {
     openlog(DAT_1,1,0x18);
     DAT_2 = 2;
   }
   if ((uVar1 & 0x400) != 0) {
-    uVar6 = FUN_000f4948(local_30);
+    uVar6 = FUN_000f4968(local_30);
     DAT_3 = (undefined1)uVar6;
     DAT_4 = (undefined1)((uint)uVar6 >> 8);
     DAT_5 = (undefined1)((uint)uVar6 >> 0x10);
     DAT_6 = (undefined1)((uint)uVar6 >> 0x18);
   }
-  if (*(int *)(param_2 + iVar7 * 4) != 0) {
-    FUN_00019734();
+  pcVar10 = *(char **)(param_2 + iVar7 * 4);
+  if (pcVar10 != (char *)0x0) {
+    iVar7 = chroot(pcVar10);
+    pcVar9 = "/";
+    if (iVar7 != 0) {
+      pcVar9 = pcVar10;
+    }
+    FUN_00019704(pcVar9);
   }
-  iVar7 = FUN_0010297c(0,&DAT_7,0x205,0,piVar4 + 1,piVar3 + 1,*piVar3);
+  iVar7 = FUN_0010299c(0,&DAT_7,0x205,0,piVar4 + 1,piVar3 + 1,*piVar3);
   if (iVar7 - 4U < 0x201) {
-    puVar11 = (undefined1 *)0x0;
+    pcVar9 = (char *)0x0;
     uVar2 = (uint)(_DAT_7 >> 8) | (_DAT_7 & 0xff) << 8;
     if (uVar2 - 1 < 2) {
       DAT_8 = 0;
-      puVar11 = &DAT_9;
-      if ((DAT_9 == '.') || (pcVar8 = strstr(&DAT_9,"/."), pcVar8 != (char *)0x0)) {
+      pcVar10 = &DAT_9;
+      do {
+        pcVar9 = pcVar10;
+        pcVar10 = pcVar9 + 1;
+      } while (*pcVar9 == '/');
+      if ((*pcVar9 == '.') || (pcVar10 = strstr(pcVar9,"/."), pcVar10 != (char *)0x0)) {
         iVar7 = 0x200;
-        pcVar8 = "dot in file name";
+        pcVar10 = "dot in file name";
       }
       else {
-        sVar9 = strlen(&DAT_9);
-        if ((&DAT_10 + sVar9 < &DAT_001507e8 + iVar7) &&
-           (iVar5 = strcasecmp(&DAT_10 + sVar9,"octet"), iVar5 == 0)) {
-          puVar10 = &DAT_11 + sVar9;
+        sVar8 = strlen(pcVar9);
+        pcVar10 = pcVar9 + sVar8 + 1;
+        if ((pcVar10 < &DAT_7 + iVar7) && (iVar5 = strcasecmp(pcVar10,"octet"), iVar5 == 0))
+        {
+          pcVar10 = pcVar10 + 6;
           uVar6 = 0;
-          if ((int)(&DAT_7 + iVar7) - (int)puVar10 < 1) {
+          if ((int)(&DAT_7 + iVar7) - (int)pcVar10 < 1) {
             iVar7 = 0x200;
-            if (uVar2 != 2) goto LAB_12;
-LAB_13:
-            if ((uVar1 & 0x100) != 0) {
-              pcVar8 = "write error";
-              puVar11 = &DAT_9;
-              goto LAB_14;
-            }
-            DAT_0 = DAT_0 | 1;
+            if (uVar2 == 2) goto LAB_10;
           }
           else {
-            iVar7 = FUN_00053488("blksize",puVar10);
+            iVar7 = FUN_00053488("blksize",pcVar10);
             if (iVar7 == 0) {
               iVar7 = 0x200;
             }
             else {
               iVar7 = FUN_00053390(iVar7,0xffb8);
               if (iVar7 < 0) {
-                DAT_15 = 8;
-                goto LAB_16;
+                DAT_11 = 8;
+                goto LAB_12;
               }
             }
-            if (uVar2 == 2) goto LAB_13;
-            iVar5 = FUN_00053488("tsize",puVar10);
+            if (uVar2 == 2) {
+LAB_10:
+              if ((uVar1 & 0x100) == 0) {
+                DAT_0 = DAT_0 | 1;
+                goto LAB_12;
+              }
+              pcVar10 = "write error";
+              goto LAB_13;
+            }
+            iVar5 = FUN_00053488("tsize",pcVar10);
             uVar6 = 0;
             if (iVar5 != 0) {
               uVar6 = 1;
             }
-LAB_12:
-            DAT_0 = DAT_0 | 2;
           }
-          puVar11 = &DAT_9;
-          goto LAB_16;
+          DAT_0 = DAT_0 | 2;
+          goto LAB_12;
         }
         iVar7 = 0x200;
-        pcVar8 = "mode is not \'octet\'";
+        pcVar10 = "mode is not \'octet\'";
       }
     }
     else {
       iVar7 = 0x200;
-      pcVar8 = "malformed packet";
+      pcVar10 = "malformed packet";
     }
   }
   else {
     iVar7 = 0x200;
-    puVar11 = (undefined1 *)0x0;
-    pcVar8 = "malformed packet";
+    pcVar9 = (char *)0x0;
+    pcVar10 = "malformed packet";
   }
-LAB_14:
-  strcpy(&DAT_17,pcVar8);
+LAB_13:
+  strcpy(&DAT_14,pcVar10);
   uVar6 = 0;
-LAB_16:
+LAB_12:
   close(0);
-  FUN_0005357c(piVar3,piVar4,puVar11,0,uVar6,iVar7);
+  FUN_0005357c(piVar3,piVar4,pcVar9,0,uVar6,iVar7);
   if (local_2c != 0) {
                     /* WARNING: Subroutine does not return */
     __stack_chk_fail();
   }
   return;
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



<sub>Generated with `ghidriff` version: 1.1.0 on 2026-12-17T22:10:24</sub>