# BKR-ROT module guide

At `9192aae` the patch displays three lifecycle messages. It adds no BKR registry entries, Harmony patches or shipping routes. The PowerShell tools run separately from the game.

## From build to campaign

```mermaid
flowchart TD
    CS["src/SubModule.cs + src/Compatibility/BkrRotContentBehavior.cs"] --> DLL["net472 x64 library"]
    DLL --> P["Generated module under builds/"]
    T["src/_module/"] -->|CopyModuleTemplate| P
    P --> I["Install under Modules and enable dependencies"]
    I --> L["OnSubModuleLoad displays load message"]
    L --> M["OnBeforeInitialModuleScreenSetAsRoot displays milestone message"]
    M --> G{"OnGameStart sees Campaign and CampaignGameStarter?"}
    G -->|No| N["No patch behavior added"]
    G -->|Yes| B["AddBehavior: BkrRotContentBehavior"]
    B --> R["RegisterEvents subscribes to OnSessionLaunchedEvent"]
    R --> S["OnSessionLaunched displays behavior message"]
```

The last message confirms the campaign listener ran. The first two alone cannot establish that. The listener is nonserialized and `SyncData` is empty. Test a fresh campaign, a reload and a second campaign in the same process. Watch for missing or repeated messages.

## Build and loading

Copy `Directory.Build.props.example` to ignored `Directory.Build.props` and set the installed paths. With .NET Framework 4.7.2 targeting support, run each configuration separately.

```powershell
dotnet build BannerKingsRedux.RealmOfThrones.csproj -c Debug
dotnet build BannerKingsRedux.RealmOfThrones.csproj -c Release
```

Both builds write to `builds/BannerKingsRedux.RealmOfThrones/`. Check the root manifest, `ModuleData/` and `bin/Win64_Shipping_Client/BannerKingsRedux.RealmOfThrones.dll`. Inspect a clean package before distribution. The copy target leaves obsolete files in place. All five assembly references use `Private=false`. Keep third-party binaries out of the package.

The single-player manifest names `BannerKingsRedux.RealmOfThrones.SubModule`. Load the patch after Native, SandBoxCore, Sandbox, CustomBattle, StoryMode, BirthAndDeath, NavalDLC, Bannerlord.Harmony, Bannerlord.ButterLib, Bannerlord.UIExtenderEx, BannerKings.Redux, ROT-Core, ROT-Content, ROT_Map and ROT-Dragon. Check each dependency's own requirements and actual launcher order.

## Implementation conventions

Use the `BannerKingsRedux.RealmOfThrones` namespace tree, PascalCase types and methods, braces on separate lines and explicit campaign type checks. Both current classes are public. Prefer internal helpers for new work. Keep entry points small, guard missing game objects and check registry IDs before adding content across save loads. Isolate any Harmony intervention to a verified method.

The intended layers are registry extensions, original ROT title XML and narrow runtime guards. The packaged `ModuleData/titles.xml` sets `autoGenerate="true"` with no explicit hierarchy. The manifest's `Xmls` is empty and the patch has no title reader. Verify the target BKR loader before assuming what it generates.

## Defects and version drift

| Evidence | Consequence and check |
| --- | --- |
| `ValidateBannerlordReferences` checks only the bin property, Library and MountAndBlade. Core, CampaignSystem and BannerKings are referenced too. | Missing files can escape the custom diagnostics. Verify all five paths. An unused BannerKings reference can leave a warning even when compilation succeeds. |
| `SubModule.cs` still says “empty module” before campaign startup. | The message omits the behavior. Verify the session message separately. Display calls provide no dedicated persistent patch log. |
| `Search-RotData.ps1` keeps the first row per identifier in `Build-Index`. | Repeated definitions can give misleading joined results. Check every matching XML/XSLT source and the live object before using the ID. |

The patch metadata names BKR `v1.5.8.0` and ROT-Core with `LoadBeforeThis`. The installed manifests checked on 2026-12-28 reported BKR `v1.9.35.0`, Native `v1.5.7`, NavalDLC `v1.3.7`, ROT_Map `v8.1.8.2` and the other three ROT modules `v8.1.8`. These are module versions. The repository still targets Bannerlord 1.3.15 and BKR 1.5.x. Compatibility with newer builds remains untested.

In [BKR v1.5.8.0](https://github.com/GIO443/bannerlord-banner-kings-redux/blob/v1.5.8.0/BannerKings/Managers/Shipping/DefaultShippingLanes.cs), `DefaultShippingLanes.Initialize` uses `First` for IDs including `town_S4` and `town_EN2`. Either missing at runtime can throw. The [v1.9.37.1 source snapshot](https://github.com/GIO443/bannerlord-banner-kings-redux/tree/d1935d4aa370e6da773eb69d95ceff8da3b5f651/BannerKings/Managers/Shipping) has ShippingGraph and lacks the old initializer file. Its [manifest](https://github.com/GIO443/bannerlord-banner-kings-redux/blob/d1935d4aa370e6da773eb69d95ceff8da3b5f651/BannerKings/_Module/SubModule.xml) also requires Bannerlord.MBOptionScreen. Check the loaded assembly, active shipping code and available console commands before applying the 1.5.x guidance in AGENTS.md.

## From ROT files to compatibility decisions

Run `tools/Export-RotData.ps1 -SkipBroadTables` from the repository root. Check `modules.csv`, `summary.json` and `parse_errors.csv` before trusting counts. Missing module folders can yield incomplete inventories. Omit the switch for element and attribute tables. Keep raw dumps under ignored `data-dumps/`.

The exporter reads XML and XSLT as data. It does not execute the game's merge. Search a specific export with `tools/Search-RotData.ps1 Dragonstone -Kind Settlement -DumpDir <folder>`. Trace settlement → owner clan → kingdom and character → hero → faction by explicit references. Check `named_objects.csv` for localization and enclosing XSLT matches. Naval markers are candidates until tested with NavalDLC active.

Use [the dump guide](ROT_DATA_DUMP.md) for table details and [lore provenance](LORE.md) for decisions. ROT gameplay relationships take precedence over canon. Label original interpretations separately. Confirm kingdom, holder and settlement IDs in a live campaign before writing a title hierarchy.
