# Advanced Features

## Custom loading of projects

MvsSln provides related virtual methods for your convenience since we're still using the original MS implementation for work with *project files*.

As the real example, the [.NET DllExport](https://github.com/3F/DllExport) project uses this way to avoid some problems when loading unsupported project types:

* https://github.com/3F/DllExport/blob/4db7142930fed74e3cb2a168b97350325a219257/Wizard/DxpIsolatedEnv.cs#L36

That is, you can easily try to override actual loading with any custom logic as you need. For example:

```csharp
+Microsoft.Build.dll //  ~ it could be custom reference in your env

using net.r_eg.MvsSln;
using net.r_eg.MvsSln.Core;
...

public class MyEnv: IsolatedEnv, IEnvironment, IDisposable
{
    public MyEnv(ISlnResult data)
        : base(data)
    {

    }

    protected override Microsoft.Build.Evaluation.Project Load(string path, IDictionary<string, string> properties)
    {
        return base.Load(path, properties); //TODO: your awesome logic 
    }
    
    protected override void Dispose(bool disposing) => base.Dispose(disposing);
}
...
```
*Please note: [2.4](https://github.com/3F/MvsSln/commit/a3694d5e590d209623c0d37edc1b7ddaf2a23185) introduces XProjectEnv (spitted IsolatedEnv as the base but without IDisposable)  [[?]](https://github.com/3F/MvsSln/pull/17#issue-298111498)*


Now, just provide your implementation for MvsSln. For example:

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
