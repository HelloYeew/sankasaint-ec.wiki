## Overview

The new flow is a complete rewrite from the old flow but we don't want the old system to completely break 
so that's why we need to gradually migrate the old flow to the new flow without clean up all legacy data.

## Migration plan

Note : The migration plan is not final and may change in the future.

Sign :
- 🔴 : Not started
- ✈ : In progress
- 🚀 : Code worked, waiting for deployment
- 🟢 : Done

### 🟢 Migrate and rename all old tables that need to change to legacy tables

Since we need to store all legacy data we need to migrate all old tables that need to change to legacy tables and on the new flow 
we will create a new table that will store the new data.

On a new run, the old database table will rename to `Legacy<name>` without effect the current frontend and API.

### 🟢 Make frontend show the legacy data with legacy sign

We will start make some 'sign' on the frontend that this data comes from the old database.

Now frontend will show all data that's come from the old database with a yellow legacy sign to show that this is a data from old database.

### 🟢 Create a new table for the new data

After finish seperate the old data and the new data we will create a new table for the new data with the new schema.

The new schema has ready but it won't show in frontend yet

### 🟢 Add function to migrate data from old table to new table

Since we want the migration to be smooth as possible that's why we try to create a script that can 'copy' the old database to new database with new format.

We have a utility menu that can completely migrate all of the old data in legacy table to a new one in one click.

### 🟢 Make frontend show both old and new data

After finish creating the new table we will make the frontend show both old and new data. Except the form that still target to the old table.

Now almost all frontend now show both data from legacy and new table but the legacy data will not be bale to edit anymore.

### 🟢 Apply change on the form to target to the new table

After finish showing both old and new data we will apply change on the form to target to the new table.

All models in new schema have received a form update to target `ModelForm` to a new model instead of the old schema.

### 🟢 Add / Drop the old view that show the old data

After finish almost all the migration process, we will start remove some view that's show the old data.

All legacy data now show using the `/legacy` path.