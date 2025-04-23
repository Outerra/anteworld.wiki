
# Outerra Engine URL Resolving System

## Overview

URLs, as the name implies, are used to uniquely locate resources queried from other resources (e.g., texture files referenced by material files).

An Outerra URL consists of three parts: the **URL root**, the **file path**, and the **resource name**. In string representation, it looks like this:

```text
<root>/file path@resource name
```

- <code style="background-color:#f0f0f0">root</code> tells the URL resolver where to look for the <code style="background-color:#e8f4fd">file path</code>. Depending on the <code style="background-color:#f0f0f0">root</code>, the <code style="background-color:#e8f4fd">file path</code> may be relative, absolute, or empty.
- The <code style="background-color:#f0f0f0">root</code> is followed by a path separator (`/` or `\`) if needed.
- <code style="background-color:#fdf3e7">resource name</code> is an internal name used within the file specified by the file path. In string form, it is preceded by the `@` character.

The URL is resolved by the engine-side URL resolver, which takes the **URL object**, the **main root path**, and the **alternative root path** as arguments.  
*(e.g., The material subsystem uses the parent directory of the material file as the main root path, and the corresponding package's parent directory as the alternative root path.)*

To see how the URL resolver works in practice, check the [examples](#examples) below.

---

## Types of `<root>`

### 1. Main URL Root Path

- The resolver searches in the **main root path**.
- In the string form, `<root>` is an empty string, and no leading path separator is used.
- The `resource name` is optional.

Format:
```
[file path]@[resource name]
```
or simply:
```
[file path]
```

### 2. Alternative URL Root Path

- The resolver searches in the **alternative root path**.
- In the string form, `<root>` is empty, but a leading path separator is used.
- The `resource name` is optional.

Format:
```
/[file path]@[resource name]
```
or:
```
/[file path]
```

### 3. Project Packages URL Root Path

- The resolver searches in the **project’s package directory**.
- The `<pkg_proj>` tag is used as the `<root>`.
- Followed by a path and optionally a resource name.

Format:
```
<pkg_proj>/[path name]@[resource name]
```
or:
```
<pkg_proj>/[path name]
```

### 4. Root Packages URL Root Path

- The resolver searches in the **application’s root package directory**.
- The `<pkg_root>` tag is used as the `<root>`.
- Followed by a path and optionally a resource name.

Format:
```
<pkg_root>/[path name]@[resource name]
```
or:
```
<pkg_root>/[path name]
```

---

## Special Cases

### 1. Absolute Path

- `<root>` is omitted and the file path is a full absolute path.
- The resource name is optional.

Format:
```
[absolute file path]@[resource name]
```

> ⚠️ **Warning:** Using absolute paths is discouraged in production code. It is best to use them only for testing or debugging purposes.

### 2. Internal Path

- Both `<root>` and `file path` are omitted.
- Only the `resource name` is used, always starting with `@`.
- Used to address internal resources like class interfaces.

Format:
```
@[resource name]
```

---

## Examples

Assume the installation is at `C:\Outerra`. Then:

- **Root packages URL root path**:  
  `C:\Outerra\packages`
- **Project packages URL root path**:  
  `C:\Outerra\game\packages`

For developers working in `.../outerra_repo/bin`:

- **Root packages path**:  
  `.../outerra_repo/bin/packages`
- **Project packages path**:  
  `.../outerra_repo/bin/projects/[project name]/packages`

### Example 1: Material File

Material file path:
```
C:/Outerra/game/packages/some_package/variant1/materials.mtl
```

Corresponding package:
```
C:/Outerra/game/packages/some_package/some_package.pkg
```

Material subsystem uses:

- `*.mtl` parent directory as **main root path**
- `*.pkg` parent directory as **alternative root path**

Material JSON snippet:
```json
{
  "tex_albedo" : "textures/albedo.dds",
  "tex_normal" : "/normal.dds",
  "tex_roughness" : "<pkg_proj>/shared_textures/rough.dds",
  "tex_reflectance" : "<pkg_root>/shared_textures/rough.dds",
  "tex_opacity" : "C:/opacity.dds"
}
```

Resolution results:

- `"tex_albedo"` → No `<root>`, no leading slash → **main root path**:  
  `C:/Outerra/game/packages/some_package/variant1/textures/albedo.dds`

- `"tex_normal"` → No `<root>`, with leading slash → **alternative root path**:  
  `C:/Outerra/game/packages/some_package/normal.dds`

- `"tex_roughness"` → Uses `<pkg_proj>` → **project packages path**:  
  `C:/Outerra/game/packages/shared_textures/rough.dds`

- `"tex_reflectance"` → Uses `<pkg_root>` → **root packages path**:  
  `C:/Outerra/packages/shared_textures/rough.dds`

- `"tex_opacity"` → Absolute path →  
  `C:/opacity.dds`

---

### Example 2: Object Definition File

Object definition path:
```
C:/Outerra/game/packages/some_package/variant1/some_object.objdef
```

Used by the object subsystem:

- `.objdef` parent directory as **main root path**
- `.pkg` parent directory as **alternative root path**

JSON snippet:
```json
{
  "script" : "/script.dll@some_object_implementation"
}
```

Resolution:

- **File path**:  
  `C:/Outerra/game/packages/some_package/script.dll`

- **Resource name**:  
  `some_object_implementation` (used as an interface within `script.dll`)

---

Let me know if you'd like this converted into a downloadable file too!