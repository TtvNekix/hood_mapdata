# hood_mapdata

Free map data for our Los Angeles hoods for FiveM: Davis LA Hood, Jamestown High, Jamestown Mid and Jamestown Low.

Each map replaces one block of the city. The streets around those blocks are shared, so their changes live here, in one small resource called `hood_mapdata`. Every server needs exactly one, made for the maps it runs. It has no scripts.

## Get yours

**You own the four maps:** download [hood_mapdata_all_maps.zip](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_all_maps.zip). It is the `hood_mapdata` folder of this repository, made for game build 3889 or newer.

**You own only some of them:** open [mapdata.nekix.lol](https://mapdata.nekix.lol), tick your maps and download one file. No account needed. The same files are in this table: pick the row with exactly the maps you own.

| Your maps | Game build 3889 or newer | Older builds |
|---|---|---|
| Davis LA Hood | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_older_builds.zip) |
| Jamestown High | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_high.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_high_older_builds.zip) |
| Jamestown Mid | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_mid.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_mid_older_builds.zip) |
| Jamestown Low | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_low.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_low_older_builds.zip) |
| Davis LA Hood, Jamestown High | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_high.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_high_older_builds.zip) |
| Davis LA Hood, Jamestown Mid | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_mid.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_mid_older_builds.zip) |
| Davis LA Hood, Jamestown Low | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_low.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_low_older_builds.zip) |
| Jamestown High, Jamestown Mid | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_high_mid.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_high_mid_older_builds.zip) |
| Jamestown High, Jamestown Low | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_high_low.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_high_low_older_builds.zip) |
| Jamestown Mid, Jamestown Low | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_mid_low.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_mid_low_older_builds.zip) |
| Davis LA Hood, Jamestown High, Jamestown Mid | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_high_mid.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_high_mid_older_builds.zip) |
| Davis LA Hood, Jamestown High, Jamestown Low | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_high_low.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_high_low_older_builds.zip) |
| Davis LA Hood, Jamestown Mid, Jamestown Low | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_mid_low.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_mid_low_older_builds.zip) |
| Jamestown High, Jamestown Mid, Jamestown Low | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_high_mid_low.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_high_mid_low_older_builds.zip) |
| Davis LA Hood, Jamestown High, Jamestown Mid, Jamestown Low | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_all_maps.zip) | [Download](https://github.com/TtvNekix/hood_mapdata/releases/latest/download/hood_mapdata_davis_high_mid_low_older_builds.zip) |

Do not use the one for the four maps if you are missing one of them: the streets around that block would miss some fences, trees and signs.

## Install

1. Delete the `hood_mapdata` folder you already have. There can only be one.
2. Copy the new `hood_mapdata` folder into your server's `resources` directory. Keep its name.
3. In `server.cfg`, start it before the maps:

   ```cfg
   ensure hood_mapdata
   ensure davis_courts
   ensure jamestown_high
   ensure jamestown_mid
   ensure jamestown_low
   ```

   Leave only the maps you own.
4. Restart the server.

If you buy another map later, download the map data again with all your maps and replace the folder.

## The maps

| Map | Resource | Block of the game it replaces |
|---|---|---|
| Davis LA Hood | `davis_courts` | `sc1_24`, Davis |
| Jamestown High | `jamestown_high` | `sc1_25`, Jamestown |
| Jamestown Mid | `jamestown_mid` | `sc1_29`, Jamestown |
| Jamestown Low | `jamestown_low` | `sc1_31`, Jamestown |

They are sold in [our Tebex store](https://nekixshop.tebex.io/category/maps).

## Compatibility

Maps by other creators that edit these same streets may conflict. These are the 31 game files that `hood_mapdata` can replace, depending on your maps:

<details>
<summary>List of files</summary>

- `hi@lr_sc1_rd_0.ybn`
- `hi@lr_sc1_rd_1.ybn`
- `hi@lr_sc1_rd_2.ybn`
- `hi@lr_sc1_rd_3.ybn`
- `hi@lr_sc1_rd_5.ybn`
- `lr_sc1_occl_00.ymap`
- `lr_sc1_occl_01.ymap`
- `lr_sc1_occl_03.ymap`
- `lr_sc1_rd.ymap`
- `lr_sc1_rd_0.ybn`
- `lr_sc1_rd_1.ybn`
- `lr_sc1_rd_10.ybn`
- `lr_sc1_rd_4.ybn`
- `lr_sc1_rd_5.ybn`
- `lr_sc1_rd_8.ybn`
- `lr_sc1_rd_critical_2.ymap`
- `lr_sc1_rd_long_1.ymap`
- `lr_sc1_rd_strm_3.ymap`
- `lr_sc1_rd_strm_5.ymap`
- `lr_sc1_rd_strm_6.ymap`
- `lr_sc1_rd_strm_7.ymap`
- `lr_sc1_rd_strm_8.ymap`
- `m25_2_distlodlights_medium012.ymap`
- `m25_2_distlodlights_medium019.ymap`
- `m25_2_distlodlights_small024.ymap`
- `m25_2_distlodlights_small025.ymap`
- `m25_2_distlodlights_small027.ymap`
- `ma@lr_sc1_rd_0.ybn`
- `sc1_rd_cablemesh760449_thvy001.ydr`
- `sc1_rd_wireset_15.ydr`
- `sc1_rd_wireset_16.ydr`

</details>

Version 20245424. The files are edited versions of the game's own street files, for use on FiveM servers.
