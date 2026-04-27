# Total Cloud Cover And Total Precipitation 6hr

Что проверяется: переносимость представления между `total_cloud_cover` (`tcc`) и `total_precipitation_6hr` (`tp6h`).

`total_cloud_cover` - прямое добавление `tcc` к базовой конфигурации.

`total_precipitation_6hr` - прямое добавление `tp6h` к базовой конфигурации.

`total_cloud_cover_adapt` - контрольное добавление `tcc` после `base_for_adapt`, то есть после дополнительного дообучения без новой переменной.

`total_precipitation_6hr_adapt` - контрольное добавление `tp6h` после `base_for_adapt`, то есть после дополнительного дообучения без новой переменной.

`total_cloud_cover_total_precipitation_6hr` - последовательное расширение: сначала добавлен `tcc`, затем добавлен `tp6h`; обе переменные остаются в задаче.

`not_total_cloud_cover_total_precipitation_6hr` - перенос инициализации: сначала добавлен `tcc`, затем вместо него подключается `tp6h`, без сохранения `tcc` в задаче.

`total_precipitation_6hr_total_cloud_cover` - последовательное расширение: сначала добавлен `tp6h`, затем добавлен `tcc`; обе переменные остаются в задаче.

`not_total_precipitation_6hr_total_cloud_cover` - перенос инициализации: сначала добавлен `tp6h`, затем вместо него подключается `tcc`, без сохранения `tp6h` в задаче.
