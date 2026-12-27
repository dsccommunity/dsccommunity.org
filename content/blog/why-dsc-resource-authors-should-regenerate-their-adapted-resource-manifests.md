---
title: "Why DSC resource authors should regenerate their adapted resource manifests"
date: 2026-12-27T00:00:00+01:00
draft: false
author: Gijsreyn
dsc_family: "Microsoft DSC"
---

In June, I wrote about [generating adapted resource manifests][00] using the
`DscResource.Authoring`. The module was still in preview back then. Since that
post, versions 0.2.0 and 0.3.0 were released, and the manifests they generate
look different from the ones you saw there.

If you created a resource manifest using the version in my earlier post
what you get now will look a little different. Assuming you read the earlier
post and have been shipping these manifests along with your module, the only
thing you need to know from this one is: **do it again**.
The old manifests reference a schema that DSC no longer uses.
If your resource contains a `WhatIf()` method for any of its classes,
DSC versions 3.3 and above won't even load your manifest.
Do you still support DSC 3.2? Then read [step 5][05] before you release, because
those classes need one extra change.

This post goes through what changed, why it changed, and what you need to do as
a resource author.

## What was wrong with the first manifests

Let's start with a simple class-based resources. It has a key property, which is
an integer within a specific range. There are only a handful of possible values.
You also need to pass along a credential:

```powershell
[DscResource()]
class WebEndpoint
{
    [DscProperty(Key)]
    [ValidateLength(1, 64)]
    [System.String] $Name

    [DscProperty()]
    [System.String] $IPAddress

    [DscProperty(Mandatory)]
    [ValidateRange(1, 65535)]
    [System.Int32] $Port

    [DscProperty()]
    [ValidateSet('Http', 'Https')]
    [System.String] $Protocol = 'Https'

    [DscProperty()]
    [System.Management.Automation.PSCredential] $Credential

    [WebEndpoint] Get() { <# ... #> }
    [bool] Test() { <# ... #> }
    [void] Set() { <# ... #> }
    [string] WhatIf() { <# ... #> }
    [void] Delete() { <# ... #> }
}
```

I generated a manifest for this class with the preview from the first post and
once more with 0.3.0. The following image shows the differences:

![The same class in the first previews and in version 0.3.0][img-before-after]

Three of them were pretty serious problems.

### DSC didn't like the manifest

The preview mapped a `WhatIf()` method to the `whatIf` capability. That's what
it was called in DSC 3.2. DSC 3.3 renamed it to `setWhatIf`. If DSC doesn't
recognize a capability, it can't process the rest of your manifest:

```text
WARN Failed to load manifest: Invalid manifest for adapted resource
'ServerDemo.WebEndpoint.dsc.adaptedResource.json': unknown variant `whatIf`,
expected one of `get`, `set`, `setHandlesExist`, `setWhatIf`, `test`, `delete`,
`deleteWhatIf`, `export`, `resolve`
```

This warning comes from 3.4.0-preview.5. In DSC 3.3.0, that message just appears
at the `info` level. So you just don't see your resource in the list and you
have no idea why.

When you put all your resources in a single `*.dsc.manifests.json` file, a
single error like this will kill all the other resources in the file.

### DSC ignored the schema

The preview embedded the JSON schema in a `schema.embedded` property. DSC looks
for the schema in the `schema` property, so it wouldn't see your properties.
Any configuration with a `port: 70000` would zip right through to PowerShell and
you'd get a big PowerShell exception back instead of a useful error message.

### The schema didn't match the class

Stuff like fully qualified types (like `[System.Int32]`) and credentials got
converted to `string`. Properties with `[ValidateRange()]` and
`[ValidateLength()]` were never serialized into the schema.
Fortunately, nobody cared, since nothing was being validated against the schema.

## What 0.3.0 produces

Here's the `port` and `protocol` properties from the same class in 0.3.0:

```json
{
  "port": {
    "type": "integer",
    "minimum": 1,
    "maximum": 65535,
    "title": "Port",
    "description": "The port the endpoint listens on."
  },
  "protocol": {
    "type": "string",
    "anyOf": [
      { "enum": ["Http", "Https"] },
      { "pattern": "^(?i:Http|Https)$" }
    ],
    "title": "Protocol",
    "default": "Https",
    "description": "The protocol of the endpoint."
  }
}
```

You might be wondering about that `anyOf` bit. PowerShell ignores case when
validating a `[ValidateSet()]`. In a JSON schema, you have to use an `enum`.
The `enum` lets your editor know what values to offer as suggestions.
The `pattern` means we'll still accept `https`.

The module now also picks up the following from your class:

