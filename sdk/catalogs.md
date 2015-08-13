# <a name="xml_catalogs_top" id="xml_catalogs_top">XML Catalogs</a>

Komodo can add [XML autocompletion](editor#XML_AutoComplete) support for any XML dialect with a DTD or RelaxNG Schema (XML syntax). This is done by mapping external identifier entries to local copies of the DTD or RelaxNG Schema for that document type using [XML Catalogs](http://www.oasis-open.org/committees/entity/spec).

## <a name="using_xml_catalogs" id="using_xml_catalogs">Using an Existing XML Catalog</a>

Some toolkits bundle DTDs or RelaxNG Schemas with their own XML catalogs. As long as the relative path from the catalog to the .dtd or .rng file is preserved on the local filesystem, you can add support for the dialect by specifying the catalog file in Preferences under [SGML/XML Catalogs](prefs#xml_catalogs).

## <a name="creating_xml_catalogs" id="creating_xml_catalogs">Creating an XML Catalog</a>

If the DTD or RelaxNG Schema for the dialect does not have a catalog file, you can create one by mapping the external identifiers and URI references in the document's namespace declaration to a local filesystem URI. For example, the [<acronym title="XML Shareable Playlist Format">XSPF</acronym>](http://www.xspf.org/specs/) playlist format uses the following namespace declaration:

```
<playlist version="1" xmlns="http://xspf.org/ns/0/">
```

A simple catalog for this XML dialect would look like this:

```
<?xml version='1.0'?>
<catalog xmlns="urn:oasis:names:tc:entity:xmlns:xml:catalog"
prefer="public">

  <uri name="http://xspf.org/ns/0/" uri="xspf-draft8.rng"/>

</catalog>
```

If your documents use the DOCTYPE declaration, you can add support for that in the catalog by using the public and system identifier. For example, [<acronym title="XML User Interface Language">XUL</acronym>](http://www.mozilla.org/projects/xul/) uses DOCTYPE declarations like this one:

```
<!DOCTYPE overlay PUBLIC "-//MOZILLA//DTD XUL V1.0//EN"
"http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul">
```

Komodo's catalog for XUL uses `publicId` and `systemId` in addition to `uri` for the mapping.

```
<?xml version='1.0'?>
<catalog xmlns="urn:oasis:names:tc:entity:xmlns:xml:catalog" prefer="public">

    <public publicId="-//MOZILLA//DTD XUL V1.0//EN"
            uri="xul.dtd"/>
    <system systemId="http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul"
            uri="xul.dtd"/>
    <uri name="http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul"
         uri="xul.dtd"/>

</catalog>
```

## <a name="xml_catalog_resources" id="xml_catalog_resources">XML Catalog Resources</a>

The XML Catalog specification can be found at:

*   [http://www.oasis-open.org/committees/entity/spec](http://www.oasis-open.org/committees/entity/spec)

Examples of XML catalog files can be found in the Komodo installation under:

*   _<komodo-install-directory>\lib\support\catalogs_ (Windows)
*   _/Applications/Komodo.app/Contents/SharedSupport/catalogs/ (OS X)_
*   _<komodo-install-directory>/lib/support/catalogs_ (Linux)

* * *