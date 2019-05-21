<a name='assembly'></a>
# MsSqlFtpServer

A sample implementation using the MS SQL as a file fystem for the Fubar Development Portable FTP server http://fubardevelopment.github.io/FtpServer/


## Contents

- [FtpServerConfigOptions](#T-MsSqlFtpServer-FtpServerConfigOptions 'MsSqlFtpServer.FtpServerConfigOptions')
  - [ImplicitFtps](#P-MsSqlFtpServer-FtpServerConfigOptions-ImplicitFtps 'MsSqlFtpServer.FtpServerConfigOptions.ImplicitFtps')
  - [KeepAnonymousInMemoryFileSystem](#P-MsSqlFtpServer-FtpServerConfigOptions-KeepAnonymousInMemoryFileSystem 'MsSqlFtpServer.FtpServerConfigOptions.KeepAnonymousInMemoryFileSystem')
  - [MembershipProviderType](#P-MsSqlFtpServer-FtpServerConfigOptions-MembershipProviderType 'MsSqlFtpServer.FtpServerConfigOptions.MembershipProviderType')
  - [PassivePortRange](#P-MsSqlFtpServer-FtpServerConfigOptions-PassivePortRange 'MsSqlFtpServer.FtpServerConfigOptions.PassivePortRange')
  - [Port](#P-MsSqlFtpServer-FtpServerConfigOptions-Port 'MsSqlFtpServer.FtpServerConfigOptions.Port')
  - [RefreshToken](#P-MsSqlFtpServer-FtpServerConfigOptions-RefreshToken 'MsSqlFtpServer.FtpServerConfigOptions.RefreshToken')
  - [ServerAddress](#P-MsSqlFtpServer-FtpServerConfigOptions-ServerAddress 'MsSqlFtpServer.FtpServerConfigOptions.ServerAddress')
  - [ServerCertificateFile](#P-MsSqlFtpServer-FtpServerConfigOptions-ServerCertificateFile 'MsSqlFtpServer.FtpServerConfigOptions.ServerCertificateFile')
  - [ServerCertificatePassword](#P-MsSqlFtpServer-FtpServerConfigOptions-ServerCertificatePassword 'MsSqlFtpServer.FtpServerConfigOptions.ServerCertificatePassword')
  - [ShowHelp](#P-MsSqlFtpServer-FtpServerConfigOptions-ShowHelp 'MsSqlFtpServer.FtpServerConfigOptions.ShowHelp')
  - [UseBackgroundUpload](#P-MsSqlFtpServer-FtpServerConfigOptions-UseBackgroundUpload 'MsSqlFtpServer.FtpServerConfigOptions.UseBackgroundUpload')
  - [GetPort()](#M-MsSqlFtpServer-FtpServerConfigOptions-GetPort 'MsSqlFtpServer.FtpServerConfigOptions.GetPort')
  - [Validate()](#M-MsSqlFtpServer-FtpServerConfigOptions-Validate 'MsSqlFtpServer.FtpServerConfigOptions.Validate')
- [MembershipProviderType](#T-MsSqlFtpServer-MembershipProviderType 'MsSqlFtpServer.MembershipProviderType')
  - [Anonymous](#F-MsSqlFtpServer-MembershipProviderType-Anonymous 'MsSqlFtpServer.MembershipProviderType.Anonymous')
  - [Custom](#F-MsSqlFtpServer-MembershipProviderType-Custom 'MsSqlFtpServer.MembershipProviderType.Custom')
- [Program](#T-MsSqlFtpServer-Program 'MsSqlFtpServer.Program')
  - [CreateFtpHostBuilderAndRun(args)](#M-MsSqlFtpServer-Program-CreateFtpHostBuilderAndRun-System-String[]- 'MsSqlFtpServer.Program.CreateFtpHostBuilderAndRun(System.String[])')
  - [CreateServices(options)](#M-MsSqlFtpServer-Program-CreateServices-MsSqlFtpServer-FtpServerConfigOptions- 'MsSqlFtpServer.Program.CreateServices(MsSqlFtpServer.FtpServerConfigOptions)')
  - [Main(args)](#M-MsSqlFtpServer-Program-Main-System-String[]- 'MsSqlFtpServer.Program.Main(System.String[])')
  - [RunAsync(services)](#M-MsSqlFtpServer-Program-RunAsync-Microsoft-Extensions-DependencyInjection-IServiceCollection- 'MsSqlFtpServer.Program.RunAsync(Microsoft.Extensions.DependencyInjection.IServiceCollection)')

<a name='T-MsSqlFtpServer-FtpServerConfigOptions'></a>
## FtpServerConfigOptions `type`

##### Namespace

MsSqlFtpServer

##### Summary

A configuration class to provide settings to the [FtpServer](#T-FubarDev-FtpServer-FtpServer 'FubarDev.FtpServer.FtpServer').

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-ImplicitFtps'></a>
### ImplicitFtps `property`

##### Summary

Gets or sets a value indicating whether the FTP server should use implicit FTPS.

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-KeepAnonymousInMemoryFileSystem'></a>
### KeepAnonymousInMemoryFileSystem `property`

##### Summary

Gets or sets a value indicating whether the in-memory file system should be kept between two connects.

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-MembershipProviderType'></a>
### MembershipProviderType `property`

##### Summary

Gets or sets the membership provider to be used.

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-PassivePortRange'></a>
### PassivePortRange `property`

##### Summary

Gets or sets the passive port range.

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-Port'></a>
### Port `property`

##### Summary

Gets or sets the requested FTP server port.

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-RefreshToken'></a>
### RefreshToken `property`

##### Summary

Gets or sets a value indicating whether the Google Drive access token should be refreshed.

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-ServerAddress'></a>
### ServerAddress `property`

##### Summary

Gets or sets the requested server address.

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-ServerCertificateFile'></a>
### ServerCertificateFile `property`

##### Summary

Gets or sets the path to the server certificate file.

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-ServerCertificatePassword'></a>
### ServerCertificatePassword `property`

##### Summary

Gets or sets the password of the server certificate file.

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-ShowHelp'></a>
### ShowHelp `property`

##### Summary

Gets or sets a value indicating whether the help message should be shown.

<a name='P-MsSqlFtpServer-FtpServerConfigOptions-UseBackgroundUpload'></a>
### UseBackgroundUpload `property`

##### Summary

Gets or sets a value indicating whether background upload should be used.

<a name='M-MsSqlFtpServer-FtpServerConfigOptions-GetPort'></a>
### GetPort() `method`

##### Summary

Gets the requested or the default port.

##### Returns



##### Parameters

This method has no parameters.

<a name='M-MsSqlFtpServer-FtpServerConfigOptions-Validate'></a>
### Validate() `method`

##### Summary

Validates the current configuration.

##### Parameters

This method has no parameters.

<a name='T-MsSqlFtpServer-MembershipProviderType'></a>
## MembershipProviderType `type`

##### Namespace

MsSqlFtpServer

##### Summary

The selected membership provider.

<a name='F-MsSqlFtpServer-MembershipProviderType-Anonymous'></a>
### Anonymous `constants`

##### Summary

Use the membership provider for anonymous users.

<a name='F-MsSqlFtpServer-MembershipProviderType-Custom'></a>
### Custom `constants`

##### Summary

Use the custom (example) membership provider.

<a name='T-MsSqlFtpServer-Program'></a>
## Program `type`

##### Namespace

MsSqlFtpServer

##### Summary

Configures Dependency Injection to use the [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem') and starts a [FtpServerHost](#T-FubarDev-FtpServer-FtpServerHost 'FubarDev.FtpServer.FtpServerHost')

<a name='M-MsSqlFtpServer-Program-CreateFtpHostBuilderAndRun-System-String[]-'></a>
### CreateFtpHostBuilderAndRun(args) `method`

##### Summary

Configures Dependency Injection to start a [FtpServerHost](#T-FubarDev-FtpServer-FtpServerHost 'FubarDev.FtpServer.FtpServerHost') using the [MsSqlFileSystem](#T-FtpServer-MsSqlFileSystem-MsSqlFileSystem 'FtpServer.MsSqlFileSystem.MsSqlFileSystem')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| args | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='M-MsSqlFtpServer-Program-CreateServices-MsSqlFtpServer-FtpServerConfigOptions-'></a>
### CreateServices(options) `method`

##### Summary

Configures default Dependency Injection Services

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| options | [MsSqlFtpServer.FtpServerConfigOptions](#T-MsSqlFtpServer-FtpServerConfigOptions 'MsSqlFtpServer.FtpServerConfigOptions') | [FtpServerConfigOptions](#T-MsSqlFtpServer-FtpServerConfigOptions 'MsSqlFtpServer.FtpServerConfigOptions') options for the [](#N-FtpServer 'FtpServer') |

<a name='M-MsSqlFtpServer-Program-Main-System-String[]-'></a>
### Main(args) `method`

##### Summary

The main entry point.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| args | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='M-MsSqlFtpServer-Program-RunAsync-Microsoft-Extensions-DependencyInjection-IServiceCollection-'></a>
### RunAsync(services) `method`

##### Summary

Builds a Service Provider and starts the [FtpServerHost](#T-FubarDev-FtpServer-FtpServerHost 'FubarDev.FtpServer.FtpServerHost').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| services | [Microsoft.Extensions.DependencyInjection.IServiceCollection](#T-Microsoft-Extensions-DependencyInjection-IServiceCollection 'Microsoft.Extensions.DependencyInjection.IServiceCollection') | The collection of services to provide for Dependency Injection. |
