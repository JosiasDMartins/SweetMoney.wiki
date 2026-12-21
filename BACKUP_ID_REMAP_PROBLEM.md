# Backup System: ID Remapping Problem

## Problem Statement

The current JSON backup system uses **hardcoded primary keys** in the exported JSON file. This creates **critical data integrity issues** when restoring backups to databases that already contain data.

## Current Behavior

### What Gets Exported (from `backup_Martins_20260212_182556.json`)

```json
{
  "model": "finances.family",
  "pk": 1,  // ← HARDCODED ID
  "fields": {"name": "Martins"}
}

{
  "model": "finances.customuser",
  "fields": {
    "username": "admin"  // ✓ Natural key (no pk)
  }
}

{
  "model": "finances.familymember",
  "pk": 1,  // ← HARDCODED ID
  "fields": {
    "user": ["admin"],  // ← Natural key reference (OK)
    "family": 1  // ← HARDCODED ID reference
  }
}

{
  "model": "finances.flowgroup",
  "pk": 58,  // ← HARDCODED ID
  "fields": {
    "family": 1,  // ← HARDCODED ID reference
    "assigned_members": [1, 2],  // ← HARDCODED IDs
    "assigned_children": []
  }
}
```

### What Works (✓)

- **CustomUser**: Uses `username` as natural key - NO hardcoded ID
- Django's `loaddata` will match by username, creating/updating correctly

### What Breaks (✗)

| Model | Hardcoded ID | Reference Fields | Failure Scenario |
|-------|--------------|----------------|-----------------|
| **Family** | `pk: 1` | `family: 1` in FlowGroups | If dest DB has Family ID=1 "Silva", MARTINS OVERWRITES it |
| **FamilyMember** | `pk: 1, 2, 3` | `user: ["admin"]` (OK), `family: 1` (BREAKS) | Foreign key to Family ID breaks |
| **FlowGroup** | `pk: 1-58` | `family: 1`, `assigned_members: [1,2]` | Foreign keys to Family/FamilyMember IDs break |

## Multi-Family Failure Scenario

### System A (Production)
- Database has Family ID=1 "Martins"
- Users create backup of their data

### System B (New/Dev)
- Database already has Family ID=1 "Silva" (test data)
- User tries to restore System A backup

### Result with Current Implementation

```
loaddata runs:
1. CustomUser.objects.get_or_create(username="admin")  ✓ Works (natural key)
2. Family.objects.create(id=1, name="Martins")  ✗ CONFLICT!
   - Either OVERWRITES "Silva" (DATA LOSS)
   - Or FAILS with integrity error
3. FlowGroup.objects.create(id=58, family_id=1)  ✗ BREAKS
   - family_id=1 now points to wrong family
4. FamilyMember.objects.create(id=1, family_id=1)  ✗ BREAKS
   - Points to wrong family
```

## Why This Happens

### Serialization Settings

In `finances/utils/db_utils_json.py`:

```python
# Lines 98, 108
use_natural_foreign_keys=True,
use_natural_primary_keys=True
```

**Problem**: These settings only work for models with:
1. Explicitly defined natural keys (CustomUser.username)
2. Models where Django can infer natural keys

For models without explicit natural keys (Family, FlowGroup, etc.), Django falls back to **serializing numeric primary keys**.

### Django's loaddata Behavior

From Django documentation on `loaddata`:
> If the fixture has a primary key that matches an existing object, it will UPDATE that object.
> If the primary key doesn't exist, it will CREATE with that ID.

**Result**: Hardcoded IDs from backup **force** those IDs in destination database, creating conflicts.

## Impact Analysis

### Risk Level: **CRITICAL**

| Scenario | Current Behavior | Risk |
|----------|-----------------|------|
| **Fresh DB** (no families) | ✓ Works | Low risk for initial deployment |
| **Single-family instance** | ⚠️ Works but fragile | Accidental data loss if user forgets |
| **Multi-family future** | ✗ **BROKEN** | Cannot have >1 family per server |
| **Development** | ✗ **BROKEN** | Dev/Test DBs get overwritten |

### Specific Data Loss Risks

1. **Family Collision**: Backup Family ID=1 overwrites existing Family ID=1
2. **Orphaned Records**: FlowGroups point to wrong family after restore
3. **Member Confusion**: FamilyMember IDs get mixed between families
4. **Testing Nightmare**: Cannot test restore on non-empty DB

## Solution Requirements

To support multi-family scenarios and safe restores, the system must:

1. **Detect Conflicts**: Check if hardcoded IDs exist in destination DB
2. **Create New IDs**: Let Django auto-generate IDs for restored objects
3. **Remap References**: Update all foreign key references to new IDs
4. **Preserve Natural Keys**: Keep using username where already working

## Implementation Strategy

### Option 1: Post-Process JSON (Recommended)

**Process**:
1. Load backup JSON
2. Remove all `"pk"` fields from objects (except natural keys)
3. Let Django's `loaddata` auto-generate new IDs
4. Build mapping: `old_id → new_id`
5. Update foreign key references throughout JSON

**Pros**:
- Clean separation of concerns
- Django handles ID generation
- Natural keys keep working
- Can be applied to existing backups

