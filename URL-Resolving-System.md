# Outerra URL Resolving System

URLs, as the name implies, are used to uniquely locate the resources queried from other resources (e.g. texture files from material files).  
The Outerra URL consists of three parts: URL root, file path, and resource name. In the string representation, it looks like this:  

```text
[<root>]/[file path]@[resource name]
```

`<root>` tells the URL resolver where to look for the `file path`. Depending on the `<root>`, the `file path` may be a relative path, absolute path, or an empty string.  
In the string form, the `<root>` is followed by a path separator (`/` or `\`) before the `file path`, if needed.  
`resource name` is used as an internal name within the file specified by the `file path`. In string form, it is preceded by the `@` character.  
The URL is resolved by the URL resolver on the engine side, which takes a URL object, `main root path`, and `alternative root path` as arguments (e.g., the Material subsystem uses the parent directory of the material file as `main root path` and the corresponding package parent directory as `alternative root path`).  
To see how the URL resolver works in practice, check the [examples](#examples) below.

## URL Root Types

There are these types of `<root>`:

1. **Main URL Root Path** – Tells the resolver to look in the main root path argument for the `file path`. In string form, the `<root>` is an empty string and the following path separator is omitted. The `resource name` is optional. Resulting format:
   ```
   [file path]@[resource name]
   ```

2. **Alternative URL Root Path** – Tells the resolver to look in the alternative root path argument for the `file path`. In string form, the `<root>` is an empty string and a leading path separator is used. The `resource name` is optional. Resulting format:
   ```
   /[file path]@[resource name]
   ```

3. **Project Packages URL Root Path** – Tells the resolver to look in the project’s package directory for the `file path`. In string form, `<pkg_proj>` is used as the `<root>`, followed by a path separator and `file path`. The `resource name` is optional. Resulting format:
   ```
   <pkg_proj>/[file path]@[resource name]
   ```

4. **Root Packages URL Root Path** – Tells the resolver to look in the application’s root package directory for the `file path`. In string form, `<pkg_root>` is used as the `<root>`, followed by a path separator and `file path`. The `resource name` is optional. Resulting format:
   ```
   <pkg_root>/[file path]@[resource name]
   ```

## Special Cases

1. **Absolute Path** – The `<root>` part is not present and the `file path` contains an absolute path. The `resource name` is optional.
   ```
   [absolute file path]@[resource name]
   ```
   > ⚠️ **Warning:** Using absolute paths is discouraged in production code. It is best to use them only for testing or debugging purposes.

2. **Internal Path** – Both `<root>` and `file path` are omitted. Only the `resource name` is used, so the URL always starts with `@`.
   ```
   @[resource name]
   ```

## Examples

Assume the installation is placed in `C:\Outerra`:
- Root packages URL root path: `C:\Outerra\packages`
- Project packages URL root path: `C:\Outerra\game\packages`

For developers using `.../outerra_svn/bin`:
- Root packages path: `.../outerra_svn/bin/packages`
- Project packages path: `.../outerra_svn/bin/projects/[project name]/packages`

### Material File Example

```json
{
  "tex_albedo": "textures/albedo.dds",
  "tex_normal": "/normal.dds",
  "tex_roughness": "<pkg_proj>/shared_textures/rough.dds",
  "tex_reflectance": "<pkg_root>/shared_textures/rough.dds",
  "tex_opacity": "C:/opacity.dds"
}
```

Material file path:  
`C:/Outerra/game/packages/some_package/variant1/materials.mtl`  
Package path:  
`C:/Outerra/game/packages/some_package/some_package.pkg`  

Resolution:
- `"tex_albedo"` → main root path → `C:/Outerra/game/packages/some_package/variant1/textures/albedo.dds`
- `"tex_normal"` → alternative root path → `C:/Outerra/game/packages/some_package/normal.dds`
- `"tex_roughness"` → project packages → `C:/Outerra/game/packages/shared_textures/rough.dds`
- `"tex_reflectance"` → root packages → `C:/Outerra/packages/shared_textures/rough.dds`
- `"tex_opacity"` → absolute path → `C:/opacity.dds`

### Object Definition File Example

```json
{
  "script": "/script.dll@some_object_implementation"
}
```

Objdef file path:  
`C:/Outerra/game/packages/some_package/variant1/some_object.objdef`  

Resolution:
- Script path → `C:/Outerra/game/packages/script.dll`
- Resource name → `some_object_implementation`

The resource name refers to an internal interface or symbol within `script.dll`.
