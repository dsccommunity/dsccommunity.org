---
title: "What's new in ResourceBase for Microsoft DSC"
date: 2026-12-31T00:00:00+01:00
draft: true
author: Gijsreyn
dsc_family: "Microsoft DSC"
---

If you author class-based resources for the DSC Community, you probably
extend classes in the [DscResource.Base][01] module. You implement
`GetCurrentState()` and `Modify()` and the base class handles all of the
comparisons.

`ResourceBase` was designed for PSDSC. Extending it makes everything work fine in
Microsoft DSC via the PowerShell adapter, but your resources don't *speak*
DSC. Users have to specify `Ensure: Absent` instead of `_exist: false` like
every other resource. Users can't use `dsc resource delete`. They can't use
`--what-if` to see what will happen when they make a change, and `--trace-level debug`
doesn't give them any information about what your resource is doing.

You could just implement all that stuff in each resource. But then you'd have
to write all this plumbing over and over again, and each resource would act slightly
different. So I added this stuff to `ResourceBase`. All you have to do is describe what
your resource can do, and `ResourceBase` will ensure the resource has the behavior
DSC requires.

In my [last post][00], I wrote about the manifest at the front of your class.
This time I'll show you the class at the back. I'll create one fictitious resource
and through that you'll learn how to:

- Use `_exist` instead of `Ensure`, and understand what the base class checks when
  an object shouldn't exist.
- Determine whether your resource needs a `_purge`, and if so, add one.
- Add a method to allow your resource to work with `dsc resource delete`.
- Return the result of a set so your resource works with `--what-if`.
- Have your resource's messages appear in `dsc --trace-level`.
- Know which of these things already work in the current version of DSC.

Finally, I discuss remaining issues with the base class.

## A new resource: the access list

The `ServerDemo` module we looked at last time gains a resource.
The `ServerDemo/AccessList` represents who can be in a room. An
access list has a name, a way to add a member manually, and it can be
destroyed along with the room. So now all the manipulations in this post
have a purpose.

![The access list of the server room][img-access-list]

So, to keep things runnable on any box, a list is just a text file in your temp
folder
that contains a member on each line. A real list would interface to a badge
system or a directory or something at this point.

```powershell
using module DscResource.Base

# Send Write-Verbose and Write-Debug in this module to dsc.
[ResourceBase]::EnableDscLogging($ExecutionContext.SessionState)

[DscResource()]
class AccessList : ResourceBase
{
    [DscProperty(Key)]
    [System.String] $Name

    [DscProperty()]
    [System.String[]] $Members

    [DscProperty()]
    [System.Boolean] $_exist = $true

    # Applies to Members.
    [DscProperty()]
    [Nullable[System.Boolean]] $_purge

    AccessList() : base($PSScriptRoot)
    {
        $this.PurgeProperties = @('Members')
    }

    [AccessList] Get()
    {
        return ([ResourceBase] $this).Get()
    }

    [System.Boolean] Test()
    {
        return ([ResourceBase] $this).Test()
    }

    [void] Set()
    {
        ([ResourceBase] $this).Set()
    }

    static [System.Tuple[AccessList, System.String[]]] Set([AccessList] $instance)
    {
        return $instance.GetSetResult($false)
    }

    static [System.Tuple[AccessList, System.String[]]] Set([AccessList] $instance, [System.Boolean] $whatIf)
    {
        return $instance.GetSetResult($whatIf)
    }

    static [void] Delete([AccessList] $instance)
    {
        $instance.DeleteInstance()
    }

    hidden [void] SetHandlesExist()
    {
        # The PowerShell adapter looks for this method by name and never calls it.
    }

    # Every list is a text file with one member on each line.
    hidden [System.String] GetListPath([System.String] $name)
    {
        return Join-Path -Path ([System.IO.Path]::GetTempPath()) -ChildPath "ServerDemo/$name.txt"
    }

    hidden [System.Collections.Hashtable] GetCurrentState([System.Collections.Hashtable] $properties)
    {
        $path = $this.GetListPath($properties.Name)

        # Shown with --trace-level debug.
        Write-Verbose -Message "Reading the access list '$path'."

        if (-not (Test-Path -LiteralPath $path -PathType 'Leaf'))
        {
            # Leave out the key to report that the list does not exist.
            return @{}
        }

        return @{
            Name    = $properties.Name
            Members = [System.String[]] @(Get-Content -LiteralPath $path -ErrorAction 'Stop').Where({ $_ })
        }
    }

    hidden [void] Modify([System.Collections.Hashtable] $properties)
    {
        $path = $this.GetListPath($this.Name)

        if ($properties.ContainsKey('_exist') -and -not $properties._exist)
        {
            Remove-Item -LiteralPath $path -ErrorAction 'Stop'
            return
        }

        $current = @()

        if (Test-Path -LiteralPath $path -PathType 'Leaf')
        {
            $current = @(Get-Content -LiteralPath $path -ErrorAction 'Stop').Where({ $_ })
        }

        # Add holds the entries to add. Remove is empty without a purge.
        $change = $this.GetListChange('Members')
        $desired = @($current.Where({ $_ -notin $change.Remove })) + $change.Add

        $null = New-Item -Path (Split-Path -Path $path) -ItemType 'Directory' -Force
        Set-Content -LiteralPath $path -Value $desired -Encoding 'utf8' -ErrorAction 'Stop'
    }
}
```

