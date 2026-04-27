# Weather Perceiver VAE Logs

Что это: набор конфигов и кратких описаний экспериментов для модели реконструкции погодных полей с Perceiver и компрессионным bottleneck.

TensorBoard-логи лежат на Яндекс Диске:

[https://disk.360.yandex.ru/d/xnrNCdyRLAryMg](https://disk.360.yandex.ru/d/xnrNCdyRLAryMg)

На диске логи разложены в той же иерархии, что и папки в этом репозитории. Например, лог для конфига `transferability/total_cloud_cover and total_precipitation_6hr/not_total_cloud_cover_total_precipitation_6hr` нужно искать по такому же пути внутри архива логов.

## Структура

| Раздел | Что внутри |
| --- | --- |
| `prelim` | предварительные эксперименты для выбора рабочей конфигурации |
| `adaptability` | эксперименты на дообучение модели при расширении набора уровней или переменных |
| `transferability` | эксперименты на переносимость внутреннего представления между связанными переменными |