**Cons**:
- Complex reference tracking
- Need to handle all FK fields
- Performance for large backups

### Option 2: Custom loaddata Wrapper

**Process**:
1. Clear destination family data
2. Load fixture without IDs
3. Build ID mapping during load
4. Update references in database directly

**Pros**:
- Transactional (all-or-nothing)
- Direct database control

**Cons**:
- Bypasses Django's loaddata safeguards
- More database-specific code

### Option 3: Always Clear Before Restore

**Process**:
1. Detect existing family with same name
2. If found, delete it entirely first
3. Then run restore

**Pros**:
- Simplest implementation
- Current behavior with warning

**Cons**:
- **DATA LOSS**: User might not understand implications
- Doesn't support multi-family
- Not suitable for testing

## Recommended Approach

**Implement Option 1 (Post-Process JSON)** with these steps:

### Phase 1: Detection
```python
def detect_id_conflicts(backup_data, destination_db):
    """
    Check if any hardcoded IDs in backup conflict with existing DB.
    Returns: dict with conflict details
    """
    family_id = backup_data['family']['id']
    try:
        existing = Family.objects.get(id=family_id)
        if existing.name.lower() != backup_data['family']['name'].lower():
            return {'conflict': True, 'existing': existing.name}
    except Family.DoesNotExist:
        return {'conflict': False}
```

### Phase 2: ID Remapping
```python
def remap_json_ids(backup_data):
    """
    Remove hardcoded PKs and build remapping table.
    Returns: (cleaned_json, id_mapping)
    """
    id_mapping = {}  # {'model': {'old_pk': new_pk}}

    for obj in backup_data['objects']:
        model = obj['model']
        old_pk = obj.get('pk')

        # Remove PK (let Django auto-generate)
        if old_pk and model not in ('finances.customuser'):  # Keep natural keys
            obj.pop('pk')
            id_mapping.setdefault(model, {})[old_pk] = None  # Will fill after load

    return backup_data, id_mapping
```

### Phase 3: Reference Updates
```python
def update_foreign_keys(backup_data, id_mapping):
    """
    Update all foreign key references to use new IDs.
    """
    for obj in backup_data['objects']:
        model = obj['model']
        fields = obj['fields']

        # Update ForeignKey fields
        if 'family' in fields and isinstance(fields['family'], int):
            old_id = fields['family']
            if 'finances.family' in id_mapping:
                fields['family'] = id_mapping['finances.family'][old_id]

        # Update ManyToManyField references
        if 'assigned_members' in fields:
            old_ids = fields['assigned_members']
            if 'finances.familymember' in id_mapping:
                fields['assigned_members'] = [
                    id_mapping['finances.familymember'][id] for id in old_ids
                ]
```

### Phase 4: Load with ID Capture
```python
def restore_with_remap(cleaned_json):
    """
    Load data and capture new IDs assigned by Django.
    """
    # 1. Load without IDs
    call_command('loaddata', 'cleaned_backup.json', verbosity=0)

    # 2. Query all objects to get new IDs
    for obj in cleaned_json['objects']:
        model = get_model(obj['model'])
        natural_keys = get_natural_keys(obj)  # e.g., {'username': 'admin'}

        # Get the newly created object
        new_obj = model.objects.get(**natural_keys)
        new_pk = new_obj.pk

        # Store mapping
        old_pk = obj.get('pk')  # From original JSON
        if old_pk:
            id_mapping[obj['model']][old_pk] = new_pk
```

## Testing Strategy

Created test script: `extras/test_scripts/verify_id_remap.py`

### Usage
```bash
source /home/josias/Projects/SweetMoney/gitea/.venv/bin/activate
python manage.py shell
```

```python
from extras.test_scripts.verify_id_remap import *
analyze_backup_ids('extras/backup_Martins_20260212_182556.json')
```

### What It Checks
- ✓ Lists all hardcoded IDs in backup
- ✓ Identifies potential conflicts
- ✓ Shows natural key usage
- ✓ Demonstrates multi-family failure scenario

## Current Status

| Component | Status | Notes |
|-----------|--------|-------|
| **Export** | ✓ Working | All fields exported including ManyToMany |
| **Import Order** | ✓ Fixed | FlowGroup before FlowGroupAccess |
| **ID Conflict Detection** | ✗ Missing | No warnings before overwrite |
| **ID Remapping** | ✗ Not Implemented | Will overwrite on conflict |
| **Natural Keys** | ⚠️ Partial | CustomUser works, others don't |

## Next Steps

1. **Implement conflict detection** in `restore_json_backup()`
2. **Add ID remapping logic** as described above
3. **Test with multi-family scenario**
4. **Update BACKUP_RESTORE_SYSTEM.md** documentation
5. **Consider user-facing warnings** before destructive restores

## Related Files

- `finances/utils/db_utils_json.py` - Export/import logic
- `extras/test_scripts/verify_id_remap.py` - Conflict detection test
- `extras/DOC/WIKI/BACKUP_RESTORE_SYSTEM.md` - System documentation
- `extras/DOC/WIKI/BACKUP_ID_REMAP_PROBLEM.md` - This file
