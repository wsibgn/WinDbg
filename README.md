# WinDbg

Download latest version from Releases:       
https://github.com/wndbg/WinDbg/releases/tag/1.2606

## Introduction

WinDbg is the Windows debugger distributed by Microsoft as part of the Debugging Tools for Windows package, and it remains the standard tool for diagnosing failures that logging alone cannot explain. The current WinDbg, previously released as WinDbg Preview, is a modern front end to the same debugging engine used by the command-line cdb, ntsd and kd debuggers, so commands, extensions and scripts behave identically across every interface.

Engineers rely on WinDbg for user-mode debugging of running processes, kernel-mode debugging of live machines, and post-mortem analysis of crash dumps and bug check codes. The debugger attaches to a target, controls execution with breakpoints and stepping, inspects threads, stacks, heaps and handles, and disassembles native code. Its extension model, including the built-in !analyze command and a large library of diagnostic extensions, automates routine triage and surfaces probable root causes.

Symbol resolution is central to the workflow. WinDbg resolves public symbols from the Microsoft symbol server and private PDB files from a local or network store, converting raw addresses into function names, source lines and variable names. Time Travel Debugging records process execution into a trace that can be replayed in both directions, and the JavaScript scripting provider allows repeatable, automated analysis of large dump sets.

The debugger reaches targets locally, over a network, through a serial cable, USB or a hypervisor, which makes it usable for driver development, firmware bring-up and production incident response. This documentation focuses on practical configuration and the workflows IT professionals depend on daily.

## Analyzing Crash Dumps and Bug Check Codes

Post-mortem analysis is the most common WinDbg scenario. Open a dump with **File > Open Crash Dump**, or pass the file to the debugger with `windbg -z C:\dumps\crash.dmp`, and confirm the dump class first: kernel dumps expose drivers and the full system state, while user minidumps only hold the faulting process. For kernel triage, start with a working symbol path, for example `.symfix` followed by `.reload`, or set `_NT_SYMBOL_PATH` to `srv*C:\symbols*https://msdl.microsoft.com/download/symbols` before the session begins.

Run `!analyze -v` and read the output methodically rather than scrolling past it. The `BUGCHECK_CODE`, `MODULE_NAME`, `IMAGE_NAME` and `FAILURE_BUCKET_ID` fields identify the fault class and the suspected component; the `STACK_TEXT` block shows the call chain that triggered the bug check. Switch to the faulting context with `.ecxr` for user-mode exceptions, then use `kb` or `kv` to inspect frames with arguments and frame pointer data.

Attribute the stack before assigning blame. `lm vm <driver>` prints load address, timestamp and image path, and a stale timestamp next to a recent crash often points to an outdated build. `!drvobj <driver> 2` shows dispatch routines and attached devices, while `!irp` on a pending IRP reveals the stack location that was being processed. Enable Driver Verifier before reproduction when the dump shows memory corruption, then capture a fresh dump with Task Manager, `procdump -ma`, or the `!dump` extension rather than guessing from a single stale trace.

## Recording and Replaying Execution with Time Travel Debugging

Time Travel Debugging, or TTD, records a process from launch or attachment into a trace file, then replays it instruction by instruction in either direction. Because every thread, register write and memory access is captured, non-deterministic defects such as race conditions, intermittent heap corruption and use-after-free become reproducible. TTD covers user-mode code; kernel-mode tracing is not supported.

Start a recording with **File > Start Recording**, or launch it from the command line with `windbg -ttd -o MyApp.exe`. The trace is written to a `.run` file alongside a `.idx` index; open the trace later with **File > Open Trace File**. Replay uses the familiar controls with reversed semantics: `g-` steps backward, `p-` steps back over a call, and `!tt 25` jumps to a specific position on the timeline.

Breakpoints stay useful in both directions. Set a breakpoint at the line that corrupts state, run backward to the moment before the write, and inspect the heap block with `!heap -p -a <address>` to see who freed it. Scripted queries extend this: `dx @$cursession.TTD.Calls("kernel32!VirtualAlloc")` enumerates every matching call, and memory access queries list each read and write to a chosen address, exposing the writer of a stale pointer.

Automate repeated inspections with JavaScript loaded through `.scriptload`, and keep breakpoint conditions narrow to avoid oversized traces. Traces are large and record sensitive data, so budget disk space and scrub production traces before sharing them.

WinDbg Crash Analysis Toolkit is a practical collection of commands, techniques, and notes for investigating application crashes, system errors, memory problems, and unexpected behavior in Windows environments. It is designed for developers, system administrators, reverse engineers, and anyone who wants to understand how Windows applications fail and how to identify the root cause of a problem.

Before starting an investigation, configure the Microsoft symbol path and reload the available symbols by using .symfix followed by .reload. Once the symbols are loaded, the command !analyze -v can be used to generate a detailed report about the crash, including the exception code, probable cause, affected module, and additional diagnostic information. The .ecxr command switches to the context of the exception, while k displays the current call stack and helps identify the sequence of functions that led to the failure.

Additional commands can be used to inspect different parts of the debugging session. The lm command lists all loaded modules, while lmvm module displays detailed information about a specific module. The r command shows the current processor registers, dv displays local variables, and ~* k prints the call stack for every thread in the process. Breakpoints can be created with bp address, and program execution can be continued with g.

This toolkit can be used to analyze crash dump files, investigate access violations, examine corrupted memory, identify problematic drivers or libraries, inspect thread activity, and understand the relationship between exceptions and application behavior. A structured debugging process usually begins with symbol configuration, continues with a general crash analysis, and then moves toward examining the exception context, call stack, loaded modules, registers, threads, and relevant memory locations.

Crash dump files may contain sensitive information, including usernames, file paths, authentication tokens, application data, and fragments of memory. Always review a dump before sharing it publicly or sending it to another person. The goal of this project is to make WinDbg easier to use by collecting essential commands and practical debugging knowledge in one place.

Contributions, corrections, and additional examples are welcome. This project is distributed under the MIT License.
