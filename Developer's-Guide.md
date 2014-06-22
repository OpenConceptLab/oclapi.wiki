## Introduction
The OCL API is implemented as a series of modifications to the [Django REST Framework](http://www.django-rest-framework.org/).  These modifications were necessary to allow for the nesting of resources, and are outlined below.  This guide is intended to be used as a supplement to the Django REST Framework [Quickstart Guide](http://www.django-rest-framework.org/tutorial/quickstart), and is structured in the same fashion.
### Serializers

Most `CREATE` and `UPDATE` serializers are implemented as standard `rest_framework.serializers.Serializer` classes.  For these operations, the list of fields specified in the class definition corresponds to the set of fields that may be set (or modified) by the corresponding operation.  For most resource types, some subset of fields will be unmodifiable, so the `UPDATE` view will be distinct from the `CREATE` view. For example, consider:

    class OrganizationUpdateSerializer(serializers.Serializer):
        name = serializers.CharField(required=False)
        company = serializers.CharField(required=False)
        website = serializers.CharField(required=False)

which is distinct from:

    class OrganizationCreateSerializer(serializers.Serializer):
        id = serializers.CharField(required=True, validators=[RegexValidator(regex=NAMESPACE_REGEX)], source='mnemonic')
        name = serializers.CharField(required=True)
        company = serializers.CharField(required=False)
        website = serializers.CharField(required=False)

because the `id` field is unmodifiable.