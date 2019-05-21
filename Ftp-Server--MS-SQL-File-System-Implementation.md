<a name='assembly'></a>
# FtpServer.MsSqlFileSystem

A Microsoft SQL File System for use with Fubar Development's Portable FTP Server. 

See sample project here:


<a name='assembly'></a>
# FtpServer.MsSqlFileSystem

## Contents

- [MsSqlDirectoryEntry](#T-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry')
  - [#ctor(fileSystem,dirInfo)](#M-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-#ctor-FtpServer-MsSqlFileSystem-MsSqlFileSystem,Sql-IO-SqlDirectoryInfo- 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.#ctor(FtpServer.MsSqlFileSystem.MsSqlFileSystem,Sql.IO.SqlDirectoryInfo)')
  - [CreatedTime](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-CreatedTime 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.CreatedTime')
  - [FileSystem](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-FileSystem 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.FileSystem')
  - [Group](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-Group 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.Group')
  - [Info](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-Info 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.Info')
  - [IsDeletable](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-IsDeletable 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.IsDeletable')
  - [IsRoot](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-IsRoot 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.IsRoot')
  - [LastWriteTime](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-LastWriteTime 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.LastWriteTime')
  - [Name](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-Name 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.Name')
  - [NumberOfLinks](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-NumberOfLinks 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.NumberOfLinks')
  - [Owner](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-Owner 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.Owner')
  - [Permissions](#P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-Permissions 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry.Permissions')
- [MsSqlFileEntry](#T-FtpServer-MsSqlFileSystem-MsSqlFileEntry 'FtpServer.MsSqlFileSystem.MsSqlFileEntry')
  - [#ctor(fileSystem,info)](#M-FtpServer-MsSqlFileSystem-MsSqlFileEntry-#ctor-FtpServer-MsSqlFileSystem-MsSqlFileSystem,Sql-IO-SqlFileInfo- 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.#ctor(FtpServer.MsSqlFileSystem.MsSqlFileSystem,Sql.IO.SqlFileInfo)')
  - [CreatedTime](#P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-CreatedTime 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.CreatedTime')
  - [FileSystem](#P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-FileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.FileSystem')
  - [Group](#P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Group 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.Group')
  - [Info](#P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Info 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.Info')
  - [LastWriteTime](#P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-LastWriteTime 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.LastWriteTime')
  - [Name](#P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Name 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.Name')
  - [NumberOfLinks](#P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-NumberOfLinks 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.NumberOfLinks')
  - [Owner](#P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Owner 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.Owner')
  - [Permissions](#P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Permissions 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.Permissions')
  - [Size](#P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Size 'FtpServer.MsSqlFileSystem.MsSqlFileEntry.Size')
- [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem')
  - [#ctor(rootPath,allowNonEmptyDirectoryDelete)](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-#ctor-System-String,System-Boolean- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.#ctor(System.String,System.Boolean)')
  - [#ctor(rootPath,allowNonEmptyDirectoryDelete,streamBufferSize)](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-#ctor-System-String,System-Boolean,System-Int32- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.#ctor(System.String,System.Boolean,System.Int32)')
  - [DefaultStreamBufferSize](#F-FtpServer-MsSqlFileSystem-MsSqlFileSystem-DefaultStreamBufferSize 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.DefaultStreamBufferSize')
  - [FileSystemEntryComparer](#P-FtpServer-MsSqlFileSystem-MsSqlFileSystem-FileSystemEntryComparer 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.FileSystemEntryComparer')
  - [Root](#P-FtpServer-MsSqlFileSystem-MsSqlFileSystem-Root 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.Root')
  - [SupportsAppend](#P-FtpServer-MsSqlFileSystem-MsSqlFileSystem-SupportsAppend 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.SupportsAppend')
  - [SupportsNonEmptyDirectoryDelete](#P-FtpServer-MsSqlFileSystem-MsSqlFileSystem-SupportsNonEmptyDirectoryDelete 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.SupportsNonEmptyDirectoryDelete')
  - [AppendAsync()](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-AppendAsync-FubarDev-FtpServer-FileSystem-IUnixFileEntry,System-Nullable{System-Int64},System-IO-Stream,System-Threading-CancellationToken- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.AppendAsync(FubarDev.FtpServer.FileSystem.IUnixFileEntry,System.Nullable{System.Int64},System.IO.Stream,System.Threading.CancellationToken)')
  - [CreateAsync()](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-CreateAsync-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,System-String,System-IO-Stream,System-Threading-CancellationToken- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.CreateAsync(FubarDev.FtpServer.FileSystem.IUnixDirectoryEntry,System.String,System.IO.Stream,System.Threading.CancellationToken)')
  - [CreateDirectoryAsync()](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-CreateDirectoryAsync-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,System-String,System-Threading-CancellationToken- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.CreateDirectoryAsync(FubarDev.FtpServer.FileSystem.IUnixDirectoryEntry,System.String,System.Threading.CancellationToken)')
  - [Dispose()](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-Dispose 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.Dispose')
  - [GetEntriesAsync()](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-GetEntriesAsync-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,System-Threading-CancellationToken- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.GetEntriesAsync(FubarDev.FtpServer.FileSystem.IUnixDirectoryEntry,System.Threading.CancellationToken)')
  - [GetEntryByNameAsync()](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-GetEntryByNameAsync-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,System-String,System-Threading-CancellationToken- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.GetEntryByNameAsync(FubarDev.FtpServer.FileSystem.IUnixDirectoryEntry,System.String,System.Threading.CancellationToken)')
  - [MoveAsync()](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-MoveAsync-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,FubarDev-FtpServer-FileSystem-IUnixFileSystemEntry,FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,System-String,System-Threading-CancellationToken- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.MoveAsync(FubarDev.FtpServer.FileSystem.IUnixDirectoryEntry,FubarDev.FtpServer.FileSystem.IUnixFileSystemEntry,FubarDev.FtpServer.FileSystem.IUnixDirectoryEntry,System.String,System.Threading.CancellationToken)')
  - [OpenReadAsync()](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-OpenReadAsync-FubarDev-FtpServer-FileSystem-IUnixFileEntry,System-Int64,System-Threading-CancellationToken- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.OpenReadAsync(FubarDev.FtpServer.FileSystem.IUnixFileEntry,System.Int64,System.Threading.CancellationToken)')
  - [ReplaceAsync()](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-ReplaceAsync-FubarDev-FtpServer-FileSystem-IUnixFileEntry,System-IO-Stream,System-Threading-CancellationToken- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.ReplaceAsync(FubarDev.FtpServer.FileSystem.IUnixFileEntry,System.IO.Stream,System.Threading.CancellationToken)')
  - [SetMacTimeAsync(entry,modify,access,create,cancellationToken)](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-SetMacTimeAsync-FubarDev-FtpServer-FileSystem-IUnixFileSystemEntry,System-Nullable{System-DateTimeOffset},System-Nullable{System-DateTimeOffset},System-Nullable{System-DateTimeOffset},System-Threading-CancellationToken- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.SetMacTimeAsync(FubarDev.FtpServer.FileSystem.IUnixFileSystemEntry,System.Nullable{System.DateTimeOffset},System.Nullable{System.DateTimeOffset},System.Nullable{System.DateTimeOffset},System.Threading.CancellationToken)')
  - [UnlinkAsync()](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-UnlinkAsync-FubarDev-FtpServer-FileSystem-IUnixFileSystemEntry,System-Threading-CancellationToken- 'FtpServer.MsSqlFileSystem.MsSqlFileSystem.UnlinkAsync(FubarDev.FtpServer.FileSystem.IUnixFileSystemEntry,System.Threading.CancellationToken)')
- [MsSqlFileSystemOptions](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions 'FtpServer.MsSqlFileSystem.MsSqlFileSystemOptions')
  - [AllowNonEmptyDirectoryDelete](#P-FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions-AllowNonEmptyDirectoryDelete 'FtpServer.MsSqlFileSystem.MsSqlFileSystemOptions.AllowNonEmptyDirectoryDelete')
  - [RootPath](#P-FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions-RootPath 'FtpServer.MsSqlFileSystem.MsSqlFileSystemOptions.RootPath')
  - [StreamBufferSize](#P-FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions-StreamBufferSize 'FtpServer.MsSqlFileSystem.MsSqlFileSystemOptions.StreamBufferSize')
  - [UseUserIdAsSubFolder](#P-FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions-UseUserIdAsSubFolder 'FtpServer.MsSqlFileSystem.MsSqlFileSystemOptions.UseUserIdAsSubFolder')
- [MsSqlFileSystemProvider](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystemProvider 'FtpServer.MsSqlFileSystem.MsSqlFileSystemProvider')
  - [#ctor(options)](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystemProvider-#ctor-Microsoft-Extensions-Options-IOptions{FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions}- 'FtpServer.MsSqlFileSystem.MsSqlFileSystemProvider.#ctor(Microsoft.Extensions.Options.IOptions{FtpServer.MsSqlFileSystem.MsSqlFileSystemOptions})')
  - [Create(userId,isAnonymous)](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystemProvider-Create-System-String,System-Boolean- 'FtpServer.MsSqlFileSystem.MsSqlFileSystemProvider.Create(System.String,System.Boolean)')
  - [Create(accountInformation)](#M-FtpServer-MsSqlFileSystem-MsSqlFileSystemProvider-Create-FubarDev-FtpServer-IAccountInformation- 'FtpServer.MsSqlFileSystem.MsSqlFileSystemProvider.Create(FubarDev.FtpServer.IAccountInformation)')
- [MsSqlFtpServerBuilderExtensions](#T-FtpServer-MsSqlFileSystem-MsSqlFtpServerBuilderExtensions 'FtpServer.MsSqlFileSystem.MsSqlFtpServerBuilderExtensions')
  - [UseMsSqlFileSystem(builder)](#M-FtpServer-MsSqlFileSystem-MsSqlFtpServerBuilderExtensions-UseMsSqlFileSystem-FubarDev-FtpServer-IFtpServerBuilder- 'FtpServer.MsSqlFileSystem.MsSqlFtpServerBuilderExtensions.UseMsSqlFileSystem(FubarDev.FtpServer.IFtpServerBuilder)')

<a name='T-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry'></a>
## MsSqlDirectoryEntry `type`

##### Namespace

FtpServer.MsSqlFileSystem

##### Summary

A [IUnixDirectoryEntry](#T-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry 'FubarDev.FtpServer.FileSystem.IUnixDirectoryEntry') implementation for [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') functionality.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-#ctor-FtpServer-MsSqlFileSystem-MsSqlFileSystem,Sql-IO-SqlDirectoryInfo-'></a>
### #ctor(fileSystem,dirInfo) `constructor`

##### Summary

Initializes a new instance of the [MsSqlDirectoryEntry](#T-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry 'FtpServer.MsSqlFileSystem.MsSqlDirectoryEntry') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileSystem | [FtpServer.MsSqlFileSystem.MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') | The file system this entry belongs to. |
| dirInfo | [Sql.IO.SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') | The [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') to extract the information from. |

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-CreatedTime'></a>
### CreatedTime `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-FileSystem'></a>
### FileSystem `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-Group'></a>
### Group `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-Info'></a>
### Info `property`

##### Summary

Gets the underlying [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo').

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-IsDeletable'></a>
### IsDeletable `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-IsRoot'></a>
### IsRoot `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-LastWriteTime'></a>
### LastWriteTime `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-Name'></a>
### Name `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-NumberOfLinks'></a>
### NumberOfLinks `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-Owner'></a>
### Owner `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlDirectoryEntry-Permissions'></a>
### Permissions `property`

##### Summary

*Inherit from parent.*

<a name='T-FtpServer-MsSqlFileSystem-MsSqlFileEntry'></a>
## MsSqlFileEntry `type`

##### Namespace

FtpServer.MsSqlFileSystem

##### Summary

A [IUnixFileEntry](#T-FubarDev-FtpServer-FileSystem-IUnixFileEntry 'FubarDev.FtpServer.FileSystem.IUnixFileEntry') implementation for [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') functionality.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileEntry-#ctor-FtpServer-MsSqlFileSystem-MsSqlFileSystem,Sql-IO-SqlFileInfo-'></a>
### #ctor(fileSystem,info) `constructor`

##### Summary

Initializes a new instance of the [MsSqlFileEntry](#T-FtpServer-MsSqlFileSystem-MsSqlFileEntry 'FtpServer.MsSqlFileSystem.MsSqlFileEntry') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileSystem | [FtpServer.MsSqlFileSystem.MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') | The [MsSqlFileEntry](#T-FtpServer-MsSqlFileSystem-MsSqlFileEntry 'FtpServer.MsSqlFileSystem.MsSqlFileEntry') this entry belongs to. |
| info | [Sql.IO.SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') | The [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') to extract the information from. |

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-CreatedTime'></a>
### CreatedTime `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-FileSystem'></a>
### FileSystem `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Group'></a>
### Group `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Info'></a>
### Info `property`

##### Summary

Gets the underlying [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo').

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-LastWriteTime'></a>
### LastWriteTime `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Name'></a>
### Name `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-NumberOfLinks'></a>
### NumberOfLinks `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Owner'></a>
### Owner `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Permissions'></a>
### Permissions `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileEntry-Size'></a>
### Size `property`

##### Summary

*Inherit from parent.*

<a name='T-FtpServer-MsSqlFileSystem-MsSqlFileSystem'></a>
## MsSqlFileSystem `type`

##### Namespace

FtpServer.MsSqlFileSystem

##### Summary

A [IUnixFileSystem](#T-FubarDev-FtpServer-FileSystem-IUnixFileSystem 'FubarDev.FtpServer.FileSystem.IUnixFileSystem') implementation that uses the
MS SQL FileTables and FileStreams to provide file system functionality.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-#ctor-System-String,System-Boolean-'></a>
### #ctor(rootPath,allowNonEmptyDirectoryDelete) `constructor`

##### Summary

Initializes a new instance of the [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| rootPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to use as root. |
| allowNonEmptyDirectoryDelete | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Defines whether the deletion of non-empty directories is allowed. |

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-#ctor-System-String,System-Boolean,System-Int32-'></a>
### #ctor(rootPath,allowNonEmptyDirectoryDelete,streamBufferSize) `constructor`

##### Summary

Initializes a new instance of the [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| rootPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to use as root. |
| allowNonEmptyDirectoryDelete | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Defines whether the deletion of non-empty directories is allowed. |
| streamBufferSize | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Buffer size to be used in async IO methods. |

<a name='F-FtpServer-MsSqlFileSystem-MsSqlFileSystem-DefaultStreamBufferSize'></a>
### DefaultStreamBufferSize `constants`

##### Summary

The default buffer size for copying from one stream to another.

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileSystem-FileSystemEntryComparer'></a>
### FileSystemEntryComparer `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileSystem-Root'></a>
### Root `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileSystem-SupportsAppend'></a>
### SupportsAppend `property`

##### Summary

*Inherit from parent.*

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileSystem-SupportsNonEmptyDirectoryDelete'></a>
### SupportsNonEmptyDirectoryDelete `property`

##### Summary

*Inherit from parent.*

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-AppendAsync-FubarDev-FtpServer-FileSystem-IUnixFileEntry,System-Nullable{System-Int64},System-IO-Stream,System-Threading-CancellationToken-'></a>
### AppendAsync() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-CreateAsync-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,System-String,System-IO-Stream,System-Threading-CancellationToken-'></a>
### CreateAsync() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-CreateDirectoryAsync-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,System-String,System-Threading-CancellationToken-'></a>
### CreateDirectoryAsync() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-Dispose'></a>
### Dispose() `method`

##### Summary

Disposes the current instance of the [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem').

##### Parameters

This method has no parameters.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-GetEntriesAsync-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,System-Threading-CancellationToken-'></a>
### GetEntriesAsync() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-GetEntryByNameAsync-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,System-String,System-Threading-CancellationToken-'></a>
### GetEntryByNameAsync() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-MoveAsync-FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,FubarDev-FtpServer-FileSystem-IUnixFileSystemEntry,FubarDev-FtpServer-FileSystem-IUnixDirectoryEntry,System-String,System-Threading-CancellationToken-'></a>
### MoveAsync() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-OpenReadAsync-FubarDev-FtpServer-FileSystem-IUnixFileEntry,System-Int64,System-Threading-CancellationToken-'></a>
### OpenReadAsync() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-ReplaceAsync-FubarDev-FtpServer-FileSystem-IUnixFileEntry,System-IO-Stream,System-Threading-CancellationToken-'></a>
### ReplaceAsync() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-SetMacTimeAsync-FubarDev-FtpServer-FileSystem-IUnixFileSystemEntry,System-Nullable{System-DateTimeOffset},System-Nullable{System-DateTimeOffset},System-Nullable{System-DateTimeOffset},System-Threading-CancellationToken-'></a>
### SetMacTimeAsync(entry,modify,access,create,cancellationToken) `method`

##### Summary

Sets the modify/access/create timestamp of a file system item.

##### Returns

The modified [IUnixFileSystemEntry](#T-FubarDev-FtpServer-FileSystem-IUnixFileSystemEntry 'FubarDev.FtpServer.FileSystem.IUnixFileSystemEntry').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [FubarDev.FtpServer.FileSystem.IUnixFileSystemEntry](#T-FubarDev-FtpServer-FileSystem-IUnixFileSystemEntry 'FubarDev.FtpServer.FileSystem.IUnixFileSystemEntry') | The [IUnixFileSystemEntry](#T-FubarDev-FtpServer-FileSystem-IUnixFileSystemEntry 'FubarDev.FtpServer.FileSystem.IUnixFileSystemEntry') to change the timestamp for. |
| modify | [System.Nullable{System.DateTimeOffset}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.DateTimeOffset}') | The modification timestamp. |
| access | [System.Nullable{System.DateTimeOffset}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.DateTimeOffset}') | The access timestamp. |
| create | [System.Nullable{System.DateTimeOffset}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.DateTimeOffset}') | The creation timestamp. |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The cancellation token. |

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystem-UnlinkAsync-FubarDev-FtpServer-FileSystem-IUnixFileSystemEntry,System-Threading-CancellationToken-'></a>
### UnlinkAsync() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='T-FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions'></a>
## MsSqlFileSystemOptions `type`

##### Namespace

FtpServer.MsSqlFileSystem

##### Summary

Options for [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') based file system access.

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions-AllowNonEmptyDirectoryDelete'></a>
### AllowNonEmptyDirectoryDelete `property`

##### Summary

Gets or sets a value indicating whether deletion of non-empty directories is allowed.

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions-RootPath'></a>
### RootPath `property`

##### Summary

Gets or sets the root path for all users.

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions-StreamBufferSize'></a>
### StreamBufferSize `property`

##### Summary

Gets or sets the buffer size to be used in async IO methods.

<a name='P-FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions-UseUserIdAsSubFolder'></a>
### UseUserIdAsSubFolder `property`

##### Summary

Gets or sets a value indicating whether the user ID should be used as sub directory.

<a name='T-FtpServer-MsSqlFileSystem-MsSqlFileSystemProvider'></a>
## MsSqlFileSystemProvider `type`

##### Namespace

FtpServer.MsSqlFileSystem

##### Summary

A [IFileSystemClassFactory](#T-FubarDev-FtpServer-FileSystem-IFileSystemClassFactory 'FubarDev.FtpServer.FileSystem.IFileSystemClassFactory') factory implementation 
to [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') functionality for file system access.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystemProvider-#ctor-Microsoft-Extensions-Options-IOptions{FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions}-'></a>
### #ctor(options) `constructor`

##### Summary

Initializes a new instance of the [MsSqlFileSystemProvider](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystemProvider 'FtpServer.MsSqlFileSystem.MsSqlFileSystemProvider') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| options | [Microsoft.Extensions.Options.IOptions{FtpServer.MsSqlFileSystem.MsSqlFileSystemOptions}](#T-Microsoft-Extensions-Options-IOptions{FtpServer-MsSqlFileSystem-MsSqlFileSystemOptions} 'Microsoft.Extensions.Options.IOptions{FtpServer.MsSqlFileSystem.MsSqlFileSystemOptions}') | The file system options. |

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystemProvider-Create-System-String,System-Boolean-'></a>
### Create(userId,isAnonymous) `method`

##### Summary

Returns a new [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') instance implementation of the [IUnixFileSystem](#T-FubarDev-FtpServer-FileSystem-IUnixFileSystem 'FubarDev.FtpServer.FileSystem.IUnixFileSystem').

##### Returns

Returns a new [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| userId | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The userId of the current user. |
| isAnonymous | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | A flag indicating if the login is anonymous. |

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFileSystemProvider-Create-FubarDev-FtpServer-IAccountInformation-'></a>
### Create(accountInformation) `method`

##### Summary

Returns a new [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') instance implementation of the [IUnixFileSystem](#T-FubarDev-FtpServer-FileSystem-IUnixFileSystem 'FubarDev.FtpServer.FileSystem.IUnixFileSystem').

##### Returns

Returns a new [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') instance.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| accountInformation | [FubarDev.FtpServer.IAccountInformation](#T-FubarDev-FtpServer-IAccountInformation 'FubarDev.FtpServer.IAccountInformation') | The IAccountInformation of the current user. |

<a name='T-FtpServer-MsSqlFileSystem-MsSqlFtpServerBuilderExtensions'></a>
## MsSqlFtpServerBuilderExtensions `type`

##### Namespace

FtpServer.MsSqlFileSystem

##### Summary

Extension methods for [IFtpServerBuilder](#T-FubarDev-FtpServer-IFtpServerBuilder 'FubarDev.FtpServer.IFtpServerBuilder') using to configure the [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') using Dependency Injection.

<a name='M-FtpServer-MsSqlFileSystem-MsSqlFtpServerBuilderExtensions-UseMsSqlFileSystem-FubarDev-FtpServer-IFtpServerBuilder-'></a>
### UseMsSqlFileSystem(builder) `method`

##### Summary

Registers a [MsSqlFileSystemProvider](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystemProvider 'FtpServer.MsSqlFileSystem.MsSqlFileSystemProvider') implementation of the [IFileSystemClassFactory](#T-FubarDev-FtpServer-FileSystem-IFileSystemClassFactory 'FubarDev.FtpServer.FileSystem.IFileSystemClassFactory') to provide a [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') API.

##### Returns

the server builder used to configure the FTP server.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| builder | [FubarDev.FtpServer.IFtpServerBuilder](#T-FubarDev-FtpServer-IFtpServerBuilder 'FubarDev.FtpServer.IFtpServerBuilder') | The server builder used to configure the FTP server. |