| In your class                             | In the schema                       |
|-------------------------------------------|-------------------------------------|
| `[int]`, `[byte]` and other integer types | `minimum` and `maximum` of the type |
| `[ValidateRange()]`                       | `minimum` and `maximum`             |
| `[ValidateLength()]`                      | `minLength` and `maxLength`         |
| `[ValidateCount()]`                       | `minItems` and `maxItems`           |
| `[ValidatePattern()]`                     | `pattern`                           |
| `[string] $Ensure = 'Present'`            | `default`                           |
| `[AllowNull()]`                           | `null` is accepted                  |
| `[PSCredential]` and `[SecureString]`     | `writeOnly`                         |
| A class defined in the same file          | A definition under `$defs`          |
| `[System.ComponentModel.Description()]`   | `description`, if the help has none |

Every manifest also gets two new keywords. `x-dsc-getRequired` lists the
properties that DSC needs for a `get`, which are your keys.
`x-dsc-outputSchema` describes the state your resource returns.

## Your manifest is now a contract

Why are we talking about all this now? Because DSC is changing. In the versions
of DSC available for download today, the PowerShell adapter accepts any input.
[Pull request 1775][01] in the DSC repo changes that. Going forward, DSC checks
the input against your manifest schema before your class runs, and the state
your class returns after that:

![DSC validates the input and the returned state][img-validation-flow]

A port that is out of range now gives the user a single line:

```text
ERROR Schema: 70000 is greater than the maximum of 65535
```

The same pull request makes the adapter return property names in camelCase, and
the schema uses those names too. JSON schema is case-sensitive, so
this input is no longer valid:

```powershell
dsc resource test -r ServerDemo/WebEndpoint -i '{"Name":"web","Port":443}'
```

```text
ERROR Schema: "name" is a required property
```

It has to be `name` and `port`. Your class doesn't change. You can keep writing
`$Name` and `$IPAddress` in PowerShell, but your users write `name` and
`ipAddress` in their configuration documents.

### Which DSC version does what

At the time of writing, the pull request is merged, but it isn't part of a
release yet. The latest stable version is 3.3.0 and the latest preview is
3.4.0-preview.5. That gives you three situations:

| DSC version                             | Old manifest                                                      | Manifest from 0.3.0                      |
|-----------------------------------------|-------------------------------------------------------------------|------------------------------------------|
| 3.2                                     | Loads                                                             | Doesn't load if the class has `WhatIf()` |
| 3.3.0 up to 3.4.0-preview.5             | Doesn't load if the class has `WhatIf()`                          | Loads, input isn't validated             |
| The first release with the pull request | Doesn't load if the class has `WhatIf()`, otherwise not validated | Loads, input and output are validated    |

> [!IMPORTANT]
> Don't combine the `dsc` executable of one version with the adapter scripts of
> another. A new executable with an old adapter gets `Name` back where the
> schema expects `name`, and then even a correct `get` fails.

## What you need to do

These are the five steps for your own module:

![Five steps for resource authors][img-author-steps]

### 1. Generate the manifests again

First, check if you have manifests from an earlier version. Run this in the
folder of your built module:

```powershell
$outdated = Get-ChildItem -Recurse -Include '*.dsc.adaptedResource.json', '*.dsc.manifests.json' |
    Where-Object {
        $json = Get-Content -Path $_.FullName -Raw | ConvertFrom-Json

        # A list file keeps its manifests under adaptedResources
        @($json) + @($json.adaptedResources) | Where-Object { $_.schema.embedded }
    }

$outdated.FullName
```

Every file in the result is outdated, because the versions before 0.3.0 always
wrote the schema under `schema.embedded`. If your module uses the build tasks,
make sure `RequiredModules.psd1` resolves to 0.3.0 or later:

```powershell
@{
    'DscResource.Authoring' = '0.3.0'
}
```

Then resolve the dependencies and build:

```powershell
./build.ps1 -ResolveDependency -Tasks build
```

> [!NOTE]
> Don't skip `-ResolveDependency`, even with `latest` as the version. A normal
> build uses the copy that is already in `output/RequiredModules`, which can
> still be a preview.

Do you call the command yourself? Then remove the outdated files first:

```powershell
$outdated | Remove-Item
```

The example in my first post created `WebEndpoint.dsc.adaptedResource.json`. The
one below adds the module name to the file name, so it doesn't overwrite the old
file. With both files in your module, DSC finds two manifests for the same
resource and can pick the old one.

> [!IMPORTANT]
> If you added your own resources to a `*.dsc.manifests.json` file, keep a copy
> of those entries before you remove it.

Now generate the new files:

```powershell
New-DscAdaptedResourceManifest -Path ./output/MyModule/MyModule.psd1 |
    ForEach-Object {
        $fileName = '{0}.dsc.adaptedResource.json' -f ($_.Type -replace '/', '.')
        $_.ToJson() | Set-Content -Path ./output/MyModule/$fileName
    }
```

Don't fix the old files by hand. You generate them again with the next release
anyway.

### 2. Let the class describe the rules

