Below is the preliminary documentation for the schema used by Tazkār.

# Supported locales
The current goal is to support localization for English (`en`), French (`fr`), Amharic (`am`), and Russian (`ru`) with a plan for Tigrinya (`ti`) in the future. Relevant data (e.g. names) should be given first in Gǝʿǝz (`gez`).

# Commemorations

## Properties

While all properties are optional, it is necessary to include either (1) `name` or (2) `type` and `subjects`.

|Property|Required|Description|
|--------|--------|-----------|
|`uid`|automatic|A six-digit unique identifier is automatically generated for each commemoration following the pattern `mmddss` where `mm=month` `dd=day` `ss=sequence`.
|`name`|optional|The name of the commemoration. If unspecified, a name is generated combining `type` and the `name` of `subjects` according to each locale. `&` should be used to replace the name of the subject(s).|
|`subjects`|optional|The UID of the subject or subjects of the commemoration. Required if `name` is omitted.|
|`subject`|optional|An alias of `subjects`.|
|`type`|optional|The type of the commemoration. Defaults to `other`. Values: `conception`, `nativity`, `repose`, `martyrdom`, `consecration`, `translation`, `miracle`, `other`.|

# Subjects

## Properties

|Property|Required|Description|
|--------|--------|-----------|
|`name`|required|The name of the subject according to each locale. `am` is optional and will default to `gez`.|
|`sex`|required|The sex of the subject. Values: `m`, `f`.|
|`type`|required|The type of the subject. Values: `trinitarian`, `marian`, `angelic`, `prophet`, `apostle`, `martyr`, `venerable`.|
|`community`|optional|The monastic community to which the subject is affiliated.|

## Examples
```
name:
  gez: Yoḥannǝs
  en: John
  fr: Jean
  ru: Иоанн

sex: m
type: prophet
```