Only two methods touch the system: `GetCurrentState()` reads the file and
`Modify()` writes or removes it. Everything else is a declaration. This is what
each of them gives your users:

| In the class                         | What it gives your users                          |
|--------------------------------------|---------------------------------------------------|
| `$_exist` and `SetHandlesExist()`    | `_exist: false` in a configuration removes a list |
| `$_purge` and `PurgeProperties`      | A say in what happens to members they didn't list |
| The static `Delete()`                | `dsc resource delete`                             |
| The two static `Set()` methods       | The result of a set, also for `--what-if`         |
| `[ResourceBase]::EnableDscLogging()` | The messages of the resource in `--trace-level`   |

So that's all of them.

> [!NOTE] > A module is required to hold your class. It needs to contain a
> manifest > that exports `AccessList` and a file called
> `en-US/AccessList.strings.psd1` > (which can be blank).

## `_exist`: should you even have this?

`Ensure` and `Present` & `Absent` in PSDSC resources. In Microsoft DSC we use
the canonical property `_exist` to ask the same question with values `true` and
`false`.
Please use this property if you create new resources for Microsoft DSC. Existing
resources may continue to use `Ensure`. Make sure to only declare one of the two.

```powershell
[DscProperty()]
[System.Boolean] $_exist = $true
```

Always keep the name lower case, underscore and default to
`$true`. Otherwise `_exist` defaults to `$false`. If you leave the
property out of the configuration, the object will be removed.

You never set `_exist` in `GetCurrentState()`. `Get()` handles this the
same way `Ensure` does:

- If `GetCurrentState()` returns every key property, `_exist` is `$true`.
- If it leaves out a key property, `_exist` is `$false`. That's the empty
  hashtable in the class above.

Request a list that doesn't exist, and you'll get back:

```powershell
dsc resource get --resource ServerDemo/AccessList --input '{"name":"archive"}'
```

```yaml
actualState:
  Name: archive
  Members: null
  _exist: false
  _purge: null
```

![A list that is there and one that is not][img-exist]

### Delete using a single line

To delete a list, a config sets `_exist` to `false`. You don't need to
prune the rest of the instance first:

```yaml
# remove.dsc.config.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
  - name: Server room
    type: ServerDemo/AccessList
    properties:
      name: server-room
      members:
        - alice
        - bob
      _exist: false
```