Everything you declare on the class now reaches the user, so it's worth going
through your properties once:

- Use the real type. An `[int]` gives the user a better message than a
  `[string]` that you convert later.
- Move checks from `Set()` to an attribute where you can. A range check inside
  a method is invisible to DSC, and `[ValidateRange()]` isn't.
- Initialize a property if it has a default value.
- Describe every property, in the comment-based help or with a `Description`
  attribute.
- Make `Export()` static. The module only adds the `export` capability for a
  static method, because that's how the adapter calls it.

You also get a warning if your class has a `Delete()` method:

```text
WARNING: WebEndpoint implements Delete(), but the PowerShell adapters cannot
invoke it. The 'delete' capability is not emitted.
```

You can keep the method, but DSC won't call it. Handle the removal in `Set()`.

### 3. Clean up your overrides

In the first post, I used property overrides to add what the module
couldn't find in the class. A part of those is no longer needed. Remove the
overrides that only repeat a range, a length, or a default value.

Pay extra attention to overrides with an `enum`. An override is added to what
the module generates, so the property below becomes case-sensitive again:

```yaml
DscResource.Authoring:
  Create_DscAdaptedResourceManifests:
    PropertyOverrides:
      WebEndpoint:
        - Name: Protocol
          JsonSchema:
            enum: # Remove this, [ValidateSet()] already covers it
              - Http
              - Https
```

The names of your overrides don't have to change. Both `Protocol` and
`protocol` work.

### 4. Move your examples to camelCase

Your users copy the examples from your README and your wiki. Change the property
names in those examples now, because camelCase already works with the
current versions of DSC:

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
  - name: Public website
    type: ServerDemo/WebEndpoint
    properties:
      name: web
      ipAddress: 127.0.0.1
      port: 443
```

There is one side effect until your users have a version that validates. The
adapter still returns `Name` there, so a `test` can list `name` and `port` under
`differingProperties`, even though `inDesiredState` is `true`.

Mention the new names in your changelog as well. For users who move to a DSC
version that validates, a configuration with `Name` stops working.

If you're not sure about a name, ask DSC:

```powershell
dsc resource schema -r ServerDemo/WebEndpoint
```

### 5. Test with supported versions of DSC

First you want to verify the manifest can be loaded. Set the `info` trace level;
otherwise DSC 3.3.0 won't display a manifest load failure:

```powershell
dsc --trace-level info resource list 'ServerDemo/*'
```

If your resource isn't in the list, look for `Failed to load manifest` in the
output.

Next, test your resource with a `get` and `test` using valid input, and also some
invalid input.

Are you still supporting DSC 3.2? If so, does your resource implement a `WhatIf()`
class? If you're using the newer capability name, DSC 3.2 won't load the manifest.
That means your resource will still be called, because DSC 3.2 will attempt to
find your resource by iterating over all the adapters.

No capability name works in both versions, so remove it from the generated
files:

```powershell
$files = Get-ChildItem -Path ./output/MyModule -Recurse -Include '*.dsc.adaptedResource.json', '*.dsc.manifests.json'

foreach ($file in $files) {
    $json = Get-Content -Path $file.FullName -Raw | ConvertFrom-Json

    @($json) + @($json.adaptedResources) |
        Where-Object { $_.capabilities } |
        ForEach-Object { $_.capabilities = @($_.capabilities -ne 'setWhatIf') }

    $json | ConvertTo-Json -Depth 20 | Set-Content -Path $file.FullName
}
```

There's no way to control this from the build tasks, so do this after every build
until you no longer support DSC 3.2.

## Wrap-up

The first manifests from `DscResource.Authoring` let DSC discover your
resources. With version 0.3.0, the manifest also tells DSC what your resource
accepts and returns. DSC will be checking you.

As a resource author, there's not much work for you to do. Just regenerate your
manifests, annotate your class with rules and write your examples in camelCase.
Everything else is handled by the build task.

All the details are in the [wiki][02] and the [changelog][03]. Got a class
that's producing the wrong schema? File an [issue][04] with the class
definition and we'll take a look.

<!-- Link reference definitions -->
[00]: /blog/how-to-generate-microsoft-dsc-adapted-resource-manifests-with-dscresource.authoring/
[01]: https://github.com/PowerShell/DSC/pull/1775
[02]: https://github.com/dsccommunity/DscResource.Authoring/wiki
[03]: https://github.com/dsccommunity/DscResource.Authoring/blob/main/CHANGELOG.md
[04]: https://github.com/dsccommunity/DscResource.Authoring/issues
[05]: #5-test-with-the-dsc-versions-you-support

<!-- Images reference definitions -->
[img-before-after]: /images/dsc-authoring-manifest-before-after.png
[img-validation-flow]: /images/dsc-authoring-validation-flow.png
[img-author-steps]: /images/dsc-authoring-author-steps.png
