# Cross Reference

## Assessment Services

| Native API Request  | PowerShellForLockpath Function                       |
| ------------------- | ---------------------------------------------------- |
| Issue Assessments * | [Send-LockpathAssessments](Send-LockpathAssessments) |

\* Currently not implemented due to lack of specification deatil in the API documentation.

## Component Services

| Native API Request          | PowerShellForLockpath Function                                                 |
| --------------------------- | ------------------------------------------------------------------------------ |
| CreateRecord                | [New-LockpathRecord](New-LockpathRecord)                                       |
| DeleteRecord                | [Remove-LockpathRecord](Remove-LockpathRecord)                                 |
| DeleteRecordAttachments     | [Remove-LockpathRecordAttachments](Remove-LockpathRecordAttachments)           |
| GetAvailableLookupRecords   | [Get-LockpathRecordsAvailableForLookup](Get-LockpathRecordsAvailableForLookup) |
| GetComponentByAlias         | [Get-LockpathComponentByAlias](Get-LockpathComponentByAlias)                   |
| GetComponent                | [Get-LockpathComponent](Get-LockpathComponent)                                 |
| GetComponentList            | [Get-LockpathComponentList](Get-LockpathComponentList)                         |
| GetDetailRecord             | [Get-LockpathRecordDetail](Get-LockpathRecordDetail)                           |
| GetDetailRecords            | [Get-LockpathRecordsDetails](Get-LockpathRecordsDetails)                       |
| GetField                    | [Get-LockpathField](Get-LockpathField)                                         |
| GetFieldList                | [Get-LockpathFieldList](Get-LockpathFieldList)                                 |
| GetLookupReportColumnFields | [Get-LockpathFieldLookupReportColumns](Get-LockpathFieldLookupReportColumns)   |
| GetRecord                   | [Get-LockpathRecord](Get-LockpathRecord)                                       |
| GetRecordAttachment         | [Get-LockpathRecordAttachment](Get-LockpathRecordAttachment)                   |
| GetRecordAttachments        | [Get-LockpathRecordAttachments](Get-LockpathRecordAttachments)                 |
| GetRecordCount              | [Get-LockpathRecordCount](Get-LockpathRecordCount)                             |
| GetRecords                  | [Get-LockpathRecords](Get-LockpathRecords)                                     |
| GetWorkflow                 | [Get-LockpathWorkflow](Get-LockpathWorkflow)                                   |
| GetWorkflows                | [Get-LockpathWorkflows](Get-LockpathWorkflows)                                 |
| ImportFile                  | [Import-LockpathFile](Import-LockpathFile)                                     |
| TransitionRecord            | [Set-LockpathRecordTransition](Set-LockpathRecordTransition)                   |
| UpdateRecord                | [Set-LockpathRecord](Set-LockpathRecord)                                       |
| UpdateRecordAttachments     | [Set-LockpathRecordAttachments](Set-LockpathRecordAttachments)                 |
| VoteRecord                  | [Set-LockpathRecordVote](Set-LockpathRecordVote)                               |

## Report Services

| Native API Request | PowerShellForLockpath Function           |
| ------------------ | ---------------------------------------- |
| ExportReport       | [Get-LockpathReport](Get-LockpathReport) |

## Security Services

| Native API Request | PowerShellForLockpath Function                 |
| ------------------ | ---------------------------------------------- |
| CreateGroup        | [New-LockpathGroup](New-LockpathGroup)         |
| CreateUser         | [New-LockpathUser](New-LockpathUser)           |
| DeleteGroup        | [Remove-LockpathGroup](Remove-LockpathGroup)   |
| DeleteUser         | [Remove-LockpathUser](Remove-LockpathUser)     |
| GetGroup           | [Get-LockpathGroup](Get-LockpathGroup)         |
| GetGroups          | [Get-LockpathGroups](Get-LockpathGroups)       |
| GetUser            | [Get-LockpathUser](Get-LockpathUser)           |
| GetUserCount       | [Get-LockpathUserCount](Get-LockpathUserCount) |
| GetUsers           | [Get-LockpathUsers](Get-LockpathUsers)         |
| Login              | [Send-LockpathLogin](Send-LockpathLogin)       |
| Logout             | [Send-LockpathLogout](Send-LockpathLogout)     |
| Ping               | [Send-LockpathPing](Send-LockpathPing)         |
| UpdateGroup        | [Set-LockpathGroup](Set-LockpathGroup)         |
| UpdateUser         | [Set-LockpathUser](Set-LockpathUser)           |
