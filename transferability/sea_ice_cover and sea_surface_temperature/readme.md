# Sea Ice Cover And Sea Surface Temperature

Что проверяется: переносимость представления между `sea_ice_cover` (`siconc`) и `sea_surface_temperature` (`sst`).

`sea_ice_cover` - прямое добавление `siconc` к базовой конфигурации.

`sea_surface_temperature` - прямое добавление `sst` к базовой конфигурации.

`sea_ice_cover_adapt` - контрольное добавление `siconc` после `base_for_adapt`, то есть после дополнительного дообучения без новой переменной.

`sea_surface_temperature_adapt` - контрольное добавление `sst` после `base_for_adapt`, то есть после дополнительного дообучения без новой переменной.

`sea_ice_cover_sea_surface_temperature` - последовательное расширение: сначала добавлен `siconc`, затем добавлен `sst`; обе переменные остаются в задаче.

`not_sea_ice_cover_sea_surface_temperature` - перенос инициализации: сначала добавлен `siconc`, затем вместо него подключается `sst`, без сохранения `siconc` в задаче.

`sea_surface_temperature_sea_ice_cover` - последовательное расширение: сначала добавлен `sst`, затем добавлен `siconc`; обе переменные остаются в задаче.

`not_sea_surface_temperature_sea_ice_cover` - перенос инициализации: сначала добавлен `sst`, затем вместо него подключается `siconc`, без сохранения `sst` в задаче.
