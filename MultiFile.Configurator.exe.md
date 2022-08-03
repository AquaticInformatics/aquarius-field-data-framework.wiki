The [MultiFile.Configurator.exe tool](https://github.com/AquaticInformatics/aquarius-field-data-framework/tree/master/src/MultiFile.Configurator#multifileconfiguratorexe) helps you quickly configure the [[MultiFile plugin]] so that each delegate plugin is able to access your organization's custom settings.

- The tool creates a duplicate setting for each delegate plugin that the MultiFile plugin is able to "see". The MultiFile plugin then uses these settings when it launches each delegate plugin to parse candidate files correctly.
- The tool should be run whenever the settings for a delegate plugin are changed.

| SettingGroup | SettingKey | SettingValue | Description |
|---|---|---|---|
| `FieldDataPluginConfig-MultiFile` | `Config` | The JSON document described in the [JSON configuration](#json-configuration) section. | All the settings for delegate plugins are stored within this one setting. |

# JSON Configuration

```json
{
    "Plugins": [
    ],
    "Verbose": false
}
```

The Verbose boolean setting defaults to `false`. When `true`, the MultiFile plugin will log a bit more information about the delegate plugins it discovers and their location. When MultiFile is run on the AQTS app server, the extra log lines will end up in `FieldDataPluginFramework.log`. When MultiFile is run from the [FieldVisitHotFolderService](https://github.com/AquaticInformatics/aquarius-field-data-framework/tree/master/src/FieldVisitHotFolderService#field-visit-hot-folder-service), then extra log lines will end up in `FieldVisitHotFolderService.log`.

# Use case 1 - MultiFile on the app server

# Use case 2 - MultiFile running externally


