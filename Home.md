[`AlphaChannelQ`](AlphaChannelQ)

AlphaChannelQ[image] returns True if the image has an alpha channel

[`BoxSyntaxQ`](BoxSyntaxQ)

BoxSyntaxQ[boxes] returns True if the gives boxes can be transformed into an expression without errors, and False otherwise

[`BuildInfo`](BuildInfo)

BuildInfo[] copies build information to the clipboard and returns a button which does the same copy operation

[`BuildWikiDocumentation`](BuildWikiDocumentation)

BuildWikiDocumentation[directory,context] creates wiki pages for the symbols in the given context

[`By`](By)

By[head, data, func] evaluates as head[Map[func,data]]

[`CommonestBy`](CommonestBy)

CommonestBy[data, func] computes the commonest value of 'data' by using 'func'

[`DatasetImport`](DatasetImport)

DatasetImport[file, ...] evaluates as Dataset[Import[ file, ...]]

[`DatasetImportFiles`](DatasetImportFiles)

DatasetImportFiles[files, ...] evaluates as Map[Dataset, ImportFiles[files, ...]]

[`DatasetMap`](DatasetMap)

DatasetMap[func, expr] evaluates as Dataset[AssociationMap[func, expr]]

[`DirectoryByteCount`](DirectoryByteCount)

DirectoryByteCount[dir] returns the byte count for directory 'dir'

[`DirectorySize`](DirectorySize)

DirectorySize[dir] returns the byte count for 'dir' as a quantity

[`GetFiles`](GetFiles)

GetFiles[files] evaluates as Map[Get, files]

[`Image3DCubeQ`](Image3DCubeQ)

Image3DCubeQ[image] returns True if the image width, height, and depth are all equal

[`ImageCropResize`](ImageCropResize)

ImageCropResize[image, dims] crops and resize an image to the specified dimensions

[`ImageLandscapeQ`](ImageLandscapeQ)

ImageStrictlyPortraitQ[image] returns True if the image width is greater than or equal to the image height

[`ImagePortraitQ`](ImagePortraitQ)

ImageStrictlyPortraitQ[image] returns True if the image width is less than or equal to the image height

[`ImageSquareQ`](ImageSquareQ)

ImageStrictlyPortraitQ[image] returns True if the image width is equal to the image height

[`ImageStrictlyLandscapeQ`](ImageStrictlyLandscapeQ)

ImageStrictlyPortraitQ[image] returns True if the image width is greater than the image height

[`ImageStrictlyPortraitQ`](ImageStrictlyPortraitQ)

ImageStrictlyPortraitQ[image] returns True if the image width is less than the image height

[`ImportDirectory`](ImportDirectory)

ImportDirectory[dir] imports all files in 'dir'. ImportDirectory[dir,patt] imports all files that match string pattern 'patt'

[`ImportFiles`](ImportFiles)

ImportFiles[files, ...] evaluates as Map[Import, files]

[`InformationDataset`](InformationDataset)

InformationDataset[ pattern ] gives usage information for functions matching the string pattern

[`MakeString`](MakeString)

MakeString[expr] turns the unevaluated form of 'expr' into an InputForm string

[`MaxBy`](MaxBy)

MaxBy[data, func] computes the maximum value of 'data' by using 'func'

[`MeanBy`](MeanBy)

MeanBy[data, func] computes the mean of 'data' by using 'func'

[`MedianBy`](MedianBy)

MedianBy[data, func] computes the median of 'data' by using 'func'

[`MinBy`](MinBy)

MinBy[data, func] computes the minimum value of 'data' by using 'func'

[`PacletInformationDataset`](PacletInformationDataset)

PacletInformationDataset[paclet] returns paclet information as a dataset

[`RandomGeoPosition`](RandomGeoPosition)

RandomGeoPosition[] picks a random geo position

[`Rarest`](Rarest)

Rarest[data] computes the rarest (least common) values of 'data'

[`RarestBy`](RarestBy)

RarestBy[data, func] computes the rarest (least common) values of 'data' by using 'func'

[`StandardDeviationBy`](StandardDeviationBy)

StandardDeviationBy[data, func] computes the standard deviation of 'data' by using 'func'

[`StringFirst`](StringFirst)

StringFirst[string] returns the first character of 'string'

[`StringLast`](StringLast)

StringLast[string] returns the last character of 'string'

[`StringMost`](StringMost)

StringMost[string] returns string with the last character removed

[`StringRest`](StringRest)

StringRest[string] returns string with the first character removed

[`SystemStringOpen`](SystemStringOpen)

SystemStringOpen[string] determines the file format for 'string' and opens it with the default application

[`ToStringFileName`](ToStringFileName)

ToStringFileName[file] rewrites file as a classical string filename

[`Uniconize`](Uniconize)

Uniconize[icon] turns IconizedObject icon and returns the associated expression

[`UnmatchQ`](UnmatchQ)

UnmatchQ[expr,form] is the same as Not[MatchQ[expr,form]]

[`URLHash`](URLHash)

URLHash[url] gives the hash for the content stored at the url

[`VarianceBy`](VarianceBy)

VarianceBy[data, func] computes the variance of 'data' by using 'func'

[`$ExtensionToFormat`]($ExtensionToFormat)

$ExtensionToFormat associates file extensions with their format name

[`$FormatToExtension`]($FormatToExtension)

$FormatToExtension associates a file format with its list of supported file extensions

[`$InputDirectoryName`]($InputDirectoryName)

$InputDirectoryName is the directory name for the current value of $InputFileName

