## Introduction
The OCL API is implemented as a series of modifications to the [Django REST Framework](http://www.django-rest-framework.org/).  These modifications were necessary to allow for the nesting of resources, and are outlined below.  This guide is intended to be used as a supplement to the Django REST Framework [Quickstart Guide](http://www.django-rest-framework.org/tutorial/quickstart), and is structured in the same fashion.
### Serializers
Top-level resources, such as users and organizations, can be handled with standard `rest_framework.serializers.Serializer` classes, with one small caveat: we use separate serializers for the create/list views versus the update/delete views, because the latter ones expect a smaller subset of fields.  Take the organization serializers, for example.  We have:

    class OrganizationCreateSerializer(serializers.Serializer):
        id = serializers.CharField(required=True, validators=[RegexValidator(regex=NAMESPACE_REGEX)], source='mnemonic')
        name = serializers.CharField(required=True)
        company = serializers.CharField(required=False)
        website = serializers.CharField(required=False)

which is distinct from:

    class OrganizationUpdateSerializer(serializers.Serializer):
        name = serializers.CharField(required=False)
        company = serializers.CharField(required=False)
        website = serializers.CharField(required=False)

because the create/list view renders an additional `id` field.