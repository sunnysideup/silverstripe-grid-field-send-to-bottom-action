# Upgrading to Silverstripe CMS 6

## Requirements

- ⚠️ **BREAKING CHANGE:** `silverstripe/recipe-cms` is now `^6.0`. Support for CMS 4 and 5 is dropped. Stay on the previous major release of this module if you are not on CMS 6.

## Behaviour changes

- ⚠️ **BREAKING CHANGE:** `GridFieldSendToBottomAction` now checks `canEdit()` on the record before sending it to the bottom. Users without edit permission on a record can no longer move it. Review your `canEdit()` implementations (and any custom permission logic) if users relied on the old, unchecked behaviour.
- ⚠️ **BREAKING CHANGE:** If the configured sort column cannot be found in the model's ancestry, the module now throws a `\RuntimeException` instead of calling `user_error(..., E_USER_ERROR)` and `exit`. Make sure the sort column exists on the model (or a parent class). Catch the exception if you relied on the old fatal error.

## API changes

- Replace `ClassInfo::baseDataClass()` with `DataObject::getSchema()->baseDataClass()` in any code you copied from or subclassed off this module. The old method no longer exists in SS6. The module itself already uses the new call.

## Security

- The `RecordID` is now cast to `(int)` in the raw SQL `UPDATE` statements. If you override `sendToBottomOfList()` or copy its SQL, apply the same cast.

## Housekeeping

- `.agents/` is now in `.gitignore`.

## Follow-up

**🚨 CRITICAL REVIEW REQUIRED: `$sortColumn` and `$newSortValue` are still concatenated into raw SQL without escaping or casting. Only `RecordID` was hardened. Review these values, or move to parameterised queries or the ORM.**

**🚨 CRITICAL REVIEW REQUIRED: The raw `DB::query()` updates bypass the ORM, so versioned records, `onAfterWrite` hooks and the `LastEdited` handling are not triggered by the ORM. Test the module against Versioned models (draft and live stages) on SS6.**

**🚨 CRITICAL REVIEW REQUIRED: The diff contains no tests. Manually verify the "send to bottom" action in the CMS GridField, including the new permission-denied path.**
