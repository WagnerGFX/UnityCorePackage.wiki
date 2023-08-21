This module's main use is to help debug code execution through the Profiler window.

## CorePackage.Debugging.ProfilerAPI.ScriptWatcher

It works by wrapping your code with the functions Begin() and End(), or with a using statement.


```
ScriptWatcher.Begin();
//Your Code
ScriptWatcher.End();

//OR

using (ScriptWatcher.Auto())
{
    //Your Code
}
```

Each time the wrapped code is executed, it will show under the Profiler module named Watches and in the CPU Usage's timeline and hierarchy views.

This allows to easily pinpoint the exact frame the function was called and identify execution data such as GCAlloc, execution time, performance spikes, etc.