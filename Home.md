<a name='assembly'></a>
# Sql.IO

## Contents

- [FileTableQueryProvider](#T-Sql-IO-FileTableQueryProvider 'Sql.IO.FileTableQueryProvider')
  - [ChildDirectoriesQuery(table_Name)](#M-Sql-IO-FileTableQueryProvider-ChildDirectoriesQuery-System-String- 'Sql.IO.FileTableQueryProvider.ChildDirectoriesQuery(System.String)')
- [IFileTableQueryProvider](#T-Sql-IO-IFileTableQueryProvider 'Sql.IO.IFileTableQueryProvider')
  - [ChildDirectoriesQuery(table_Name)](#M-Sql-IO-IFileTableQueryProvider-ChildDirectoriesQuery-System-String- 'Sql.IO.IFileTableQueryProvider.ChildDirectoriesQuery(System.String)')
- [Resources](#T-Sql-IO-Properties-Resources 'Sql.IO.Properties.Resources')
  - [Culture](#P-Sql-IO-Properties-Resources-Culture 'Sql.IO.Properties.Resources.Culture')
  - [GetChildDirectoriesQueryFormat](#P-Sql-IO-Properties-Resources-GetChildDirectoriesQueryFormat 'Sql.IO.Properties.Resources.GetChildDirectoriesQueryFormat')
  - [ResourceManager](#P-Sql-IO-Properties-Resources-ResourceManager 'Sql.IO.Properties.Resources.ResourceManager')
- [SqlContext](#T-Sql-IO-SqlContext 'Sql.IO.SqlContext')
  - [#ctor(connectionStringProvider)](#M-Sql-IO-SqlContext-#ctor-Sql-IO-IConnectionStringProvider- 'Sql.IO.SqlContext.#ctor(Sql.IO.IConnectionStringProvider)')
  - [Current](#F-Sql-IO-SqlContext-Current 'Sql.IO.SqlContext.Current')
  - [queryProvider](#F-Sql-IO-SqlContext-queryProvider 'Sql.IO.SqlContext.queryProvider')
  - [ConnectionString](#P-Sql-IO-SqlContext-ConnectionString 'Sql.IO.SqlContext.ConnectionString')
  - [GetChildDirectories(table_Name,param)](#M-Sql-IO-SqlContext-GetChildDirectories-System-String,System-Object- 'Sql.IO.SqlContext.GetChildDirectories(System.String,System.Object)')
  - [GetConnectionStringProviderForPath(path)](#M-Sql-IO-SqlContext-GetConnectionStringProviderForPath-System-String- 'Sql.IO.SqlContext.GetConnectionStringProviderForPath(System.String)')
  - [GetConnectionStringProviderForPath(pahtInfo)](#M-Sql-IO-SqlContext-GetConnectionStringProviderForPath-Sql-IO-SqlPathInfo- 'Sql.IO.SqlContext.GetConnectionStringProviderForPath(Sql.IO.SqlPathInfo)')
  - [GetRequiredService\`\`1()](#M-Sql-IO-SqlContext-GetRequiredService``1 'Sql.IO.SqlContext.GetRequiredService``1')
  - [Get\`\`1(sql,param)](#M-Sql-IO-SqlContext-Get``1-System-String,System-Object- 'Sql.IO.SqlContext.Get``1(System.String,System.Object)')
- [SqlDirectory](#T-Sql-IO-SqlDirectory 'Sql.IO.SqlDirectory')
  - [Create(path)](#M-Sql-IO-SqlDirectory-Create-System-String- 'Sql.IO.SqlDirectory.Create(System.String)')
  - [Delete(path)](#M-Sql-IO-SqlDirectory-Delete-System-String- 'Sql.IO.SqlDirectory.Delete(System.String)')
  - [Delete(path,recursive)](#M-Sql-IO-SqlDirectory-Delete-System-String,System-Boolean- 'Sql.IO.SqlDirectory.Delete(System.String,System.Boolean)')
  - [EnumerateDirectories(path)](#M-Sql-IO-SqlDirectory-EnumerateDirectories-System-String- 'Sql.IO.SqlDirectory.EnumerateDirectories(System.String)')
  - [EnumerateFileSystemInfo(path)](#M-Sql-IO-SqlDirectory-EnumerateFileSystemInfo-System-String- 'Sql.IO.SqlDirectory.EnumerateFileSystemInfo(System.String)')
  - [EnumerateFiles(path)](#M-Sql-IO-SqlDirectory-EnumerateFiles-System-String- 'Sql.IO.SqlDirectory.EnumerateFiles(System.String)')
  - [Exists(path)](#M-Sql-IO-SqlDirectory-Exists-System-String- 'Sql.IO.SqlDirectory.Exists(System.String)')
  - [GetParent(path)](#M-Sql-IO-SqlDirectory-GetParent-System-String- 'Sql.IO.SqlDirectory.GetParent(System.String)')
  - [Move(srcPath,destinationPath)](#M-Sql-IO-SqlDirectory-Move-System-String,System-String- 'Sql.IO.SqlDirectory.Move(System.String,System.String)')
- [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo')
  - [#ctor(entry,connectionStringProvider,fileTable)](#M-Sql-IO-SqlDirectoryInfo-#ctor-Sql-IO-SqlFileSystemEntry,Sql-IO-IConnectionStringProvider,Sql-IO-SqlFileTable- 'Sql.IO.SqlDirectoryInfo.#ctor(Sql.IO.SqlFileSystemEntry,Sql.IO.IConnectionStringProvider,Sql.IO.SqlFileTable)')
  - [#ctor(fullPath)](#M-Sql-IO-SqlDirectoryInfo-#ctor-System-String- 'Sql.IO.SqlDirectoryInfo.#ctor(System.String)')
  - [Cached_File_Size](#P-Sql-IO-SqlDirectoryInfo-Cached_File_Size 'Sql.IO.SqlDirectoryInfo.Cached_File_Size')
  - [File_Type](#P-Sql-IO-SqlDirectoryInfo-File_Type 'Sql.IO.SqlDirectoryInfo.File_Type')
  - [Is_Directory](#P-Sql-IO-SqlDirectoryInfo-Is_Directory 'Sql.IO.SqlDirectoryInfo.Is_Directory')
  - [Name](#P-Sql-IO-SqlDirectoryInfo-Name 'Sql.IO.SqlDirectoryInfo.Name')
  - [Create()](#M-Sql-IO-SqlDirectoryInfo-Create 'Sql.IO.SqlDirectoryInfo.Create')
  - [GetDirectories()](#M-Sql-IO-SqlDirectoryInfo-GetDirectories 'Sql.IO.SqlDirectoryInfo.GetDirectories')
  - [GetFiles()](#M-Sql-IO-SqlDirectoryInfo-GetFiles 'Sql.IO.SqlDirectoryInfo.GetFiles')
  - [MoveTo(destinationPath)](#M-Sql-IO-SqlDirectoryInfo-MoveTo-System-String- 'Sql.IO.SqlDirectoryInfo.MoveTo(System.String)')
- [SqlFile](#T-Sql-IO-SqlFile 'Sql.IO.SqlFile')
  - [WindowsEncoding](#F-Sql-IO-SqlFile-WindowsEncoding 'Sql.IO.SqlFile.WindowsEncoding')
  - [Create(path)](#M-Sql-IO-SqlFile-Create-System-String- 'Sql.IO.SqlFile.Create(System.String)')
  - [Move(sourcePath,destinationPath)](#M-Sql-IO-SqlFile-Move-System-String,System-String- 'Sql.IO.SqlFile.Move(System.String,System.String)')
  - [ReadAllBytes(sqlFileInfo)](#M-Sql-IO-SqlFile-ReadAllBytes-Sql-IO-SqlFileTable,System-Guid- 'Sql.IO.SqlFile.ReadAllBytes(Sql.IO.SqlFileTable,System.Guid)')
  - [ReadAllBytes(sqlFileInfo)](#M-Sql-IO-SqlFile-ReadAllBytes-Sql-IO-SqlFileInfo- 'Sql.IO.SqlFile.ReadAllBytes(Sql.IO.SqlFileInfo)')
  - [ReadAllBytes(sqlFileInfo)](#M-Sql-IO-SqlFile-ReadAllBytes-Sql-IO-SqlFileTable,System-Guid,System-Text-Encoding- 'Sql.IO.SqlFile.ReadAllBytes(Sql.IO.SqlFileTable,System.Guid,System.Text.Encoding)')
  - [ReadAllBytes(sqlFileInfo,encoding)](#M-Sql-IO-SqlFile-ReadAllBytes-Sql-IO-SqlFileInfo,System-Text-Encoding- 'Sql.IO.SqlFile.ReadAllBytes(Sql.IO.SqlFileInfo,System.Text.Encoding)')
  - [ReadAllLines(sqlFileInfo)](#M-Sql-IO-SqlFile-ReadAllLines-Sql-IO-SqlFileTable,System-Guid- 'Sql.IO.SqlFile.ReadAllLines(Sql.IO.SqlFileTable,System.Guid)')
  - [ReadAllLines(sqlFileInfo)](#M-Sql-IO-SqlFile-ReadAllLines-Sql-IO-SqlFileInfo- 'Sql.IO.SqlFile.ReadAllLines(Sql.IO.SqlFileInfo)')
  - [ReadAllText(sqlFileInfo)](#M-Sql-IO-SqlFile-ReadAllText-Sql-IO-SqlFileTable,System-Guid- 'Sql.IO.SqlFile.ReadAllText(Sql.IO.SqlFileTable,System.Guid)')
  - [ReadAllText(sqlFileInfo)](#M-Sql-IO-SqlFile-ReadAllText-Sql-IO-SqlFileInfo- 'Sql.IO.SqlFile.ReadAllText(Sql.IO.SqlFileInfo)')
  - [WriteAllBytes(sqlFileInfo,value)](#M-Sql-IO-SqlFile-WriteAllBytes-Sql-IO-SqlFileTable,System-Guid,System-Byte[]- 'Sql.IO.SqlFile.WriteAllBytes(Sql.IO.SqlFileTable,System.Guid,System.Byte[])')
  - [WriteAllBytes(sqlFileInfo,value)](#M-Sql-IO-SqlFile-WriteAllBytes-Sql-IO-SqlFileInfo,System-Byte[]- 'Sql.IO.SqlFile.WriteAllBytes(Sql.IO.SqlFileInfo,System.Byte[])')
  - [WriteAllBytes(sqlFileInfo,value)](#M-Sql-IO-SqlFile-WriteAllBytes-Sql-IO-SqlFileTable,System-Guid,System-Byte[],System-Text-Encoding- 'Sql.IO.SqlFile.WriteAllBytes(Sql.IO.SqlFileTable,System.Guid,System.Byte[],System.Text.Encoding)')
  - [WriteAllBytes(sqlFileInfo,value)](#M-Sql-IO-SqlFile-WriteAllBytes-Sql-IO-SqlFileInfo,System-Byte[],System-Text-Encoding- 'Sql.IO.SqlFile.WriteAllBytes(Sql.IO.SqlFileInfo,System.Byte[],System.Text.Encoding)')
  - [WriteAllLines(sqlFileInfo,value)](#M-Sql-IO-SqlFile-WriteAllLines-Sql-IO-SqlFileTable,System-Guid,System-String[]- 'Sql.IO.SqlFile.WriteAllLines(Sql.IO.SqlFileTable,System.Guid,System.String[])')
  - [WriteAllLines(sqlFileInfo,value)](#M-Sql-IO-SqlFile-WriteAllLines-Sql-IO-SqlFileInfo,System-String[]- 'Sql.IO.SqlFile.WriteAllLines(Sql.IO.SqlFileInfo,System.String[])')
  - [WriteAllText(sqlFileInfo,value)](#M-Sql-IO-SqlFile-WriteAllText-Sql-IO-SqlFileTable,System-Guid,System-String- 'Sql.IO.SqlFile.WriteAllText(Sql.IO.SqlFileTable,System.Guid,System.String)')
  - [WriteAllText(sqlFileInfo,value)](#M-Sql-IO-SqlFile-WriteAllText-Sql-IO-SqlFileInfo,System-String- 'Sql.IO.SqlFile.WriteAllText(Sql.IO.SqlFileInfo,System.String)')
- [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')
  - [#ctor(entry,connectionStringProvider,fileTable)](#M-Sql-IO-SqlFileInfo-#ctor-Sql-IO-SqlFileSystemEntry,Sql-IO-IConnectionStringProvider,Sql-IO-SqlFileTable- 'Sql.IO.SqlFileInfo.#ctor(Sql.IO.SqlFileSystemEntry,Sql.IO.IConnectionStringProvider,Sql.IO.SqlFileTable)')
  - [#ctor(fullPath)](#M-Sql-IO-SqlFileInfo-#ctor-System-String- 'Sql.IO.SqlFileInfo.#ctor(System.String)')
  - [Is_Directory](#P-Sql-IO-SqlFileInfo-Is_Directory 'Sql.IO.SqlFileInfo.Is_Directory')
  - [Create()](#M-Sql-IO-SqlFileInfo-Create 'Sql.IO.SqlFileInfo.Create')
  - [File_Stream()](#M-Sql-IO-SqlFileInfo-File_Stream 'Sql.IO.SqlFileInfo.File_Stream')
  - [MoveTo(destinationPath)](#M-Sql-IO-SqlFileInfo-MoveTo-System-String- 'Sql.IO.SqlFileInfo.MoveTo(System.String)')
  - [OpenNew()](#M-Sql-IO-SqlFileInfo-OpenNew 'Sql.IO.SqlFileInfo.OpenNew')
- [SqlFileStream](#T-Sql-IO-SqlFileStream 'Sql.IO.SqlFileStream')
  - [Close()](#M-Sql-IO-SqlFileStream-Close 'Sql.IO.SqlFileStream.Close')
  - [update()](#M-Sql-IO-SqlFileStream-update 'Sql.IO.SqlFileStream.update')
- [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry')
  - [Cached_File_Size](#P-Sql-IO-SqlFileSystemEntry-Cached_File_Size 'Sql.IO.SqlFileSystemEntry.Cached_File_Size')
  - [File_Type](#P-Sql-IO-SqlFileSystemEntry-File_Type 'Sql.IO.SqlFileSystemEntry.File_Type')
  - [FullName](#P-Sql-IO-SqlFileSystemEntry-FullName 'Sql.IO.SqlFileSystemEntry.FullName')
  - [Is_Archive](#P-Sql-IO-SqlFileSystemEntry-Is_Archive 'Sql.IO.SqlFileSystemEntry.Is_Archive')
  - [Is_Directory](#P-Sql-IO-SqlFileSystemEntry-Is_Directory 'Sql.IO.SqlFileSystemEntry.Is_Directory')
  - [Is_Hidden](#P-Sql-IO-SqlFileSystemEntry-Is_Hidden 'Sql.IO.SqlFileSystemEntry.Is_Hidden')
  - [Is_Offline](#P-Sql-IO-SqlFileSystemEntry-Is_Offline 'Sql.IO.SqlFileSystemEntry.Is_Offline')
  - [Is_Readonly](#P-Sql-IO-SqlFileSystemEntry-Is_Readonly 'Sql.IO.SqlFileSystemEntry.Is_Readonly')
  - [Is_System](#P-Sql-IO-SqlFileSystemEntry-Is_System 'Sql.IO.SqlFileSystemEntry.Is_System')
  - [Is_Temporary](#P-Sql-IO-SqlFileSystemEntry-Is_Temporary 'Sql.IO.SqlFileSystemEntry.Is_Temporary')
  - [Last_Access_Time](#P-Sql-IO-SqlFileSystemEntry-Last_Access_Time 'Sql.IO.SqlFileSystemEntry.Last_Access_Time')
  - [Last_Write_Time](#P-Sql-IO-SqlFileSystemEntry-Last_Write_Time 'Sql.IO.SqlFileSystemEntry.Last_Write_Time')
  - [Name](#P-Sql-IO-SqlFileSystemEntry-Name 'Sql.IO.SqlFileSystemEntry.Name')
  - [Path_Locator](#P-Sql-IO-SqlFileSystemEntry-Path_Locator 'Sql.IO.SqlFileSystemEntry.Path_Locator')
  - [Stream_Id](#P-Sql-IO-SqlFileSystemEntry-Stream_Id 'Sql.IO.SqlFileSystemEntry.Stream_Id')
- [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo')
  - [#ctor(entry,connectionStringProvider,fileTable)](#M-Sql-IO-SqlFileSystemInfo-#ctor-Sql-IO-SqlFileSystemEntry,Sql-IO-IConnectionStringProvider,Sql-IO-SqlFileTable- 'Sql.IO.SqlFileSystemInfo.#ctor(Sql.IO.SqlFileSystemEntry,Sql.IO.IConnectionStringProvider,Sql.IO.SqlFileTable)')
  - [#ctor(fullPath)](#M-Sql-IO-SqlFileSystemInfo-#ctor-System-String- 'Sql.IO.SqlFileSystemInfo.#ctor(System.String)')
  - [Cached_File_Size](#P-Sql-IO-SqlFileSystemInfo-Cached_File_Size 'Sql.IO.SqlFileSystemInfo.Cached_File_Size')
  - [Directory](#P-Sql-IO-SqlFileSystemInfo-Directory 'Sql.IO.SqlFileSystemInfo.Directory')
  - [Exists](#P-Sql-IO-SqlFileSystemInfo-Exists 'Sql.IO.SqlFileSystemInfo.Exists')
  - [File_Type](#P-Sql-IO-SqlFileSystemInfo-File_Type 'Sql.IO.SqlFileSystemInfo.File_Type')
  - [FullName](#P-Sql-IO-SqlFileSystemInfo-FullName 'Sql.IO.SqlFileSystemInfo.FullName')
  - [Is_Archive](#P-Sql-IO-SqlFileSystemInfo-Is_Archive 'Sql.IO.SqlFileSystemInfo.Is_Archive')
  - [Is_Directory](#P-Sql-IO-SqlFileSystemInfo-Is_Directory 'Sql.IO.SqlFileSystemInfo.Is_Directory')
  - [Is_Hidden](#P-Sql-IO-SqlFileSystemInfo-Is_Hidden 'Sql.IO.SqlFileSystemInfo.Is_Hidden')
  - [Is_Offline](#P-Sql-IO-SqlFileSystemInfo-Is_Offline 'Sql.IO.SqlFileSystemInfo.Is_Offline')
  - [Is_Readonly](#P-Sql-IO-SqlFileSystemInfo-Is_Readonly 'Sql.IO.SqlFileSystemInfo.Is_Readonly')
  - [Is_System](#P-Sql-IO-SqlFileSystemInfo-Is_System 'Sql.IO.SqlFileSystemInfo.Is_System')
  - [Is_Temporary](#P-Sql-IO-SqlFileSystemInfo-Is_Temporary 'Sql.IO.SqlFileSystemInfo.Is_Temporary')
  - [Last_Access_Time](#P-Sql-IO-SqlFileSystemInfo-Last_Access_Time 'Sql.IO.SqlFileSystemInfo.Last_Access_Time')
  - [Last_Write_Time](#P-Sql-IO-SqlFileSystemInfo-Last_Write_Time 'Sql.IO.SqlFileSystemInfo.Last_Write_Time')
  - [Name](#P-Sql-IO-SqlFileSystemInfo-Name 'Sql.IO.SqlFileSystemInfo.Name')
  - [Path_Locator](#P-Sql-IO-SqlFileSystemInfo-Path_Locator 'Sql.IO.SqlFileSystemInfo.Path_Locator')
  - [Stream_Id](#P-Sql-IO-SqlFileSystemInfo-Stream_Id 'Sql.IO.SqlFileSystemInfo.Stream_Id')
  - [Delete()](#M-Sql-IO-SqlFileSystemInfo-Delete 'Sql.IO.SqlFileSystemInfo.Delete')
  - [Delete()](#M-Sql-IO-SqlFileSystemInfo-Delete-System-Boolean- 'Sql.IO.SqlFileSystemInfo.Delete(System.Boolean)')
  - [UpdateMeta(dbEntry)](#M-Sql-IO-SqlFileSystemInfo-UpdateMeta-Sql-IO-SqlFileSystemEntry- 'Sql.IO.SqlFileSystemInfo.UpdateMeta(Sql.IO.SqlFileSystemEntry)')
- [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable')
  - [#ctor(connectionStringProvider,objectId,enabled,directoryName,tableName)](#M-Sql-IO-SqlFileTable-#ctor-Sql-IO-IConnectionStringProvider,System-Int64,System-Boolean,System-String,System-String- 'Sql.IO.SqlFileTable.#ctor(Sql.IO.IConnectionStringProvider,System.Int64,System.Boolean,System.String,System.String)')
  - [Directory_Name](#P-Sql-IO-SqlFileTable-Directory_Name 'Sql.IO.SqlFileTable.Directory_Name')
  - [Is_Enabled](#P-Sql-IO-SqlFileTable-Is_Enabled 'Sql.IO.SqlFileTable.Is_Enabled')
  - [Object_Id](#P-Sql-IO-SqlFileTable-Object_Id 'Sql.IO.SqlFileTable.Object_Id')
  - [Table_Name](#P-Sql-IO-SqlFileTable-Table_Name 'Sql.IO.SqlFileTable.Table_Name')
  - [connectionStringProvider](#P-Sql-IO-SqlFileTable-connectionStringProvider 'Sql.IO.SqlFileTable.connectionStringProvider')
  - [GetAllEntries()](#M-Sql-IO-SqlFileTable-GetAllEntries 'Sql.IO.SqlFileTable.GetAllEntries')
  - [GetDirectories()](#M-Sql-IO-SqlFileTable-GetDirectories 'Sql.IO.SqlFileTable.GetDirectories')
  - [GetDirectory(stream_Id)](#M-Sql-IO-SqlFileTable-GetDirectory-System-Guid- 'Sql.IO.SqlFileTable.GetDirectory(System.Guid)')
  - [GetEntry(path)](#M-Sql-IO-SqlFileTable-GetEntry-System-String- 'Sql.IO.SqlFileTable.GetEntry(System.String)')
  - [GetFile(stream_Id)](#M-Sql-IO-SqlFileTable-GetFile-System-Guid- 'Sql.IO.SqlFileTable.GetFile(System.Guid)')
  - [GetFiles()](#M-Sql-IO-SqlFileTable-GetFiles 'Sql.IO.SqlFileTable.GetFiles')
  - [GetSqlFileTable(connectionStringProvider,directoryName)](#M-Sql-IO-SqlFileTable-GetSqlFileTable-Sql-IO-IConnectionStringProvider,System-String- 'Sql.IO.SqlFileTable.GetSqlFileTable(Sql.IO.IConnectionStringProvider,System.String)')
  - [GetSqlFileTables(connectionStringProvider)](#M-Sql-IO-SqlFileTable-GetSqlFileTables-Sql-IO-IConnectionStringProvider- 'Sql.IO.SqlFileTable.GetSqlFileTables(Sql.IO.IConnectionStringProvider)')
- [SqlFileTableInfo](#T-Sql-IO-SqlFileTableInfo 'Sql.IO.SqlFileTableInfo')
  - [directory_name](#P-Sql-IO-SqlFileTableInfo-directory_name 'Sql.IO.SqlFileTableInfo.directory_name')
  - [is_enabled](#P-Sql-IO-SqlFileTableInfo-is_enabled 'Sql.IO.SqlFileTableInfo.is_enabled')
  - [object_id](#P-Sql-IO-SqlFileTableInfo-object_id 'Sql.IO.SqlFileTableInfo.object_id')
  - [table_name](#P-Sql-IO-SqlFileTableInfo-table_name 'Sql.IO.SqlFileTableInfo.table_name')
- [SqlLocator](#T-Sql-IO-SqlLocator 'Sql.IO.SqlLocator')
  - [ToSqlLocator(guid)](#M-Sql-IO-SqlLocator-ToSqlLocator-System-Guid- 'Sql.IO.SqlLocator.ToSqlLocator(System.Guid)')
- [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId')
  - [#ctor(locatorId)](#M-Sql-IO-SqlLocatorId-#ctor-System-String- 'Sql.IO.SqlLocatorId.#ctor(System.String)')
  - [#ctor(first,middle,last)](#M-Sql-IO-SqlLocatorId-#ctor-System-Int64,System-Int64,System-Int64- 'Sql.IO.SqlLocatorId.#ctor(System.Int64,System.Int64,System.Int64)')
  - [longBuffer](#F-Sql-IO-SqlLocatorId-longBuffer 'Sql.IO.SqlLocatorId.longBuffer')
  - [longFromGuidBytes](#F-Sql-IO-SqlLocatorId-longFromGuidBytes 'Sql.IO.SqlLocatorId.longFromGuidBytes')
  - [LongValues](#P-Sql-IO-SqlLocatorId-LongValues 'Sql.IO.SqlLocatorId.LongValues')
  - [m_value](#P-Sql-IO-SqlLocatorId-m_value 'Sql.IO.SqlLocatorId.m_value')
  - [NewId()](#M-Sql-IO-SqlLocatorId-NewId 'Sql.IO.SqlLocatorId.NewId')
  - [Parse(guid)](#M-Sql-IO-SqlLocatorId-Parse-System-Guid- 'Sql.IO.SqlLocatorId.Parse(System.Guid)')
  - [ParseGuids(locatorPath)](#M-Sql-IO-SqlLocatorId-ParseGuids-System-String- 'Sql.IO.SqlLocatorId.ParseGuids(System.String)')
  - [ToGuid()](#M-Sql-IO-SqlLocatorId-ToGuid 'Sql.IO.SqlLocatorId.ToGuid')
  - [ToString()](#M-Sql-IO-SqlLocatorId-ToString 'Sql.IO.SqlLocatorId.ToString')
  - [longToGuidByteSlice(guidBytes,longValue,start,count)](#M-Sql-IO-SqlLocatorId-longToGuidByteSlice-System-Byte[],System-Int64,System-Int32,System-Int32- 'Sql.IO.SqlLocatorId.longToGuidByteSlice(System.Byte[],System.Int64,System.Int32,System.Int32)')
- [SqlPath](#T-Sql-IO-SqlPath 'Sql.IO.SqlPath')
  - [GetFileStreamDirectory(path)](#M-Sql-IO-SqlPath-GetFileStreamDirectory-System-String- 'Sql.IO.SqlPath.GetFileStreamDirectory(System.String)')
  - [GetFileSystemInfo(path)](#M-Sql-IO-SqlPath-GetFileSystemInfo-System-String- 'Sql.IO.SqlPath.GetFileSystemInfo(System.String)')
  - [GetFileTableDirectory(path)](#M-Sql-IO-SqlPath-GetFileTableDirectory-System-String- 'Sql.IO.SqlPath.GetFileTableDirectory(System.String)')
  - [GetFileTableRelativePath(path)](#M-Sql-IO-SqlPath-GetFileTableRelativePath-System-String- 'Sql.IO.SqlPath.GetFileTableRelativePath(System.String)')
  - [GetRootPath(path)](#M-Sql-IO-SqlPath-GetRootPath-System-String- 'Sql.IO.SqlPath.GetRootPath(System.String)')
  - [GetUncRoot(path)](#M-Sql-IO-SqlPath-GetUncRoot-System-String- 'Sql.IO.SqlPath.GetUncRoot(System.String)')
  - [IsPathRooted(path)](#M-Sql-IO-SqlPath-IsPathRooted-System-String- 'Sql.IO.SqlPath.IsPathRooted(System.String)')
- [SqlPathInfo](#T-Sql-IO-SqlPathInfo 'Sql.IO.SqlPathInfo')
  - [FileStreamDirectory](#P-Sql-IO-SqlPathInfo-FileStreamDirectory 'Sql.IO.SqlPathInfo.FileStreamDirectory')
  - [FileTableDirectory](#P-Sql-IO-SqlPathInfo-FileTableDirectory 'Sql.IO.SqlPathInfo.FileTableDirectory')
  - [InstanceName](#P-Sql-IO-SqlPathInfo-InstanceName 'Sql.IO.SqlPathInfo.InstanceName')
  - [OriginalPath](#P-Sql-IO-SqlPathInfo-OriginalPath 'Sql.IO.SqlPathInfo.OriginalPath')
  - [RelativePath](#P-Sql-IO-SqlPathInfo-RelativePath 'Sql.IO.SqlPathInfo.RelativePath')
  - [ServerName](#P-Sql-IO-SqlPathInfo-ServerName 'Sql.IO.SqlPathInfo.ServerName')
  - [UncRoot](#P-Sql-IO-SqlPathInfo-UncRoot 'Sql.IO.SqlPathInfo.UncRoot')
  - [Parse()](#M-Sql-IO-SqlPathInfo-Parse-System-String- 'Sql.IO.SqlPathInfo.Parse(System.String)')
- [StreamWrapper](#T-Sql-IO-StreamWrapper 'Sql.IO.StreamWrapper')
- [StringConnectionProvider](#T-Sql-IO-StringConnectionProvider 'Sql.IO.StringConnectionProvider')
  - [#ctor(connectionString)](#M-Sql-IO-StringConnectionProvider-#ctor-System-String- 'Sql.IO.StringConnectionProvider.#ctor(System.String)')
  - [ConnectionString](#P-Sql-IO-StringConnectionProvider-ConnectionString 'Sql.IO.StringConnectionProvider.ConnectionString')

<a name='T-Sql-IO-FileTableQueryProvider'></a>
## FileTableQueryProvider `type`

##### Namespace

Sql.IO

##### Summary

A concret implementation of the [IFileTableQueryProvider](#T-Sql-IO-IFileTableQueryProvider 'Sql.IO.IFileTableQueryProvider') used to generate Sql required for retrieving [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') objects from a [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable').

<a name='M-Sql-IO-FileTableQueryProvider-ChildDirectoriesQuery-System-String-'></a>
### ChildDirectoriesQuery(table_Name) `method`

##### Summary

SQl needed to execute retrieve directorsy the specified [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| table_Name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='T-Sql-IO-IFileTableQueryProvider'></a>
## IFileTableQueryProvider `type`

##### Namespace

Sql.IO

##### Summary

A SQL generator for retrieving [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') objects from a [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable').

<a name='M-Sql-IO-IFileTableQueryProvider-ChildDirectoriesQuery-System-String-'></a>
### ChildDirectoriesQuery(table_Name) `method`

##### Summary

SQl needed to execute retrieve directorsy the specified [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| table_Name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='T-Sql-IO-Properties-Resources'></a>
## Resources `type`

##### Namespace

Sql.IO.Properties

##### Summary

A strongly-typed resource class, for looking up localized strings, etc.

<a name='P-Sql-IO-Properties-Resources-Culture'></a>
### Culture `property`

##### Summary

Overrides the current thread's CurrentUICulture property for all
  resource lookups using this strongly typed resource class.

<a name='P-Sql-IO-Properties-Resources-GetChildDirectoriesQueryFormat'></a>
### GetChildDirectoriesQueryFormat `property`

##### Summary

Looks up a localized string similar to SELECT     
{0}
FROM 
	[{1}]
WHERE [is_directory]  =1 and [parent_path_locator].ToString()={2}
.

<a name='P-Sql-IO-Properties-Resources-ResourceManager'></a>
### ResourceManager `property`

##### Summary

Returns the cached ResourceManager instance used by this class.

<a name='T-Sql-IO-SqlContext'></a>
## SqlContext `type`

##### Namespace

Sql.IO

##### Summary

Represents a database context for connecting to the Sql Datbase where the [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') are located

<a name='M-Sql-IO-SqlContext-#ctor-Sql-IO-IConnectionStringProvider-'></a>
### #ctor(connectionStringProvider) `constructor`

##### Summary

Initalizes a new instance of the [SqlContext](#T-Sql-IO-SqlContext 'Sql.IO.SqlContext') using the conection string supplied
by the [IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| connectionStringProvider | [Sql.IO.IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') |  |

<a name='F-Sql-IO-SqlContext-Current'></a>
### Current `constants`

##### Summary

An instance of the current [SqlConnection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Data.SqlClient.SqlConnection 'System.Data.SqlClient.SqlConnection')

<a name='F-Sql-IO-SqlContext-queryProvider'></a>
### queryProvider `constants`

##### Summary

A TSQL provider used to format and generate TSQL DDL for database operations.

<a name='P-Sql-IO-SqlContext-ConnectionString'></a>
### ConnectionString `property`

##### Summary

The connection string for the [SqlContext](#T-Sql-IO-SqlContext 'Sql.IO.SqlContext') instance;

<a name='M-Sql-IO-SqlContext-GetChildDirectories-System-String,System-Object-'></a>
### GetChildDirectories(table_Name,param) `method`

##### Summary

Returns a list of [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') in the spe

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| table_Name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| param | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') |  |

<a name='M-Sql-IO-SqlContext-GetConnectionStringProviderForPath-System-String-'></a>
### GetConnectionStringProviderForPath(path) `method`

##### Summary

Returns the [IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') used to connext to the datbase containing the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') for the specified path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing [SqlPathInfo](#T-Sql-IO-SqlPathInfo 'Sql.IO.SqlPathInfo') to lookup the [IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') for. |

<a name='M-Sql-IO-SqlContext-GetConnectionStringProviderForPath-Sql-IO-SqlPathInfo-'></a>
### GetConnectionStringProviderForPath(pahtInfo) `method`

##### Summary

Returns the [IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') used to connect to the datbase containing the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') for the specified path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pahtInfo | [Sql.IO.SqlPathInfo](#T-Sql-IO-SqlPathInfo 'Sql.IO.SqlPathInfo') | The [SqlPathInfo](#T-Sql-IO-SqlPathInfo 'Sql.IO.SqlPathInfo') to lookup the [IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') for. |

<a name='M-Sql-IO-SqlContext-GetRequiredService``1'></a>
### GetRequiredService\`\`1() `method`

##### Summary

Development stub for Dependency Injection until an IOC container is chosen.

##### Returns



##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Sql-IO-SqlContext-Get``1-System-String,System-Object-'></a>
### Get\`\`1(sql,param) `method`

##### Summary

Executes a query returning the data typed as `T`.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sql | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The SQL to execute for the query. |
| param | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The parameters to pass, if any. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the results to return. |

<a name='T-Sql-IO-SqlDirectory'></a>
## SqlDirectory `type`

##### Namespace

Sql.IO

##### Summary

Helper extensions to extend commonly used [Directory](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Directory 'System.IO.Directory') methods so they can be used with a [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo').

<a name='M-Sql-IO-SqlDirectory-Create-System-String-'></a>
### Create(path) `method`

##### Summary

Creates a new directory at the specified path and returns a [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') for the directory.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Sql-IO-SqlDirectory-Delete-System-String-'></a>
### Delete(path) `method`

##### Summary

Deletes the directory at the specified path. If the directory is not empty an exception is thrown. 
To delete a directory and all of its contents use the [Delete](#M-Sql-IO-SqlDirectory-Delete-System-String,System-Boolean- 'Sql.IO.SqlDirectory.Delete(System.String,System.Boolean)') overload.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to delete. |

<a name='M-Sql-IO-SqlDirectory-Delete-System-String,System-Boolean-'></a>
### Delete(path,recursive) `method`

##### Summary

Deletes the directory at the specified path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to delete. |
| recursive | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If set to false and the directory is not empty an exception is thrown. 
If set to true the directory and all content in the direcrtory and all of its subdirectories are deleted. |

<a name='M-Sql-IO-SqlDirectory-EnumerateDirectories-System-String-'></a>
### EnumerateDirectories(path) `method`

##### Summary

Returns a list of [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') located in the specified path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to enumerate. |

<a name='M-Sql-IO-SqlDirectory-EnumerateFileSystemInfo-System-String-'></a>
### EnumerateFileSystemInfo(path) `method`

##### Summary

Returns a list of [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') located in the specified path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to enumerate. |

<a name='M-Sql-IO-SqlDirectory-EnumerateFiles-System-String-'></a>
### EnumerateFiles(path) `method`

##### Summary

Returns a list of [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') located in the specified path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to enumerate. |

<a name='M-Sql-IO-SqlDirectory-Exists-System-String-'></a>
### Exists(path) `method`

##### Summary

Returns true if a directory exists at the specified path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to check. |

<a name='M-Sql-IO-SqlDirectory-GetParent-System-String-'></a>
### GetParent(path) `method`

##### Summary

Returns the parent of the directory at the specified path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to return the parent for. |

<a name='M-Sql-IO-SqlDirectory-Move-System-String,System-String-'></a>
### Move(srcPath,destinationPath) `method`

##### Summary

Moves a file or a directory and its contents to a new location.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| srcPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to the file or directory to be moved. |
| destinationPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to move the content at the source to. 
If the source if a file then destinationPath must also be a file name. 
If the source is a directory then destinationPath must also be a directory. |

<a name='T-Sql-IO-SqlDirectoryInfo'></a>
## SqlDirectoryInfo `type`

##### Namespace

Sql.IO

##### Summary

Provides [DirectoryInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.DirectoryInfo 'System.IO.DirectoryInfo') and [FileSystemInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileSystemInfo 'System.IO.FileSystemInfo') style functionality
for a [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') entry in the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable').

<a name='M-Sql-IO-SqlDirectoryInfo-#ctor-Sql-IO-SqlFileSystemEntry,Sql-IO-IConnectionStringProvider,Sql-IO-SqlFileTable-'></a>
### #ctor(entry,connectionStringProvider,fileTable) `constructor`

##### Summary

Initialize a new [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') based on the metadata in the specified [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [Sql.IO.SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') | The metadata for the [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo'). |
| connectionStringProvider | [Sql.IO.IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') | A connection string provider for accessing the underlying [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') for perform IO operations. |
| fileTable | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') | The [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') for the [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo'). |

<a name='M-Sql-IO-SqlDirectoryInfo-#ctor-System-String-'></a>
### #ctor(fullPath) `constructor`

##### Summary

Initializes a new [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') based on the specified path.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fullPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the directory. |

<a name='P-Sql-IO-SqlDirectoryInfo-Cached_File_Size'></a>
### Cached_File_Size `property`

##### Summary

Cached_File_Size is not implemented for a [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo'). Throws a [NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException')

<a name='P-Sql-IO-SqlDirectoryInfo-File_Type'></a>
### File_Type `property`

##### Summary

File Type is not implemented for a [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo'). Throws a [NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException')

<a name='P-Sql-IO-SqlDirectoryInfo-Is_Directory'></a>
### Is_Directory `property`

##### Summary

A flag indicating the underlying [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') is a directory.

<a name='P-Sql-IO-SqlDirectoryInfo-Name'></a>
### Name `property`

##### Summary

The name of the [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo').

<a name='M-Sql-IO-SqlDirectoryInfo-Create'></a>
### Create() `method`

##### Summary

Creates a new directory.

##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlDirectoryInfo-GetDirectories'></a>
### GetDirectories() `method`

##### Summary

Gets a list of sub directories that exist in the current directory.

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlDirectoryInfo-GetFiles'></a>
### GetFiles() `method`

##### Summary

Gets a list of files that exist in the current directory.

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlDirectoryInfo-MoveTo-System-String-'></a>
### MoveTo(destinationPath) `method`

##### Summary

Moves the directory and all of its content to the destination path

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| destinationPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='T-Sql-IO-SqlFile'></a>
## SqlFile `type`

##### Namespace

Sql.IO

##### Summary

Helper extensions to extend commonly used [File](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.File 'System.IO.File') methods to a [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream

<a name='F-Sql-IO-SqlFile-WindowsEncoding'></a>
### WindowsEncoding `constants`

##### Summary

The default Windows-1252 Code Page

<a name='M-Sql-IO-SqlFile-Create-System-String-'></a>
### Create(path) `method`

##### Summary

Creates a new empty file at the specified locatoin and returns the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') for the file.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Sql-IO-SqlFile-Move-System-String,System-String-'></a>
### Move(sourcePath,destinationPath) `method`

##### Summary

Moves a file from the specified source path to the specified destination path

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sourcePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| destinationPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Sql-IO-SqlFile-ReadAllBytes-Sql-IO-SqlFileTable,System-Guid-'></a>
### ReadAllBytes(sqlFileInfo) `method`

##### Summary

Reads the contents of the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream as a byte array using Windows-1252 [Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') |  |

<a name='M-Sql-IO-SqlFile-ReadAllBytes-Sql-IO-SqlFileInfo-'></a>
### ReadAllBytes(sqlFileInfo) `method`

##### Summary

Reads the contents of the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream as a byte array using Windows-1252 [Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') |  |

<a name='M-Sql-IO-SqlFile-ReadAllBytes-Sql-IO-SqlFileTable,System-Guid,System-Text-Encoding-'></a>
### ReadAllBytes(sqlFileInfo) `method`

##### Summary

Reads the contents of the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream as a byte array using Windows-1252 [Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') |  |

<a name='M-Sql-IO-SqlFile-ReadAllBytes-Sql-IO-SqlFileInfo,System-Text-Encoding-'></a>
### ReadAllBytes(sqlFileInfo,encoding) `method`

##### Summary

Reads the contents of the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream as a byte array using the specified [Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') |  |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') |  |

<a name='M-Sql-IO-SqlFile-ReadAllLines-Sql-IO-SqlFileTable,System-Guid-'></a>
### ReadAllLines(sqlFileInfo) `method`

##### Summary

Reads the contents of the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') as string array.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') |  |

<a name='M-Sql-IO-SqlFile-ReadAllLines-Sql-IO-SqlFileInfo-'></a>
### ReadAllLines(sqlFileInfo) `method`

##### Summary

Reads the contents of the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') as string array.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') |  |

<a name='M-Sql-IO-SqlFile-ReadAllText-Sql-IO-SqlFileTable,System-Guid-'></a>
### ReadAllText(sqlFileInfo) `method`

##### Summary

Reads the contents of the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream as string.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') |  |

<a name='M-Sql-IO-SqlFile-ReadAllText-Sql-IO-SqlFileInfo-'></a>
### ReadAllText(sqlFileInfo) `method`

##### Summary

Reads the contents of the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream as string.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') |  |

<a name='M-Sql-IO-SqlFile-WriteAllBytes-Sql-IO-SqlFileTable,System-Guid,System-Byte[]-'></a>
### WriteAllBytes(sqlFileInfo,value) `method`

##### Summary

Writes the specified byte array to the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream using Windows-1252 [Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding'). 
If the file exists, it's content is overwritten.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') |  |
| value | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='M-Sql-IO-SqlFile-WriteAllBytes-Sql-IO-SqlFileInfo,System-Byte[]-'></a>
### WriteAllBytes(sqlFileInfo,value) `method`

##### Summary

Writes the specified byte array to the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream using Windows-1252 [Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding'). 
If the file exists, it's content is overwritten.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') |  |
| value | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') |  |

<a name='M-Sql-IO-SqlFile-WriteAllBytes-Sql-IO-SqlFileTable,System-Guid,System-Byte[],System-Text-Encoding-'></a>
### WriteAllBytes(sqlFileInfo,value) `method`

##### Summary

Writes the specified byte array to the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream using the specified [Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding'). 
If the file exists, it's content is overwritten.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') |  |
| value | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='M-Sql-IO-SqlFile-WriteAllBytes-Sql-IO-SqlFileInfo,System-Byte[],System-Text-Encoding-'></a>
### WriteAllBytes(sqlFileInfo,value) `method`

##### Summary

Writes the specified byte array to the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream using the specified [Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding'). 
If the file exists, it's content is overwritten.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') |  |
| value | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') |  |

<a name='M-Sql-IO-SqlFile-WriteAllLines-Sql-IO-SqlFileTable,System-Guid,System-String[]-'></a>
### WriteAllLines(sqlFileInfo,value) `method`

##### Summary

Writes the specified string array to the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream. 
If the file exists, it's content is overwritten.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') |  |
| value | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='M-Sql-IO-SqlFile-WriteAllLines-Sql-IO-SqlFileInfo,System-String[]-'></a>
### WriteAllLines(sqlFileInfo,value) `method`

##### Summary

Writes the specified string array to the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream. 
If the file exists, it's content is overwritten.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') |  |
| value | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='M-Sql-IO-SqlFile-WriteAllText-Sql-IO-SqlFileTable,System-Guid,System-String-'></a>
### WriteAllText(sqlFileInfo,value) `method`

##### Summary

Writes the specified string to the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream. 
If the file exists, it's content is overwritten.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') |  |
| value | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='M-Sql-IO-SqlFile-WriteAllText-Sql-IO-SqlFileInfo,System-String-'></a>
### WriteAllText(sqlFileInfo,value) `method`

##### Summary

Writes the specified string to the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo')'s underlying stream. 
If the file exists, it's content is overwritten.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sqlFileInfo | [Sql.IO.SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') |  |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='T-Sql-IO-SqlFileInfo'></a>
## SqlFileInfo `type`

##### Namespace

Sql.IO

##### Summary

Provides [FileInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileInfo 'System.IO.FileInfo') and [FileSystemInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileSystemInfo 'System.IO.FileSystemInfo') style functionality
for a file in the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable').

<a name='M-Sql-IO-SqlFileInfo-#ctor-Sql-IO-SqlFileSystemEntry,Sql-IO-IConnectionStringProvider,Sql-IO-SqlFileTable-'></a>
### #ctor(entry,connectionStringProvider,fileTable) `constructor`

##### Summary

Initialize a new [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') based on the metadata in the specified [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [Sql.IO.SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') | The metadata for the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo'). |
| connectionStringProvider | [Sql.IO.IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') | A connection string provider for accessing the underlying [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') for perform IO operations. |
| fileTable | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') | The [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') for the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo'). |

<a name='M-Sql-IO-SqlFileInfo-#ctor-System-String-'></a>
### #ctor(fullPath) `constructor`

##### Summary

Initializes a [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') based on the specified path.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fullPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file. |

<a name='P-Sql-IO-SqlFileInfo-Is_Directory'></a>
### Is_Directory `property`

##### Summary

Flag to indicate the underlying [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') is a file and not a directory.

<a name='M-Sql-IO-SqlFileInfo-Create'></a>
### Create() `method`

##### Summary

Creates a new file and returns a references to a stream for performing IO operations on the underlying file content.

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlFileInfo-File_Stream'></a>
### File_Stream() `method`

##### Summary

The [SqlFileStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Data.SqlTypes.SqlFileStream 'System.Data.SqlTypes.SqlFileStream') of the actual file content, This value is null for directories or empty for files with no content.

##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlFileInfo-MoveTo-System-String-'></a>
### MoveTo(destinationPath) `method`

##### Summary

Moves the file to the specified destination path

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| destinationPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Sql-IO-SqlFileInfo-OpenNew'></a>
### OpenNew() `method`

##### Summary

Opens overwrites and existing file and return a new stream for performing IO operations on the underlying file content.

##### Returns



##### Parameters

This method has no parameters.

<a name='T-Sql-IO-SqlFileStream'></a>
## SqlFileStream `type`

##### Namespace

Sql.IO

##### Summary

A [StreamWrapper](#T-Sql-IO-StreamWrapper 'Sql.IO.StreamWrapper') to provide functionality to work with a Sql FileStream as if it were a regular [FileStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileStream 'System.IO.FileStream').

<a name='M-Sql-IO-SqlFileStream-Close'></a>
### Close() `method`

##### Summary

Closes the underlying file stream after updating the File's content in the database if has been modified.

##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlFileStream-update'></a>
### update() `method`

##### Summary

Updates the file content in database with the content of the underlying stream.

##### Parameters

This method has no parameters.

<a name='T-Sql-IO-SqlFileSystemEntry'></a>
## SqlFileSystemEntry `type`

##### Namespace

Sql.IO

##### Summary

Domain object model of SQL FileTable records that provide meta data for [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') implementations
the [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') and [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo').

<a name='P-Sql-IO-SqlFileSystemEntry-Cached_File_Size'></a>
### Cached_File_Size `property`

##### Summary

A cache of the [Length](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileInfo.Length 'System.IO.FileInfo.Length') computed using datalength(file_stream).
This value will be [](#!-null 'null') when [Is_Directory](#P-Sql-IO-SqlFileSystemEntry-Is_Directory 'Sql.IO.SqlFileSystemEntry.Is_Directory') is [](#!-True 'True').
There are rare edge cases in which this value could temporarily be out of sync.

<a name='P-Sql-IO-SqlFileSystemEntry-File_Type'></a>
### File_Type `property`

##### Summary

A persisted computed column that contains the extension of the file.
Calculated using the database function getextension(name). 
This value will be [](#!-null 'null') when the file has no extension or [Is_Directory](#P-Sql-IO-SqlFileSystemEntry-Is_Directory 'Sql.IO.SqlFileSystemEntry.Is_Directory') is [](#!-True 'True').

<a name='P-Sql-IO-SqlFileSystemEntry-FullName'></a>
### FullName `property`

##### Summary

The full path and name of the file or foder. The [MaxLengthAttribute](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ComponentModel.DataAnnotations.MaxLengthAttribute 'System.ComponentModel.DataAnnotations.MaxLengthAttribute') is 260.

<a name='P-Sql-IO-SqlFileSystemEntry-Is_Archive'></a>
### Is_Archive `property`

##### Summary

A flag representing if the [Archive](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.Archive 'System.IO.FileAttributes.Archive') attribute is set.

<a name='P-Sql-IO-SqlFileSystemEntry-Is_Directory'></a>
### Is_Directory `property`

##### Summary

A flag to indicate if the entry is a directory. When the value is [](#!-False 'False') the entry is a file.

<a name='P-Sql-IO-SqlFileSystemEntry-Is_Hidden'></a>
### Is_Hidden `property`

##### Summary

A flag representing if the [Hidden](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.Hidden 'System.IO.FileAttributes.Hidden') attribute is set.

<a name='P-Sql-IO-SqlFileSystemEntry-Is_Offline'></a>
### Is_Offline `property`

##### Summary

A flag representing if the [Offline](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.Offline 'System.IO.FileAttributes.Offline') attribute is set.

<a name='P-Sql-IO-SqlFileSystemEntry-Is_Readonly'></a>
### Is_Readonly `property`

##### Summary

A flag representing if the [ReadOnly](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.ReadOnly 'System.IO.FileAttributes.ReadOnly') attribute is set.

<a name='P-Sql-IO-SqlFileSystemEntry-Is_System'></a>
### Is_System `property`

##### Summary

A flag representing if the [System](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.System 'System.IO.FileAttributes.System') attribute is set.

<a name='P-Sql-IO-SqlFileSystemEntry-Is_Temporary'></a>
### Is_Temporary `property`

##### Summary

A flag representing if the [Temporary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.Temporary 'System.IO.FileAttributes.Temporary') attribute is set.

<a name='P-Sql-IO-SqlFileSystemEntry-Last_Access_Time'></a>
### Last_Access_Time `property`

##### Summary

Contains the [LastAccessTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileSystemInfo.LastAccessTime 'System.IO.FileSystemInfo.LastAccessTime'). 
This will be [](#!-null 'null') until the file is accessed.

##### Remarks

Stored in the database with a precion of 34 and scale of 7

<a name='P-Sql-IO-SqlFileSystemEntry-Last_Write_Time'></a>
### Last_Write_Time `property`

##### Summary

Contains the [LastWriteTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileSystemInfo.LastWriteTime 'System.IO.FileSystemInfo.LastWriteTime')

##### Remarks

Stored in the database with a precion of 34 and scale of 7

<a name='P-Sql-IO-SqlFileSystemEntry-Name'></a>
### Name `property`

##### Summary

The name of the file or folder. The [MaxLengthAttribute](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ComponentModel.DataAnnotations.MaxLengthAttribute 'System.ComponentModel.DataAnnotations.MaxLengthAttribute') is 255.

<a name='P-Sql-IO-SqlFileSystemEntry-Path_Locator'></a>
### Path_Locator `property`

##### Summary

The primary key of the table containing the heirarchyid for the file or folder.

<a name='P-Sql-IO-SqlFileSystemEntry-Stream_Id'></a>
### Stream_Id `property`

##### Summary

A [UniqueIdentifier](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Data.SqlDbType.UniqueIdentifier 'System.Data.SqlDbType.UniqueIdentifier') rowguidcol column for each FILESTREAM in the FILETABLE

<a name='T-Sql-IO-SqlFileSystemInfo'></a>
## SqlFileSystemInfo `type`

##### Namespace

Sql.IO

##### Summary

Provides [FileSystemInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileSystemInfo 'System.IO.FileSystemInfo') style functionality and synchorizes underlying [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') metadata.

<a name='M-Sql-IO-SqlFileSystemInfo-#ctor-Sql-IO-SqlFileSystemEntry,Sql-IO-IConnectionStringProvider,Sql-IO-SqlFileTable-'></a>
### #ctor(entry,connectionStringProvider,fileTable) `constructor`

##### Summary

Initialize a new [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') based on the metadata in the specified [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entry | [Sql.IO.SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') | The metadata for the [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo'). |
| connectionStringProvider | [Sql.IO.IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') | A connection string provider for accessing the underlying [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') for perform IO operations. |
| fileTable | [Sql.IO.SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') | The [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') for the [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo'). |

<a name='M-Sql-IO-SqlFileSystemInfo-#ctor-System-String-'></a>
### #ctor(fullPath) `constructor`

##### Summary

Initializes a new [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') based on the specified path.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fullPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the directory. |

<a name='P-Sql-IO-SqlFileSystemInfo-Cached_File_Size'></a>
### Cached_File_Size `property`

##### Summary

A cache of the [Length](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileInfo.Length 'System.IO.FileInfo.Length') computed using datalength(file_stream).
This value will be [](#!-null 'null') when [Is_Directory](#P-Sql-IO-SqlFileSystemInfo-Is_Directory 'Sql.IO.SqlFileSystemInfo.Is_Directory') is [](#!-True 'True').
There are rare edge cases in which this value could temporarily be out of sync.

<a name='P-Sql-IO-SqlFileSystemInfo-Directory'></a>
### Directory `property`

##### Summary

Returns the parent [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') for this [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo').

<a name='P-Sql-IO-SqlFileSystemInfo-Exists'></a>
### Exists `property`

##### Summary

Returns true if this [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') exists by determining
if there is a corresponding [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') in the underlying [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable').

<a name='P-Sql-IO-SqlFileSystemInfo-File_Type'></a>
### File_Type `property`

##### Summary

A persisted computed column that contains the extension of the file.
Calculated using the database function getextension(name). 
This value will be [](#!-null 'null') when the file has no extension or [Is_Directory](#P-Sql-IO-SqlFileSystemInfo-Is_Directory 'Sql.IO.SqlFileSystemInfo.Is_Directory') is [](#!-True 'True').

<a name='P-Sql-IO-SqlFileSystemInfo-FullName'></a>
### FullName `property`

##### Summary

The full path and name of the file or foder. The [MaxLengthAttribute](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ComponentModel.DataAnnotations.MaxLengthAttribute 'System.ComponentModel.DataAnnotations.MaxLengthAttribute') is 260.

<a name='P-Sql-IO-SqlFileSystemInfo-Is_Archive'></a>
### Is_Archive `property`

##### Summary

A flag representing if the [Archive](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.Archive 'System.IO.FileAttributes.Archive') attribute is set.

<a name='P-Sql-IO-SqlFileSystemInfo-Is_Directory'></a>
### Is_Directory `property`

##### Summary

A flag to indicate if the entry is a directory. When the value is [](#!-False 'False') the entry is a file.

<a name='P-Sql-IO-SqlFileSystemInfo-Is_Hidden'></a>
### Is_Hidden `property`

##### Summary

A flag representing if the [Hidden](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.Hidden 'System.IO.FileAttributes.Hidden') attribute is set.

<a name='P-Sql-IO-SqlFileSystemInfo-Is_Offline'></a>
### Is_Offline `property`

##### Summary

A flag representing if the [Offline](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.Offline 'System.IO.FileAttributes.Offline') attribute is set.

<a name='P-Sql-IO-SqlFileSystemInfo-Is_Readonly'></a>
### Is_Readonly `property`

##### Summary

A flag representing if the [ReadOnly](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.ReadOnly 'System.IO.FileAttributes.ReadOnly') attribute is set.

<a name='P-Sql-IO-SqlFileSystemInfo-Is_System'></a>
### Is_System `property`

##### Summary

A flag representing if the [System](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.System 'System.IO.FileAttributes.System') attribute is set.

<a name='P-Sql-IO-SqlFileSystemInfo-Is_Temporary'></a>
### Is_Temporary `property`

##### Summary

A flag representing if the [Temporary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileAttributes.Temporary 'System.IO.FileAttributes.Temporary') attribute is set.

<a name='P-Sql-IO-SqlFileSystemInfo-Last_Access_Time'></a>
### Last_Access_Time `property`

##### Summary

Contains the [LastAccessTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileSystemInfo.LastAccessTime 'System.IO.FileSystemInfo.LastAccessTime'). 
This will be [](#!-null 'null') until the file is accessed.

##### Remarks

Stored in the database with a precion of 34 and scale of 7

<a name='P-Sql-IO-SqlFileSystemInfo-Last_Write_Time'></a>
### Last_Write_Time `property`

##### Summary

Contains the [LastWriteTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileSystemInfo.LastWriteTime 'System.IO.FileSystemInfo.LastWriteTime')

##### Remarks

Stored in the database with a precion of 34 and scale of 7

<a name='P-Sql-IO-SqlFileSystemInfo-Name'></a>
### Name `property`

##### Summary

The name of the file or folder. The [MaxLengthAttribute](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ComponentModel.DataAnnotations.MaxLengthAttribute 'System.ComponentModel.DataAnnotations.MaxLengthAttribute') is 255.

<a name='P-Sql-IO-SqlFileSystemInfo-Path_Locator'></a>
### Path_Locator `property`

##### Summary

The primary key of the table containing the heirarchyid for the file or folder.

<a name='P-Sql-IO-SqlFileSystemInfo-Stream_Id'></a>
### Stream_Id `property`

##### Summary

A [UniqueIdentifier](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Data.SqlDbType.UniqueIdentifier 'System.Data.SqlDbType.UniqueIdentifier') rowguidcol column for each FILESTREAM in the FILETABLE

<a name='M-Sql-IO-SqlFileSystemInfo-Delete'></a>
### Delete() `method`

##### Summary

Deletes this [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') from the underlying [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') which triggers a physical deletion from disk.
If entry is a [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') and it is not empty an exception is thrown.
To delete a directory and all of its contents use [Delete](#M-Sql-IO-SqlFileSystemInfo-Delete-System-Boolean- 'Sql.IO.SqlFileSystemInfo.Delete(System.Boolean)')

##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlFileSystemInfo-Delete-System-Boolean-'></a>
### Delete() `method`

##### Summary

Deletes this [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') from the underlying [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') which triggers a physical deletion from disk.
If the directory is not empty an exception is thrown

##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlFileSystemInfo-UpdateMeta-Sql-IO-SqlFileSystemEntry-'></a>
### UpdateMeta(dbEntry) `method`

##### Summary

Synchorized data with the specified [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dbEntry | [Sql.IO.SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') |  |

<a name='T-Sql-IO-SqlFileTable'></a>
## SqlFileTable `type`

##### Namespace

Sql.IO

##### Summary

A class providing [](#N-System-IO 'System.IO') style functionality to directories and files saved in a Sql File Table.

<a name='M-Sql-IO-SqlFileTable-#ctor-Sql-IO-IConnectionStringProvider,System-Int64,System-Boolean,System-String,System-String-'></a>
### #ctor(connectionStringProvider,objectId,enabled,directoryName,tableName) `constructor`

##### Summary

Initializes a new [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable')s to provide services for accessing [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') meta data defined in the File Table.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| connectionStringProvider | [Sql.IO.IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') |  |
| objectId | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') |  |
| enabled | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') |  |
| directoryName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| tableName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='P-Sql-IO-SqlFileTable-Directory_Name'></a>
### Directory_Name `property`

##### Summary

The name of the directory where the contents of the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') file exists on disk.

<a name='P-Sql-IO-SqlFileTable-Is_Enabled'></a>
### Is_Enabled `property`

##### Summary

A flag indicating if the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') is enabled.

<a name='P-Sql-IO-SqlFileTable-Object_Id'></a>
### Object_Id `property`

##### Summary

The native object_id for the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') in the Sql Server.

<a name='P-Sql-IO-SqlFileTable-Table_Name'></a>
### Table_Name `property`

##### Summary

Then Sql table name of the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') in the Sql Server database.

<a name='P-Sql-IO-SqlFileTable-connectionStringProvider'></a>
### connectionStringProvider `property`

##### Summary

A provider to supply connection string information to the server and database where the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') exists.

<a name='M-Sql-IO-SqlFileTable-GetAllEntries'></a>
### GetAllEntries() `method`

##### Summary

Returns metadata for every [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') row in the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable').

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlFileTable-GetDirectories'></a>
### GetDirectories() `method`

##### Summary

Returns a list of all [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') that exist in the root of the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable').
This method provides the functionality similar to [GetDirectories](#M-Sql-IO-SqlDirectoryInfo-GetDirectories 'Sql.IO.SqlDirectoryInfo.GetDirectories').

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlFileTable-GetDirectory-System-Guid-'></a>
### GetDirectory(stream_Id) `method`

##### Summary

Retrieves a [SqlDirectoryInfo](#T-Sql-IO-SqlDirectoryInfo 'Sql.IO.SqlDirectoryInfo') from the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') based on its `stream_Id`.
If the record does not exist in the database a [DirectoryNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.DirectoryNotFoundException 'System.IO.DirectoryNotFoundException') is thrown.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream_Id | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='M-Sql-IO-SqlFileTable-GetEntry-System-String-'></a>
### GetEntry(path) `method`

##### Summary

Internal method to retriee the metadata for a [SqlFileSystemEntry](#T-Sql-IO-SqlFileSystemEntry 'Sql.IO.SqlFileSystemEntry') based on it's path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Sql-IO-SqlFileTable-GetFile-System-Guid-'></a>
### GetFile(stream_Id) `method`

##### Summary

Retrieves a [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') from the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') based on its `stream_Id`.
If the record does not exist in the database a [FileNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileNotFoundException 'System.IO.FileNotFoundException') is thrown.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream_Id | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='M-Sql-IO-SqlFileTable-GetFiles'></a>
### GetFiles() `method`

##### Summary

Returns a list of all [SqlFileInfo](#T-Sql-IO-SqlFileInfo 'Sql.IO.SqlFileInfo') that exist in the root of the [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable'). 
This method provides the functionality similar to [GetFiles](#M-Sql-IO-SqlDirectoryInfo-GetFiles 'Sql.IO.SqlDirectoryInfo.GetFiles').

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlFileTable-GetSqlFileTable-Sql-IO-IConnectionStringProvider,System-String-'></a>
### GetSqlFileTable(connectionStringProvider,directoryName) `method`

##### Summary

Returns a [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable') from the database based on its [Directory_Name](#P-Sql-IO-SqlFileTable-Directory_Name 'Sql.IO.SqlFileTable.Directory_Name').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| connectionStringProvider | [Sql.IO.IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') |  |
| directoryName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Sql-IO-SqlFileTable-GetSqlFileTables-Sql-IO-IConnectionStringProvider-'></a>
### GetSqlFileTables(connectionStringProvider) `method`

##### Summary

Returns a list of all [SqlFileTable](#T-Sql-IO-SqlFileTable 'Sql.IO.SqlFileTable')s defined in the specified database.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| connectionStringProvider | [Sql.IO.IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') |  |

<a name='T-Sql-IO-SqlFileTableInfo'></a>
## SqlFileTableInfo `type`

##### Namespace

Sql.IO

##### Summary

Domain model for retrieving FileTable meta data from the Sql database.

<a name='P-Sql-IO-SqlFileTableInfo-directory_name'></a>
### directory_name `property`

##### Summary

The name of the directory where the contents of the file exists.

<a name='P-Sql-IO-SqlFileTableInfo-is_enabled'></a>
### is_enabled `property`

##### Summary

A flag indicating if the FileTable is enabled.

<a name='P-Sql-IO-SqlFileTableInfo-object_id'></a>
### object_id `property`

##### Summary

The native object_id for this file table in the Sql Server.

<a name='P-Sql-IO-SqlFileTableInfo-table_name'></a>
### table_name `property`

##### Summary

Then name of the FileTable in the Sql Server database.

<a name='T-Sql-IO-SqlLocator'></a>
## SqlLocator `type`

##### Namespace

Sql.IO

##### Summary

Static utilities for working with [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId')s

<a name='M-Sql-IO-SqlLocator-ToSqlLocator-System-Guid-'></a>
### ToSqlLocator(guid) `method`

##### Summary

An extension to easily convert a [Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') to a [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| guid | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='T-Sql-IO-SqlLocatorId'></a>
## SqlLocatorId `type`

##### Namespace

Sql.IO

##### Summary

Provides utilities from create new Locator Path's used in Native SQL Heirachy Ids.

<a name='M-Sql-IO-SqlLocatorId-#ctor-System-String-'></a>
### #ctor(locatorId) `constructor`

##### Summary

Initialize a new Sql Locator from a string in the format of [LowValue].[MidValue].[LongValue]

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| locatorId | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A Locator Id in the format of [LowValue].[MidValue].[LongValue] |

<a name='M-Sql-IO-SqlLocatorId-#ctor-System-Int64,System-Int64,System-Int64-'></a>
### #ctor(first,middle,last) `constructor`

##### Summary

Creates a [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId') from the specified [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') values.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| first | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The first value of the [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId') |
| middle | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | the middle value of the [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId') |
| last | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | the last value of the [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId') |

<a name='F-Sql-IO-SqlLocatorId-longBuffer'></a>
### longBuffer `constants`

##### Summary

A static empty buffer for parsing [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64')s from a [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') array used to minimize allocations.

<a name='F-Sql-IO-SqlLocatorId-longFromGuidBytes'></a>
### longFromGuidBytes `constants`

##### Summary

A static function for parsing a long from a slice of a Big Edian [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte') array.

<a name='P-Sql-IO-SqlLocatorId-LongValues'></a>
### LongValues `property`

##### Summary

An array of longs repesented in the [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId')

<a name='P-Sql-IO-SqlLocatorId-m_value'></a>
### m_value `property`

##### Summary

The string representation of the Locator Id for this node, formatted as [LowValue].[MidValue].[LongValue]

<a name='M-Sql-IO-SqlLocatorId-NewId'></a>
### NewId() `method`

##### Summary

Creates a new unique [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId') using [NewGuid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid.NewGuid 'System.Guid.NewGuid')

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlLocatorId-Parse-System-Guid-'></a>
### Parse(guid) `method`

##### Summary

Parses a [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId') from the bytes of a [Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| guid | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') |  |

<a name='M-Sql-IO-SqlLocatorId-ParseGuids-System-String-'></a>
### ParseGuids(locatorPath) `method`

##### Summary

Parses the [Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid')s from a path containing [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId')s.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| locatorPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Sql-IO-SqlLocatorId-ToGuid'></a>
### ToGuid() `method`

##### Summary

Converts the [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId') to a [Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid')

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlLocatorId-ToString'></a>
### ToString() `method`

##### Summary

The string representation of the [SqlLocatorId](#T-Sql-IO-SqlLocatorId 'Sql.IO.SqlLocatorId')

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Sql-IO-SqlLocatorId-longToGuidByteSlice-System-Byte[],System-Int64,System-Int32,System-Int32-'></a>
### longToGuidByteSlice(guidBytes,longValue,start,count) `method`

##### Summary

A static function to parse [Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid')[Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte')s from a Little Edian longs.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| guidBytes | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The target byte array to copy the [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64')[Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte')s to |
| longValue | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The input [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') to parse Little Edian [Byte](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte 'System.Byte')s from |
| start | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The start index of the `guidBytes` to copy to |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of bytes to copy |

<a name='T-Sql-IO-SqlPath'></a>
## SqlPath `type`

##### Namespace

Sql.IO

##### Summary

Utility class for parsing [SqlPathInfo](#T-Sql-IO-SqlPathInfo 'Sql.IO.SqlPathInfo') from file paths;

<a name='M-Sql-IO-SqlPath-GetFileStreamDirectory-System-String-'></a>
### GetFileStreamDirectory(path) `method`

##### Summary

Parses the [FileStreamDirectory](#P-Sql-IO-SqlPathInfo-FileStreamDirectory 'Sql.IO.SqlPathInfo.FileStreamDirectory') segment of a path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The UNC path to parse. |

<a name='M-Sql-IO-SqlPath-GetFileSystemInfo-System-String-'></a>
### GetFileSystemInfo(path) `method`

##### Summary

Gets a [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') for the specified path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to the [SqlFileSystemInfo](#T-Sql-IO-SqlFileSystemInfo 'Sql.IO.SqlFileSystemInfo') |

<a name='M-Sql-IO-SqlPath-GetFileTableDirectory-System-String-'></a>
### GetFileTableDirectory(path) `method`

##### Summary

Parses the [FileTableDirectory](#P-Sql-IO-SqlPathInfo-FileTableDirectory 'Sql.IO.SqlPathInfo.FileTableDirectory') segment of a path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The UNC path to parse. |

<a name='M-Sql-IO-SqlPath-GetFileTableRelativePath-System-String-'></a>
### GetFileTableRelativePath(path) `method`

##### Summary

Parses the [RelativePath](#P-Sql-IO-SqlPathInfo-RelativePath 'Sql.IO.SqlPathInfo.RelativePath') segment of a path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The UNC path to parse. |

<a name='M-Sql-IO-SqlPath-GetRootPath-System-String-'></a>
### GetRootPath(path) `method`

##### Summary

Gets the root directory information from the specified path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to get the root directory information from |

<a name='M-Sql-IO-SqlPath-GetUncRoot-System-String-'></a>
### GetUncRoot(path) `method`

##### Summary

Parses the [UncRoot](#P-Sql-IO-SqlPathInfo-UncRoot 'Sql.IO.SqlPathInfo.UncRoot') segment of a path.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The UNC path to parse. |

<a name='M-Sql-IO-SqlPath-IsPathRooted-System-String-'></a>
### IsPathRooted(path) `method`

##### Summary

Deterimines if the specified path contains a root.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The UNC path to parse. |

<a name='T-Sql-IO-SqlPathInfo'></a>
## SqlPathInfo `type`

##### Namespace

Sql.IO

##### Summary

A utililty class for parsing the logical directory heirarchy from a supplied path

<a name='P-Sql-IO-SqlPathInfo-FileStreamDirectory'></a>
### FileStreamDirectory `property`

##### Summary

If present, the name of the File Stream directory parsed from the supplied path.

<a name='P-Sql-IO-SqlPathInfo-FileTableDirectory'></a>
### FileTableDirectory `property`

##### Summary

If present, the name of the FileTable directory parsed from the supplied path.

<a name='P-Sql-IO-SqlPathInfo-InstanceName'></a>
### InstanceName `property`

##### Summary

The Instance name of the Sql Server parsed from the supplied path.

<a name='P-Sql-IO-SqlPathInfo-OriginalPath'></a>
### OriginalPath `property`

##### Summary

The original path supplied to the parser.

<a name='P-Sql-IO-SqlPathInfo-RelativePath'></a>
### RelativePath `property`

##### Summary

If present, the absolute path, relative to [FileStreamDirectory](#P-Sql-IO-SqlPathInfo-FileStreamDirectory 'Sql.IO.SqlPathInfo.FileStreamDirectory'), parsed from the supplied path.

<a name='P-Sql-IO-SqlPathInfo-ServerName'></a>
### ServerName `property`

##### Summary

The Machine Name or Virtual Network Name of the SQL server parsed from the supplied path.

<a name='P-Sql-IO-SqlPathInfo-UncRoot'></a>
### UncRoot `property`

##### Summary

The root UNC directory parse from the supplied path. The will be the \\ServerName\InstanceName part of the path.

<a name='M-Sql-IO-SqlPathInfo-Parse-System-String-'></a>
### Parse() `method`

##### Summary

Parses [SqlPathInfo](#T-Sql-IO-SqlPathInfo 'Sql.IO.SqlPathInfo') from the specified UNC path. At a minimum the path must contain a valid [UncRoot](#P-Sql-IO-SqlPathInfo-UncRoot 'Sql.IO.SqlPathInfo.UncRoot') or an error will be thrown. 
The [FileStreamDirectory](#P-Sql-IO-SqlPathInfo-FileStreamDirectory 'Sql.IO.SqlPathInfo.FileStreamDirectory'), [FileTableDirectory](#P-Sql-IO-SqlPathInfo-FileTableDirectory 'Sql.IO.SqlPathInfo.FileTableDirectory') and [RelativePath](#P-Sql-IO-SqlPathInfo-RelativePath 'Sql.IO.SqlPathInfo.RelativePath') are also parsed if present.

##### Parameters

This method has no parameters.

##### Remarks

For details specs on path formats, see: https://docs.microsoft.com/en-us/sql/relational-databases/blob/work-with-directories-and-paths-in-filetables?view=sql-server-2017

<a name='T-Sql-IO-StreamWrapper'></a>
## StreamWrapper `type`

##### Namespace

Sql.IO

##### Summary

A utility class to wrap a prexisiting stream. Used to expose SqlFileStream to external libraries without requiring Custom Dll references.
Otherwise, all websites and APIs using this libary would be required to install SqlClr dlls which additionally contains DataTypes
not currently support on .Net Stander or .Net Core single SqlFileStream is currently only compatiable with MsSql on windows.

<a name='T-Sql-IO-StringConnectionProvider'></a>
## StringConnectionProvider `type`

##### Namespace

Sql.IO

##### Summary

Concreted implementation of the [IConnectionStringProvider](#T-Sql-IO-IConnectionStringProvider 'Sql.IO.IConnectionStringProvider') allowing 
a [ConnectionString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Data.IDbConnection.ConnectionString 'System.Data.IDbConnection.ConnectionString') to be resolved using Dependency Injection.

<a name='M-Sql-IO-StringConnectionProvider-#ctor-System-String-'></a>
### #ctor(connectionString) `constructor`

##### Summary

Initialzes a new [StringConnectionProvider](#T-Sql-IO-StringConnectionProvider 'Sql.IO.StringConnectionProvider').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| connectionString | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The used to open a connection to the database. |

<a name='P-Sql-IO-StringConnectionProvider-ConnectionString'></a>
### ConnectionString `property`

##### Summary

The string that is used to open a connection to the database. See: [ConnectionString](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Data.IDbConnection.ConnectionString 'System.Data.IDbConnection.ConnectionString')
