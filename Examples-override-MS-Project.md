# Examples

## How to override loading of projects

MvsSln provides an virtual method for your convenience while we still use an original MS implementation.

As the real example, the [DllExport](https://github.com/3F/DllExport) project also uses this to avoid some problems when loading:

* https://github.com/3F/DllExport/blob/edddda646a4d7fe2615f5beee81186d30c3cdc66/Wizard/DxpIsolatedEnv.cs#L36


So you can also try to override [`IsolatedEnv.Load`](https://github.com/3F/MvsSln/blob/master/MvsSln/Core/IsolatedEnv.cs) by yourself with custom logic as you need. For example:


```csharp
+Microsoft.Build.dll // GAC ~ Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0\Microsoft.Build.dll

using net.r_eg.MvsSln;
using net.r_eg.MvsSln.Core;
...

public class MyEnv: IsolatedEnv, IEnvironment
{
    public MyEnv(ISlnResult data)
        : base(data)
    {

    }

    protected override Microsoft.Build.Evaluation.Project Load(string path, IDictionary<string, string> properties)
    {
        return base.Load(path, properties); //TODO: your awesome logic should be here
    }
}
...
```

Now you're ready to use your wrapper with MvsSln, for example:
```csharp
using(var sln = new Sln(file, SlnItems.Projects
                                | SlnItems.SolutionConfPlatforms
                                | SlnItems.ProjectConfPlatforms))
{
    IEnvironment env = new MyEnv(sln.Result);
    env.LoadMinimalProjects();
    ...

    sln.Result.ProjectItems.Where(p => p.path == "special\\projectfile.csproj");
    ...
}
```
