## Fixed
- src/Forms/GridField/GridFieldSendToBottomAction.php: `ClassInfo::baseDataClass()` replaced with `DataObject::getSchema()->baseDataClass()` (removed in SS6).
- Same file: added `canEdit()` permission check before sending a record to the bottom, and cast `$recordID` to int in SQL.