The base class only compares `_exist` if you set the desired one to `false`.
None of the other members in the config matter anymore:

- If the list is already gone, the instance is in the desired state and
  `Modify()` is skipped. The members that "are missing" don't bring it back.
- If the list exists, `Modify()` receives only `_exist = $false`. That's why
  the first lines of `Modify()` can remove the file and return.

### Tell DSC that `Set()` removes

DSC only calls `Set()` with `_exist: false` if the resource says that it
handles the removal. The PowerShell adapter looks for a method named
`SetHandlesExist` to find out. It never calls the method, so the body stays
empty:

```powershell
hidden [void] SetHandlesExist()
{
    # The PowerShell adapter looks for this method by name and never calls it.
}
```

> [!IMPORTANT]
> Declare `SetHandlesExist()` in the resource class itself. The adapter doesn't
> find it in a base class, which is why `ResourceBase` can't add it for you.
> Without it, `dsc config set` stops with
> `does not support delete and does not handle _exist as false`.

## `_purge`: what about the entries you didn't list

[`_purge`][03] is DSC's answer to one question: what should a resource do with
entries in a list that are on the system, but not specified in your config?

| `_purge`            | Entries not specified in the config |
|---------------------|-------------------------------------|
| `true`              | Delete                              |
| `false`, or not set | Ignore                              |

### You probably won't need it

`_purge` only makes sense if you have a list that's owned by some instance of
your resource. To see how `_purge` works in various types of resources, I
checked a bunch:

| Resource                                     | Manages what                       | Need `_purge`?                                     |
|----------------------------------------------|------------------------------------|----------------------------------------------------|
| The `WebEndpoint` from my last post          | A name, port, and protocol         | Nope. No lists                                     |
| A file full of content                       | Just a value                       | Nope. Content's either right or it's not           |
| A group containing members                   | A list of names                    | Yup                                                |
| The DNS servers on a network adapter         | A list where the order matters     | Nope. The base class ignores entry order           |
| The rules in a firewall profile              | A list of keyed objects            | Not yet. Only lists of simple values are supported |
| "Delete all scheduled tasks I didn't define" | Other instances, not a list in one | Nope. Different problem                            |

`_purge` is relevant when:

1. You have a list of simple things (strings, numbers, etc.) that's owned by
   some instance of your resource.
1. Other people are allowed to add entries to that list without editing your
   config.
1. The list entries don't have to be in any particular order.

That covers access lists perfectly. You just specify a property and add one
line to the constructor in your class:

```powershell
# Applies to Members.
[DscProperty()]
[Nullable[System.Boolean]] $_purge

AccessList() : base($PSScriptRoot)
{
    $this.PurgeProperties = @('Members')
}
```

Don't make `_purge` mandatory and don't give it a default value.
`PurgeProperties` names the lists it applies to.

### In practice

Let's give the server room a list with three members. Nobody remembers who
added mallory:

```powershell
$list = Join-Path -Path ([System.IO.Path]::GetTempPath()) -ChildPath 'ServerDemo/server-room.txt'

$null = New-Item -Path (Split-Path -Path $list) -ItemType 'Directory' -Force
Set-Content -Path $list -Value 'alice', 'bob', 'mallory'
```

The configuration only knows about alice and bob:

```yaml
# access.dsc.config.yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
  - name: Server room
    type: ServerDemo/AccessList
    properties:
      name: server-room
      members:
        - alice
        - bob
```

Without `_purge`, that's fine with the resource:

```powershell
dsc config test --file access.dsc.config.yaml
```

This is the line of the result that matters:

```yaml
inDesiredState: true
```

Mallory isn't in the configuration, so the resource ignores her. The list only
differs if it lacks somebody you asked for. Add carol to `members`, run
`dsc config set`, and she's added at the end:

```powershell
Get-Content -Path $list
```

```text
alice
bob
mallory
carol
```

Now add one line to the configuration:

```yaml
      members:
        - alice
        - bob
        - carol
      _purge: true
```

The same list is no longer in the desired state. `dsc config test` returns
`inDesiredState: false`, and `dsc config set` removes the one member that
nobody listed:

```text
alice
bob
carol
```

Run the test again and you get `true`.

![No purge vs. purge][img-purge]

You didn't have to do any of that comparison. When `Modify()` is called,
`GetListChange()` gives you all the new items to add and all the items to
delete. Here's what the base class does when you're dealing with a list in
`PurgeProperties`:

| Situation                     | Base class does                                                       |
|-------------------------------|-----------------------------------------------------------------------|
| `_purge` itself               | Never compared, never given to `Modify()`, empty in `Get()`           |
| Not purging                   | List is different only if it's missing an item from the configuration |
| Not purging and empty list    | Nothing happens                                                       |
| `_purge: true`                | An item that the configuration doesn't list is a difference           |
| `_purge: true` and empty list | List gets cleared                                                     |
| List items in different order | Never a difference                                                    |

> [!WARNING]
> Pay special attention to row 5. `members: []` _with_ `_purge: true` causes
> your list to get cleared. You _should_ expect this behavior from the
> property, but it will come as a big surprise in a configuration where you
> read members from a parameter that happens to be empty.

Previously, `_purge` was just another property to `ResourceBase`. Setting
`_purge: true` meant your resource could never enter the desired state,
because `_purge` is write-only and there is no value in the current state to
compare it to. And if you didn't set it, mallory was considered a difference.
Neither of those happens anymore.

There are a couple of things to keep in mind when adding `_purge` to your
resource:

- It only works for lists of basic types. To differentiate between items in a
  list of objects, you'd need to specify a key. We don't support that yet.
- Lists you don't declare in `PurgeProperties` are compared as before. All
  items must match.
- You should document any properties that support `_purge` in your resource.
  DSC asks all resources with the property to do this.
