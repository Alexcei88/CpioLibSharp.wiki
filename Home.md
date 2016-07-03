#Home

The library allows to extract files from a file of cpio archive format.

###Example

    using (var stream = new CPIOFileStream("exampleBin.cpio"))
    {
        string destBinFolder = Path.Combine(Path.GetTempPath(), Path.GetRandomFileName());
        stream.Extract(destBinFolder);
    }

Class `CPIOFileStream `has a constructor that takes input file name in cpio format. Method `Extract` saves data from input file to destinition folder.



