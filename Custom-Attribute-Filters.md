This is a new OCL API feature that applies to any resource with a custom attributes (ie an `extras` field), which includes: orgs, sources, collections, source/collection versions, concepts, and mappings.

This page is being used to compile document for this functionality, since it is not well documented anywhere else in the wiki at this time.

Much of the work was completed in this ticket:
https://github.com/OpenConceptLab/ocl_issues/issues/39

An example of a supported search by field name:
.../concepts/?extras__field_name__nested-field-name=value,value2
(separating values with ',' applies OR to values)
'__' (two underscores) separate nested fields

Of course, since it's indexed in solr you can use wildcard search for values, e.g. value* (starts with) or *value* (contains), etc.

As a side effect it's also possible to pass any solr search query using 'q' parameter e.g.:
?q=extras_field_20name:*value* OR extras_field2:value*

I don't think we made a commitment in our API to support such queries and it wouldn't be correct since it exposes the underlying implementation and how we store data in solr, which does not necessarily match our API model.

Note that any non-alphanumeric characters in field names are stored in solr with hex representation proceeded by '_'.
Solr search query fields are also separated with just a single '_' (underscore), whereas for an extras query param we use'__'(two underscores). I couldn't use '__' in solr, because '__' is reserved by django queryset and cannot be used in field names. Yet, I wanted to provide an easy way to query fields with a single underscore in name using the field name search.

Made the search to ignore the case, added negation and support for collections.

https://api.qa.openconceptlab.org/orgs/CIEL/sources/CIEL/concepts/?extras__indicatorGroups__name=hts_tst

https://api.qa.openconceptlab.org/orgs/CIEL/sources/CIEL/concepts/?extras__indicatorGroups__name!=hts_tst



   - annualized is true/false (boolean)
   - dimensionItemType == "INDICATOR"
   - dimensionItemType != "INDICATOR"
   - denominatorDescription contains "vctmod" (for both case
   sensitive/insensitive)
   - is (or is not) a member of the "HTS_TST" indicatorGroup

https://api.staging.openconceptlab.org/orgs/PEPFAR-Test7/sources/MER/concepts/RIpjFLFhfsm/
"extras": {
        "annualized": false,
        "dimensionItemType": "INDICATOR",
        "denominatorDescription": "Total tests in VCTMod",
        "indicatorGroups": [
            {
                "name": "HTS_TST",
                "id": "AgMcHnlM9vm"
            }
        ]
}

Response from Rafal:

Here are the queries you requested:

https://api.qa.openconceptlab.org/orgs/CIEL/sources/CIEL/concepts/?extras__annualized=false

https://api.qa.openconceptlab.org/orgs/CIEL/sources/CIEL/concepts/?extras__dimensionItemType=INDICATOR

https://api.qa.openconceptlab.org/orgs/CIEL/sources/CIEL/concepts/?extras__denominatorDescription=*VCTMod*

I didn't add support for collections so indicatorGroups query is not
possible at the moment. I guess I could implement it as solr supports
multivalued fields.

All queries are case sensitive at the moment. We can make them case
insensitive or do you want to switch between modes? Switching modes
would basically mean we need to index everything twice, if we want the
search to be efficient.

The "not equal" query is also not yet supported unless
you pass solr raw query with the q parameter, but as I wrote on the
issue we shouldn't be providing support for solr raw queries. I mean
it's fine to have them available, but without any guarantee they will
continue to work...

I would imagine the not equal query to be constructed as
?extras__dimensionItemType!=INDICATOR (with the '!' after field name).

