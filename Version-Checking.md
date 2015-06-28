# Version Checking

Version strings can be split into 3 components: Major, Minor, and Build. Example:

**Version string:** `0.11.1`

| Component       | Number |
|:----------------|-------:|
| Major           |      0 |
| Minor           |     11 |
| Build           |      1 |

The version checker included in this release includes a boolean function, `IsVersionSupported()`, that takes in an addon's version instance and returns whether or not the current version of A2B can support that addon. There is also a second function, `CheckVersion()` that similarly takes in a version instance but instead throws an exception if `IsVersionSupported()` returned false.

For a version to be acceptable,
 * The **Major** components must be **equal**
 * The **Minor** components must be **equal**
 * A2B's **Build** component must be **greater than or equal to** the addon's Build component

The reasoning here is that we bump the Minor component every time we update to support the newest Alpha, and so an addon requesting version `0.10.0` is expecting an Alpha 10 compatible version of A2B, which `0.11.1` is not. _This also means we **must not break compatibility** between Build versions!_

A few examples:

| A2B Version | Addon Version | Compatible |
|:------------|:--------------|-----------:|
| `0.11.1`    | `0.10.0`      |     **NO** |
| `0.12.0`    | `0.11.1`      |     **NO** |
| `0.11.4`    | `0.11.1`      |    **YES** |
| `0.12.1`    | `0.12.1`      |    **YES** |
| `0.11.1`    | `0.11.4`      |     **NO** |

Defining the current A2B version is done in `A2BDataDefs/A2BData.xml` as follows:

```xml
<A2BDataDef>
	<defName>A2BCore</defName>
	<Version>0.11.1</Version>
	...
</A2BDataDef>
```

And in an addon, it's up to the addon's developer to decide how to add version checking support, and indeed whether to support version checks at all. 

In A2B_Teleporter, the required version is defined in `A2BTeleportDataDefs/A2BResearchDefs.xml` as follows:

```xml
<A2BTeleportDataDef>
	<defName>A2BTeleport</defName>
	<RequiredVersion>0.11.1</RequiredVersion>
	...
</A2BTeleportDataDef>
```

Actually performing the version check is straightforward:

```c#
public static class A2BTeleportData {

    public static A2BTeleportDataDef def;
    
    ...
    
    public static Version RequiredVersion;

    static A2BTeleportData() {
        def = DefDatabase<A2BTeleportDataDef>.GetNamed("A2BTeleport");
        
        RequiredVersion = new Version(def.RequiredVersion);
        A2BData.CheckVersion(RequiredVersion);
        
        ...
    }
    
    ...
}
```
