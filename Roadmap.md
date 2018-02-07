The following items are high level improvements to the CDP4-SDK that are planned to be implemented in the near future.

### DotNetZip

The **CDP4JsonFileDal** library is a C# library that provides an implementation of [[ECSS-E-TM-10-25A Annex C.2|Annex-C#json-exchange-file-format]], the JSON Exchange File Format. The library depends on [DotNetZip](https://github.com/haf/DotNetZip.Semverd) which does not provide support for dotnetcore and can therefore not be used on Linux. The depency on [DotNetZip](https://github.com/haf/DotNetZip.Semverd) will be removed and a netstandard solution will be implemented.