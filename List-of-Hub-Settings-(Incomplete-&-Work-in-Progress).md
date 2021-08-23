This document is for documenting current available settings (in `config.py` and `config_hub.py` in various projects). It is **incomplete**. Anyone is welcome to add more information.

## `VERSION_URLS`
Type: `List[Union[str, Dict]]`

List of URLs where BioThings Release information JSON documents can be downloaded.

If an element is a `dict`, then it must have a `"name"` field indicating its name.

If an element is a `str` then the `"name"` is extracted from the URL, using the name of the directory where the JSON document resides, e.g. the URL `"https://biothings-releases.s3.amazonaws.com/mytaxon-mytaxonomy/versions.json"` will be assigned a name of `"mytaxon-mytaxonomy"`.

## `STANDALONE_CONFIG`

Type: `Dict[str, Dict]`

Controls the "Releases" tab in the BioThings Studio Web App.

The `"_default"` key must be present.

Keys reflect the `"name"` field of elements in [`VERSION_URLS`](#version_urls), which specifies the settings for Elasticsearch used to install a data release specified in the previous section with a matching name.