# Configuration Settings

## Introduction

This wiki page documents the configuration settings available for the ```System.Data.SqlLocalDb.dll``` assembly.

## Default Configuration

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="system.data.sqlLocalDb" type="System.Data.SqlLocalDb.Configuration.SqlLocalDbConfigurationSection, System.Data.SqlLocalDb" />
  </configSections>
  <system.data.sqlLocalDb
    automaticallyDeleteInstanceFiles="false"
    overrideVersion=""
    stopOptions="None"
    stopTimeout="00:01:00"
    />
</configuration>
```

## Configuration Settings

### automaticallyDeleteInstanceFiles

### overrideVersion

### stopOptions

### stopTimeout

## Legacy Settings

### SQLLocalDB:AutomaticallyDeleteInstanceFiles

### SQLLocalDB:OverrideVersion