- `_purge` is for Microsoft DSC only. The logic that makes it work is
  implemented in the class, but the Windows LCM refuses a class that declares
  a property with a leading underscore. More about that
  [at the end of this post](#_exist-_purge-and-the-windows-lcm). If your
  resource also has to work with PSDSC, keep `Members`, `MembersToInclude`
  and `MembersToExclude`.

> [!NOTE]
> You might see `members` and `_purge` in `dsc config test`'s
> `differingProperties`, even when the list is in the desired state. That list
> is compiled by DSC and follows its own rules. Check `inDesiredState` to see
> what your resource thought.

## Delete: one more way to remove

I have to take something back here. In the last post I told you that DSC won't
call your `Delete()` method, and that you should handle the removal in `Set()`.
[Pull request 1958][02] in the DSC repo teaches both PowerShell adapters the
delete operation, so that advice has an expiry date now.

It means there are two ways to remove something with DSC, and the adapter looks
for a different method for each of them:

| Command                               | You pass        | The adapter looks for |
|---------------------------------------|-----------------|-----------------------|
| `dsc config set` with `_exist: false` | A configuration | `SetHandlesExist()`   |
| `dsc resource delete`                 | Only the keys   | A static `Delete()`   |

Both should do the same thing, and you already wrote it: the first lines of
`Modify()`. `DeleteInstance()` connects the second command to that code. It
sets `_exist` to `$false` and calls `Set()`.

![Two commands, one way out][img-delete]

The room is given up, so the list can go:

```powershell
dsc resource delete --resource ServerDemo/AccessList --input '{"name":"server-room"}'
```

There's no output. The exit code is `0` and the file is gone. Run it again and
it still ends with `0`, because of how `DeleteInstance()` works:

- If the object doesn't exist, `Modify()` isn't called.
- With `_exist`, the other properties of the instance are ignored. Only the
  keys matter.
- It works with `Ensure` as well. A resource that has `Ensure` instead of
  `_exist` gets `Absent`, so your existing resources can support
  `dsc resource delete` with the same small method. Pass only the keys there.
- A resource with neither property gets an error that says so. Override
  `DeleteInstance()` there and remove the object yourself.

Like `SetHandlesExist()`, `Delete()` has to be in the resource class itself.
Keep both. They serve different commands.

There's one loose end from my last post. `DscResource.Authoring` 0.3.0 leaves
`delete` out of the manifests it generates and warns you about it. That was
right for the adapters of that moment. It needs an update too, so keep an eye
on the [changelog][05] before you rely on `dsc resource delete` with a
generated manifest.

## What-if: the result of a set

`dsc config set --what-if` is a dry run, like `-WhatIf` in PowerShell. It
changes nothing. For each resource it shows the state before and the state the
resource would have after, so you can review a configuration before you apply
it.

In DSC, what-if isn't a separate operation. It's the set operation in a mode
that changes nothing. Only the resource knows what its set would do, so the
resource has to report the result instead of making the change.

A class does that with two static `Set()` methods. They return the state after
the change and the names of the properties that changed. `GetSetResult()`
builds both:

```powershell
static [System.Tuple[AccessList, System.String[]]] Set([AccessList] $instance)
{
    return $instance.GetSetResult($false)
}

static [System.Tuple[AccessList, System.String[]]] Set([AccessList] $instance, [System.Boolean] $whatIf)
{
    return $instance.GetSetResult($whatIf)
}
```

| Call                   | What it does                       | What it returns                    |
|------------------------|------------------------------------|------------------------------------|
| `GetSetResult($false)` | Calls `Set()` and then `Get()`     | The state that the system reports  |
| `GetSetResult($true)`  | Calls `Get()` and never `Modify()` | The state that the set would leave |

The adapters don't call these methods yet, so let's call one from PowerShell.
Mallory is back on the list, and the instance asks for a purge:

```powershell
using module ServerDemo

$list = Join-Path -Path ([System.IO.Path]::GetTempPath()) -ChildPath 'ServerDemo/server-room.txt'
Set-Content -Path $list -Value 'alice', 'bob', 'mallory'

$instance = [AccessList] @{
    Name    = 'server-room'
    Members = 'alice', 'bob', 'carol'
    _purge  = $true
}

$result = [AccessList]::Set($instance, $true)

$result.Item1.Members
$result.Item2
```

```text
alice
bob
carol
Members
```

The first three lines are the predicted members, the last is the property
that would change. Note the file still contains alice, bob and mallory.

![You won't change anything with this preview][img-what-if]

The prediction follows the same rules as a real set. Leave out `_purge` and
the predicted members are alice, bob, mallory and carol. Set `_exist` to
`$false` and the predicted state only contains the key, with `_exist` as
`$false`.

A couple of other things you should know:

- You can (and should) keep an instance method called `Set()`. It's called by
  PSDSC and the existing adapters.
- If your `Set()` changes the state in ways the base class wouldn't know about
  (for instance, assigning a date), you'll need to override
  `GetPredictedState()` and include those changes in the returned state.
- Don't write a method called `WhatIf`. The `WebEndpoint` in my last post had
  one. The adapter reports that a resource supports what-if when it finds a
  method with that name, but it never calls it.

## Messages: observing what your resource is doing

`dsc --trace-level` controls how verbose DSC is. You contribute to this using
the commands you're already familiar with, though two of them never make it.
The PowerShell adapters turn off verbose and debug messages, so calls to
`Write-Verbose` and `Write-Debug` don't make it through.

To get these messages, add this line to your module file, just after the
`using module` statement:

```powershell
[ResourceBase]::EnableDscLogging($ExecutionContext.SessionState)
```

`dsc` sets the `DSC_TRACE_LEVEL` environment variable for every process it
spawns. The method checks that value and turns on verbose messages for
`debug`, and verbose and debug messages for `trace`. It only changes the
module that calls it, and that includes the functions outside of the class.
Without that environment variable, nothing changes. You still see what you
always saw when you use PSDSC or call the resource directly.

![Widen your perspective][img-messages]

Here's the trace level at which each command shows up:

| Command in the resource               | Trace level              | Exit code |
|---------------------------------------|--------------------------|-----------|
| `Write-Debug`                         | `TRACE`                  | 0         |
| `Write-Verbose`                       | `DEBUG`                  | 0         |
| `Write-Information`, `Write-Host`     | `INFO`                   | 0         |
| `Write-Warning`                       | `WARN`, shown by default | 0         |
| `Write-Error -ErrorAction 'Continue'` | `ERROR`                  | 0         |
| `Write-Error`, `throw`                | `ERROR`                  | 2         |

The base class also writes its own messages this way. Test the configuration
with carol and the purge while mallory is still a member:

```powershell
dsc --trace-level debug config test --file access.dsc.config.yaml
```

You should now see the following messages between the engine's output (I left
out the timestamps):

```text
DEBUG Getting the current state for resource 'AccessList' using the key property '{"Name":"server-room"}'. (RB0001)
DEBUG Reading the access list 'C:\Users\you\AppData\Local\Temp\ServerDemo\server-room.txt'.
DEBUG The current state is not the desired state. (RB0004)
 INFO The property 'Members' of resource 'AccessList' is not in the desired state. (RB0017)
```

The second line is the output of `GetCurrentState()`'s `Write-Verbose`. The
other three come from the base class. The last message tells you the name of
the property that doesn't match. Because it's an information message, you only
need to run `--trace-level info` to see it.

> [!WARNING]
> Do not log secrets in messages. `dsc` shows messages to anyone who can view
> its output or logs. A `PSCredential` only prints its type name, but a secret
> in a `[System.String]` property prints out just as it is. That's why the
> base class only logs the name of a changed property, not its value, when
> `dsc` runs the resource.

## What to do in different versions of DSC

Not everything I just described works in the version of DSC you're using now.
The base class is all set up, but two commands need adapter support:

| What your users do                 | Possible in 3.4.0-preview.6                    | Needs                                            |
|------------------------------------|------------------------------------------------|--------------------------------------------------|
| `_exist: false` in a configuration | Yes, if you implement `SetHandlesExist()`      | Nothing                                          |
| `_purge: true` in a configuration  | Yes                                            | Nothing                                          |
| `dsc --trace-level debug`          | Yes                                            | Nothing                                          |
| `dsc resource delete`              | Fails with `does not support delete operation` | First release containing [pull request 1958][02] |
| `dsc config set --what-if`         | Fails with `does not support what-if`          | Adapters calling the static `Set()` methods      |

In the meantime, the static methods are free. The adapters ignore them, and
PSDSC keeps invoking the instance methods.

## What's coming next

That's not the end of it. This is what is open in the [issue list][06] of
DscResource.Base right now:

### Telling DSC that a restart is needed

In PSDSC, a resource asks for a reboot through `$global:DSCMachineStatus`. DSC
uses the canonical property `_restartRequired` instead, and it can name a
service or a process rather than the whole machine.

Setting the property in `Modify()` isn't enough. The adapter calls `Get()` on
a new instance after a set, and everything `Modify()` stored on the old one is
lost. [Issue 71][07] proposes two methods that remember it for you:

```powershell
$this.RequireSystemRestart('The port change needs a restart.')
$this.RequireServiceRestart('web')
```

The first one also sets the PSDSC status, so one call covers both engines.

### One answer from a test

Remember the note about `differingProperties`? DSC calls `Test()` for the
verdict and then compares the states itself, with stricter rules than
`ResourceBase` has. That's how you get `inDesiredState: true` with a list of
differences next to it. The resource also reads the system twice. With
`--trace-level debug` you can see that for yourself: the message from
`GetCurrentState()` is there two times.

[Issue 73][08] adds `GetTestResult()` for a static `Test()` method, the
counterpart of `GetSetResult()`. It returns the verdict, the current state and
the names of the properties that differ, from a single read. DSC can't use it
yet. That needs the [RFC][09] for class-based resources to settle, and a
[second pull request][10] in the DSC repo.

### Knowing who wrote a message

With `--trace-level debug`, the messages of your resource end up between the
messages of the engine. [Issue 78][11] looks into a prefix with the resource
and the method:

```text
[ExampleService][Get] DEBUG: Getting the current state for resource 'ExampleService' using the key property '{"Name":"Spooler"}'. (RB0001)
```

### `_exist`, `_purge` and the Windows LCM

This one is a warning rather than a feature. In tests on Windows Server 2022,
the Windows Local Configuration Manager refused every class that declares
`_exist`. It stops with `failed to register MOF classes` before it calls
`Test()`, even if your configuration leaves the property out. Calling the
methods yourself or running `dsc config set` doesn't show it.

The cause is the leading underscore in the name, so the same goes for
`_purge`. The [getting started guide][04] now says so for both properties.

If the same class has to work with the LCM and with Microsoft DSC, stay with
`Ensure` for now, and with `Members`, `MembersToInclude` and
`MembersToExclude` instead of `_purge`. `DeleteInstance()` handles `Ensure`
too, so you don't lose the delete operation. [Issue 80][12] has the test
results and a possible way around it.

## Wrap-up

Five pieces went into `ResourceBase`, and each of them has a similar purpose.
You say something about your resource: this thing can be deleted, that list
can be purged, here are my messages. `ResourceBase` translates that into the
behavior DSC expects. `GetCurrentState()` and `Modify()` remain the only
places in your resource where you interact with the system.

Here's the order I'd follow when writing your own resource:

1. Add the logging statement. It's just one line and can't break anything.
1. Implement the static `Set()` and `Delete()` methods, so your resource is
   ready when the adapters start calling them.
1. If you're writing a new resource, use `_exist` together with
   `SetHandlesExist()`. If you're writing a resource that will be invoked by
   the Windows LCM, stick with `Ensure`.
1. Determine if an instance of your resource owns a list that others can add
   to. If so, add `_purge`, unless the Windows LCM has to run the resource.

Everything in this post is explained in the [getting started guide][04]. And
if you encounter a list the base class compares incorrectly, please
[open an issue][06] detailing the class and configuration.

<!-- Link reference definitions -->
[00]: /blog/why-dsc-resource-authors-should-regenerate-their-adapted-resource-manifests/
[01]: https://github.com/dsccommunity/DscResource.Base
[02]: https://github.com/PowerShell/DSC/pull/1958
[03]: https://learn.microsoft.com/powershell/dsc/reference/schemas/resource/properties/purge?view=dsc-3.0
[04]: https://github.com/dsccommunity/DscResource.Base/wiki/Getting-started
[05]: https://github.com/dsccommunity/DscResource.Authoring/blob/main/CHANGELOG.md
[06]: https://github.com/dsccommunity/DscResource.Base/issues
[07]: https://github.com/dsccommunity/DscResource.Base/issues/71
[08]: https://github.com/dsccommunity/DscResource.Base/issues/73
[09]: https://github.com/PowerShell/DSC/pull/1319
[10]: https://github.com/PowerShell/DSC/pull/1802
[11]: https://github.com/dsccommunity/DscResource.Base/issues/78
[12]: https://github.com/dsccommunity/DscResource.Base/issues/80

<!-- Images reference definitions -->
[img-access-list]: /images/resourcebase-access-list.png
[img-exist]: /images/resourcebase-exist.png
[img-purge]: /images/resourcebase-purge-false-true.png
[img-delete]: /images/resourcebase-delete-one-path.png
[img-what-if]: /images/resourcebase-what-if.png
[img-messages]: /images/resourcebase-messages.png
