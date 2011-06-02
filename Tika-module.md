Tika commands are found in `behemoth-tika.job`.

    usage: com.digitalpebble.behemoth.tika.TikaDriver -i <input> -o <output> [-t <TikaProcessorClass>
    -m <mimeType>]    
    -i, --input           The input path
    -o, --output          The output path
    -t, --tikaProcesssor  The fully qualified name of a TikaProcessor class that handles the extraction
    -m, --mimeType        The mime type to use

Parses the Behemoth corpus using [[Tika]](http://tika.apache.org).

[[Behemoth Modules]] | [[Home]]