# How To Test

To run corefx unit test on mono runtime, you need to modify test overlay.

1. Remove `mscorlib.dll` from overlay.
2. Create symbolic link to all `*.Native.so` files.
```
lrwxrwxrwx 1 sjlee sjlee 30 Sep 26 11:34 libSystem.Globalization.Native.so -> System.Globalization.Native.so
lrwxrwxrwx 1 sjlee sjlee 31 Sep 26 11:34 libSystem.IO.Compression.Native.so -> System.IO.Compression.Native.so
lrwxrwxrwx 1 sjlee sjlee 16 Sep 20 11:59 libSystem.Native.so -> System.Native.so
lrwxrwxrwx 1 sjlee sjlee 25 Sep 26 11:34 libSystem.Net.Http.Native.so -> System.Net.Http.Native.so
lrwxrwxrwx 1 sjlee sjlee 29 Sep 26 11:34 libSystem.Net.Security.Native.so -> System.Net.Security.Native.so
lrwxrwxrwx 1 sjlee sjlee 46 Sep 26 11:34 libSystem.Security.Cryptography.Native.OpenSsl.so -> System.Security.Cryptography.Native.OpenSsl.so
lrwxrwxrwx 1 sjlee sjlee 38 Sep 26 11:34 libSystem.Security.Cryptography.Native.so -> System.Security.Cryptography.Native.so
```
3. Add overlay path to $LD_LIBRARY_PATH environment variable.
```
LD_LIBRARY_PATH="<overlay path>:$LD_LIBRARY_PATH"
```
4. If you don't run a test in <overlay path>, you need to set MONO_PATH environment varible to <overlay path>.
```
export MONO_PATH=<overlay path> 
```
5. Execute test.
Actually, you need to modify `run-test.sh` to modify `RunTest.sh` on the fly. 
For example, https://github.com/lemmaa/bin/blob/master/corefx-test-mono/run-test-mono.sh

# Test Result on Raspberry-Pi2/Ubuntu 14.04LTS - (2016/09/23)

### mono
- Mono JIT compiler version 4.4.2 (Stable 4.4.2.11/f72fe45 Fri Jul 29 10:21:58 UTC 2016)
- Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com

### CoreFX
- HASH: 5f88298a660478284149cdcc77ae22790ef42146 (not sure, inferred from build date)
- Running --outlerloop test

### Test Log
- https://raw.githubusercontent.com/lemmaa/help/master/log/corefx-Linux.arm.Release-test-mono-20160923-0926-2.log

### Test Summary
- Number of TCs tested : 263,692 (TCs in crashed dlls excluded)
- Failed : 1,800

