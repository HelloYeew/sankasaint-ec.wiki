## Overview

The new flow is a complete rewrite of the old flow, but we don't want the old system to completely break.
Which is why we need to gradually migrate the old flow to the new flow without destroying all of the legacy data.

## Migration plan

Note: The migration plan is **not final**, and may change in the future.

Iconography:
- 🔴: Not started.
- ✈: In progress.
- 🚀: Code worked, and waiting for deployment.
- 🟢: Done.

### 🟢 Migrate and rename all old tables that need changes to legacy tables

Since we need to keep all the legacy data, we need to migrate all the old tables that need to be modified to the legacy tables. 
In addition, we will create a new table that will store the new data on the new flow.

On a new run, the old database table will be renamed to `Legacy<name>` without affecting the current front-end and API.

### 🟢 Make front-end show the legacy data with legacy sign

We will start making some 'sign' on the front-end that some data come from the old database.

The front-end will now show all data that come from the old database with a yellow legacy sign.

### 🟢 Create a new table for the new data

After the old data and the new data are separated, we will create a new table with a new schema for the new data.

The new schema is ready but it won't show up on the front-end yet

### 🟢 Add a function to migrate data from old table to new table

Since we want the migration to be as smooth as possible, we will try to create a script that can 'copy' the old database to the new database with a new format.

We have a utility menu that can completely migrate all of the old data in the legacy table to a new one in one click.

### 🟢 Make front-end show both old and new data

After creating the new table, we will make the front-end show both old and new data. Except the form, which still targets the old table.

Almost all of front-end now show both data from the legacy and new table, but the legacy data will not be able to be edited anymore.

### 🟢 Apply change on the form to target to the new table

After being able to show both the old and new data, we will apply change on the form to target to the new table.

All models in new schema have received a form update to target `ModelForm` to a new model instead of the old schema.

### 🟢 Add/Drop the old view that show the old data

After finishing almost all the migration process, we will start removing some views that show the old data.

All legacy data now shows using the `/legacy` path.