### Failed Tests (1,800 from 42 DLLs)
```
System.AppContext.Tests  Total: 15, Errors: 0, Failed: 15, Skipped: 0, Time: 0.939s
System.Buffers.Tests  Total: 48, Errors: 0, Failed: 5, Skipped: 0, Time: 1.364s
System.Collections.Concurrent.Tests  Total: 1216, Errors: 0, Failed: 4, Skipped: 0, Time: 47.771s
System.Collections.Immutable.Tests  Total: 1258, Errors: 0, Failed: 1, Skipped: 0, Time: 17.278s
System.Collections.NonGeneric.Tests  Total: 3886, Errors: 0, Failed: 30, Skipped: 0, Time: 18.453s
System.ComponentModel.Annotations.Tests  Total: 455, Errors: 0, Failed: 2, Skipped: 0, Time: 1.977s
System.Data.SqlClient.Tests  Total: 82, Errors: 0, Failed: 2, Skipped: 0, Time: 8.288s
System.Diagnostics.DiagnosticSource.Tests  Total: 22, Errors: 0, Failed: 10, Skipped: 0, Time: 34.320s
System.Diagnostics.Process.Tests  Total: 99, Errors: 0, Failed: 6, Skipped: 0, Time: 34.995s
System.Diagnostics.Tracing.Tests  Total: 26, Errors: 0, Failed: 24, Skipped: 0, Time: 0.695s
System.Dynamic.Runtime.Tests  Total: 2886, Errors: 0, Failed: 5, Skipped: 2, Time: 278.666s
System.Globalization.Calendars.Tests  Total: 1435, Errors: 0, Failed: 4, Skipped: 0, Time: 4.325s
System.IO.Packaging.Tests  Total: 132, Errors: 0, Failed: 98, Skipped: 0, Time: 3.188s
System.IO.Tests  Total: 461, Errors: 0, Failed: 2, Skipped: 0, Time: 3.030s
System.IO.UnmanagedMemoryStream.Tests  Total: 29, Errors: 0, Failed: 2, Skipped: 0, Time: 1.372s
System.Json.Tests  Total: 68, Errors: 0, Failed: 46, Skipped: 0, Time: 2.831s
System.Linq.Expressions.Tests  Total: 26756, Errors: 0, Failed: 148, Skipped: 5, Time: 220.792s
System.Linq.Parallel.Tests  Total: 159263, Errors: 0, Failed: 502, Skipped: 0, Time: 1085.566s
System.Linq.Tests  Total: 1874, Errors: 0, Failed: 6, Skipped: 0, Time: 8.586s
System.ObjectModel.Tests  Total: 1832, Errors: 0, Failed: 10, Skipped: 0, Time: 13.880s
System.Reflection.CoreCLR.Tests  Total: 4, Errors: 0, Failed: 2, Skipped: 0, Time: 0.877s
System.Reflection.Emit.Lightweight.Tests  Total: 58, Errors: 0, Failed: 28, Skipped: 0, Time: 1.190s
System.Reflection.Tests  Total: 887, Errors: 0, Failed: 62, Skipped: 0, Time: 2.649s
System.Reflection.TypeExtensions.CoreCLR.Tests  Total: 8, Errors: 0, Failed: 2, Skipped: 0, Time: 0.909s
System.Reflection.TypeExtensions.Tests  Total: 411, Errors: 0, Failed: 29, Skipped: 0, Time: 1.885s
System.Runtime.Handles.Tests  Total: 9, Errors: 0, Failed: 1, Skipped: 0, Time: 0.961s
System.Runtime.InteropServices.Tests  Total: 26, Errors: 0, Failed: 1, Skipped: 0, Time: 1.294s
System.Runtime.Numerics.Tests  Total: 1283, Errors: 0, Failed: 5, Skipped: 0, Time: 201.627s
System.Runtime.Serialization.Json.Tests  Total: 140, Errors: 0, Failed: 104, Skipped: 0, Time: 5.742s
System.Runtime.Serialization.Xml.Tests  Total: 178, Errors: 0, Failed: 136, Skipped: 0, Time: 6.388s
System.Security.SecureString.Tests  Total: 43, Errors: 0, Failed: 13, Skipped: 0, Time: 1.607s
System.Text.Encodings.Web.Tests  Total: 302, Errors: 0, Failed: 83, Skipped: 0, Time: 49.265s
System.Text.Encoding.Tests  Total: 9481, Errors: 0, Failed: 33, Skipped: 0, Time: 11.212s
System.Text.RegularExpressions.Tests  Total: 826, Errors: 0, Failed: 359, Skipped: 0, Time: 3.281s
System.Threading.Tasks.Extensions.Tests  Total: 44, Errors: 0, Failed: 1, Skipped: 0, Time: 1.251s
System.Threading.Tasks.Parallel.Tests  Total: 304, Errors: 0, Failed: 1, Skipped: 0, Time: 71.258s
System.Threading.Timer.Tests  Total: 27, Errors: 0, Failed: 3, Skipped: 0, Time: 4.409s
System.Diagnostics.TraceSource.Tests  Total: 248, Errors: 0, Failed: 2, Skipped: 0, Time: 2.836s
System.Globalization.Extensions.Tests  Total: 269, Errors: 0, Failed: 1, Skipped: 0, Time: 1.509s
System.Security.Cryptography.Algorithms.Tests  Total: 454, Errors: 0, Failed: 1, Skipped: 0, Time: 40.973s
System.Text.Encoding.CodePages.Tests  Total: 740, Errors: 0, Failed: 5, Skipped: 0, Time: 2.442s
System.Net.Security.Tests  Total: 129, Errors: 0, Failed: 6, Skipped: 2, Time: 1605.562s
```

### Crashed DLLs (5)
```
System.Reflection.Emit.ILGeneration.Tests.dll
System.Reflection.Emit.Tests.dll
System.Runtime.Tests.dll
System.Threading.Tasks.Tests.dll
System.Net.Http.Functional.Tests.dll
```

### Killed DLLs (3)
```
System.Net.Requests.Tests.dll
System.Net.NetworkInformation.Functional.Tests.dll
System.Net.Security.Tests.dll
```

### Passed Tests (in 57 DLLs)
```
Microsoft.CSharp.Tests  Total: 1, Errors: 0, Failed: 0, Skipped: 0, Time: 0.797s
System.Collections.Tests  Total: 37408, Errors: 0, Failed: 0, Skipped: 0, Time: 134.961s
System.ComponentModel.Primitives.Tests  Total: 106, Errors: 0, Failed: 0, Skipped: 0, Time: 1.126s
System.ComponentModel.Tests  Total: 2, Errors: 0, Failed: 0, Skipped: 0, Time: 0.804s
System.ComponentModel.TypeConverter.Tests  Total: 208, Errors: 0, Failed: 0, Skipped: 0, Time: 1.636s
System.Composition.Convention.Tests  Total: 84, Errors: 0, Failed: 0, Skipped: 0, Time: 1.822s
System.Composition.Tests  Total: 143, Errors: 0, Failed: 0, Skipped: 0, Time: 4.531s
System.Console.Tests  Total: 100, Errors: 0, Failed: 0, Skipped: 0, Time: 7.588s
System.Data.Common.Tests  Total: 3, Errors: 0, Failed: 0, Skipped: 0, Time: 0.887s
System.Data.SqlClient.ManualTesting.Tests  Total: 70, Errors: 0, Failed: 0, Skipped: 70, Time: 0.451s
System.Diagnostics.Contracts.Tests  Total: 19, Errors: 0, Failed: 0, Skipped: 0, Time: 0.529s
System.Diagnostics.TextWriterTraceListener.Tests  Total: 45, Errors: 0, Failed: 0, Skipped: 0, Time: 1.018s
System.Diagnostics.Tools.Tests  Total: 6, Errors: 0, Failed: 0, Skipped: 0, Time: 1.075s
System.Drawing.Primitives.Tests  Total: 227, Errors: 0, Failed: 0, Skipped: 0, Time: 1.316s
System.IO.Compression.ZipFile.Tests  Total: 36, Errors: 0, Failed: 0, Skipped: 0, Time: 6.778s
System.IO.FileSystem.Primitives.Tests  Total: 4, Errors: 0, Failed: 0, Skipped: 0, Time: 0.884s
System.Linq.Queryable.Tests  Total: 710, Errors: 0, Failed: 0, Skipped: 0, Time: 4.236s
System.Net.WebHeaderCollection.Tests  Total: 53, Errors: 0, Failed: 0, Skipped: 0, Time: 1.114s
System.Net.WebSockets.Tests  Total: 168, Errors: 0, Failed: 0, Skipped: 0, Time: 1.114s
System.Numerics.Vectors.Tests  Total: 1062, Errors: 0, Failed: 0, Skipped: 0, Time: 39.409s
System.Reflection.Context.Tests  Total: 1, Errors: 0, Failed: 0, Skipped: 0, Time: 0.794s
System.Reflection.DispatchProxy.Tests  Total: 27, Errors: 0, Failed: 0, Skipped: 0, Time: 1.151s
System.Reflection.Extensions.Tests  Total: 39, Errors: 0, Failed: 0, Skipped: 0, Time: 0.987s
System.Reflection.Metadata.Tests  Total: 452, Errors: 0, Failed: 0, Skipped: 0, Time: 9.983s
System.Resources.Reader.Tests  Total: 25, Errors: 0, Failed: 0, Skipped: 0, Time: 1.067s
System.Resources.ResourceManager.Tests  Total: 22, Errors: 0, Failed: 0, Skipped: 0, Time: 0.893s
System.Resources.Writer.Tests  Total: 7, Errors: 0, Failed: 0, Skipped: 0, Time: 0.905s
System.Runtime.Performance.Tests  Total: 321, Errors: 0, Failed: 0, Skipped: 0, Time: 1.857s
System.Security.Claims.Tests  Total: 1, Errors: 0, Failed: 0, Skipped: 0, Time: 0.795s
System.Security.Cryptography.Primitives.Tests  Total: 55, Errors: 0, Failed: 0, Skipped: 0, Time: 1.483s
System.Text.Encoding.Extensions.Tests  Total: 5, Errors: 0, Failed: 0, Skipped: 0, Time: 0.859s
System.ValueTuple.Tests  Total: 87, Errors: 0, Failed: 0, Skipped: 0, Time: 1.759s
Common.Tests  Total: 381, Errors: 0, Failed: 0, Skipped: 0, Time: 59.034s
Microsoft.Win32.Primitives.Tests  Total: 1, Errors: 0, Failed: 0, Skipped: 0, Time: 0.795s
System.Diagnostics.Debug.Tests  Total: 17, Errors: 0, Failed: 0, Skipped: 0, Time: 0.940s
System.Diagnostics.FileVersionInfo.Tests  Total: 3, Errors: 0, Failed: 0, Skipped: 0, Time: 1.266s
System.IO.Compression.Tests  Total: 300, Errors: 0, Failed: 0, Skipped: 0, Time: 259.552s
System.IO.FileSystem.DriveInfo.Tests  Total: 5, Errors: 0, Failed: 0, Skipped: 0, Time: 0.956s
System.Net.Http.Unit.Tests  Total: 1375, Errors: 0, Failed: 0, Skipped: 0, Time: 4.892s
System.Net.NameResolution.Functional.Tests  Total: 14, Errors: 0, Failed: 0, Skipped: 0, Time: 1.249s
System.Net.NameResolution.Pal.Tests  Total: 13, Errors: 0, Failed: 0, Skipped: 0, Time: 1.003s
System.Net.NameResolution.Unit.Tests  Total: 3, Errors: 0, Failed: 0, Skipped: 0, Time: 0.485s
System.Net.Ping.Functional.Tests  Total: 30, Errors: 0, Failed: 0, Skipped: 0, Time: 4.303s
System.Net.Primitives.Functional.Tests  Total: 327, Errors: 0, Failed: 0, Skipped: 0, Time: 1.585s
System.Net.Primitives.Pal.Tests  Total: 104, Errors: 0, Failed: 0, Skipped: 0, Time: 1.130s
System.Net.Primitives.UnitTests.Tests  Total: 60, Errors: 0, Failed: 0, Skipped: 0, Time: 5.468s
System.Net.Requests.Tests  Total: 123, Errors: 0, Failed: 0, Skipped: 0, Time: 15.114s
System.Net.Security.Unit.Tests  Total: 42, Errors: 0, Failed: 0, Skipped: 0, Time: 0.988s
System.Private.Uri.Tests  Total: 484, Errors: 0, Failed: 0, Skipped: 0, Time: 14.665s
System.Private.Uri.Unit.Tests  Total: 28, Errors: 0, Failed: 0, Skipped: 0, Time: 2.539s
System.Runtime.InteropServices.RuntimeInformation.Tests  Total: 6, Errors: 0, Failed: 0, Skipped: 0, Time: 0.878s
System.Security.Cryptography.Encoding.Tests  Total: 161, Errors: 0, Failed: 0, Skipped: 0, Time: 1.354s
System.Security.Cryptography.OpenSsl.Tests  Total: 197, Errors: 0, Failed: 0, Skipped: 0, Time: 67.599s
System.Security.Cryptography.X509Certificates.Tests  Total: 548, Errors: 0, Failed: 0, Skipped: 0, Time: 6.670s
System.IO.FileSystem.Watcher.Tests  Total: 208, Errors: 0, Failed: 0, Skipped: 0, Time: 27.627s
System.Net.NetworkInformation.Functional.Tests  Total: 46, Errors: 0, Failed: 0, Skipped: 0, Time: 1.611s
System.Net.NetworkInformation.WinRT.Unit.Tests  Total: 5, Errors: 0, Failed: 0, Skipped: 0, Time: 0.814s
```
