## Introduction
The OCL API is implemented as a series of modifications to the [Django REST Framework](http://www.django-rest-framework.org/).  These modifications were necessary to allow for the nesting of resources, and are outlined below.  This guide is intended to be used as a supplement to the Django REST Framework [Tutorials](http://www.django-rest-framework.org/#tutorial), and is structured in a similar fashion.

### Serializers

Most `CREATE` and `UPDATE` serializers are implemented as standard `rest_framework.serializers.Serializer` classes.  For these operations, the list of fields specified in the class definition describes the set of fields that may be set (or modified) by the corresponding operation.  For most resource types, some subset of fields will be unmodifiable, so the `UPDATE` view will be distinct from the `CREATE` view. For example, consider:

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

#### HyperlinkedResourceSerializer

The next most-widely used serializer is the homegrown `oclapi.serializers.HyperlinkedResourceSerializer`.  It is nearly identical to the REST Framework's `rest_framework.serializers.HyperlinkedModelSerializer`, except that it uses a different field type to render the identity ('url') field.

    class HyperlinkedModelSerializer(ModelSerializer):
        ...
        def get_default_fields(self):
            fields = super(HyperlinkedModelSerializer, self).get_default_fields()
    
            if self.opts.view_name is None:
                self.opts.view_name = self._get_default_view_name(self.opts.model)

            if 'url' not in fields:
                url_field = HyperlinkedIdentityField(
                    view_name=self.opts.view_name,
                    lookup_field=self.opts.lookup_field
                )
                ret = self._dict_class()
                ret['url'] = url_field
                ret.update(fields)
                fields = ret

        return fields

Note that the `HyperlinkedModelSerializer` uses the REST Framework's `rest_framework.relations.HyperlinkedIdentityField` to render its 'url' field.  This field type merely uses `django.core.urlresolvers.reverse` to generate a URL for the object in question, but this implementation of `reverse`does not account for the nesting of resources. 

`HyperlinkedResourceSerializer` instead uses a `HyperlinkedResourceIdentifyField`:

    class HyperlinkedResourceSerializer(serializers.Serializer):
        ...
        def get_default_fields(self):
            fields = super(HyperlinkedResourceSerializer, self).get_default_fields()
    
            if self.opts.view_name is None:
                self.opts.view_name = self._get_default_view_name(self.opts.model)

            if 'url' not in fields:
                url_field = HyperlinkedResourceIdentityField(
                    view_name=self.opts.view_name,
                )
                ret = self._dict_class()
                ret['url'] = url_field
                ret.update(fields)
                fields = ret

        return fields

`HyperlinkedResourceIdentityField` uses `oclapi.utils.reverse_resource` to generate the resource URL, which, unlike `django.core.urlresolvers.reverse`, _does_ account for resource nesting.

The `OrganizationDetailSerializer` is an example of a `HyperlinkedResourceSerializer`:

    class OrganizationDetailSerializer(HyperlinkedResourceSerializer):
        type = serializers.CharField(source='resource_type')
        uuid = serializers.CharField(source='id')
        id = serializers.CharField(source='mnemonic')
        name = serializers.CharField()
        company = serializers.CharField()
        website = serializers.CharField()
        members = serializers.IntegerField(source='num_members')
        publicSources = serializers.IntegerField(source='public_sources')
        createdOn = serializers.DateTimeField(source='created_at')
        updatedOn = serializers.DateTimeField(source='updated_at')

So, in addition to the fields listed above, `OrganizationDetailSerializer` will use `HyperlinkedResourceIdentityField` (which uses `oclapi.utils.reverse_resource`) to render the resource URL for the organization in question.

`HyperlinkedResourceSerializer` is one example of a serializer that renders a **derived field** ('url') in addition to the set of **declared fields**.  Here are some others:

#### HyperlinkedSubResourceSerializer

A sub-resource is a resource that exists only within the context of another resource.  For example, a Source only exists within the context of a User or an Organization.  That User or Organization is referred to as the Source's parent, or owner.

A `HyperlinkedSubResourceSerializer` is used to render the detail view of a sub-resource.  It inherits from `HyperlinkedResourceSerializer`, so it injects a 'url' field, but in addition to that, it also derives and renders an 'ownerUrl' field, which is the resource URL for the sub-resource's parent.

    class HyperlinkedSubResourceSerializer(HyperlinkedResourceSerializer):
     
        def get_default_fields(self):
            default_fields = super(HyperlinkedSubResourceSerializer, self).get_default_fields()
            parent_resource = self.object.parent if hasattr(self.object, 'parent') else self.object.versioned_object.parent
            default_fields.update({
                'ownerUrl': HyperlinkedResourceOwnerField(view_name=self._get_default_view_name(parent_resource))
            })
            return default_fields

Note that `HyperlinkedSubResourceSerializer` introduces a new field type: `HyperlinkedResourceOwnerField`.  As its name implies, this field type uses `oclapi.utils.reverse_resource` to render the resource URL for the object's parent.

#### ResourceVersionSerializer

Many resource types support versioning, so we use the `ResourceVersionSerializer` to render the detail for a particular version of a resource. `ResourceVersionSerializer` injects 2 fields: 'url' and 'versioned_resource_url'.

The 'url' field is of yet another field type: `HyperlinkedResourceVersionIdentityField`.  This differs from `HyperlinkedResourceIdentifyField` in that it uses `reverse_resource_version`, rather than `reverse_resource`, to render the resource URL (which includes a version identifier at the end).

The 'versioned_resource_url' field is of another type as well: `HyperlinkedVersionedResourceIdentityField`.  (Note the subtle difference in naming from the previous field type.)  Much like `HyperlinkedResourceOwnerField`, this field user `oclapi.utils.reverse_resource` to render the resource URL for a related object, but in this case, the related object is the versionless descriptor of this versioned object; not its parent.  The name 'versioned_resource_url' may be overridden.

### Views
The primary function of a view in the Django REST Framework is to determine the **scope** in which to apply a **serializer**.  Scope is determined by specifying or calculating an initial **QuerySet**.

#### BaseAPIView
The starting point for most views is the `oclapi.views.BaseAPIView`.  This view is an extension of `rest_framework.generics.GenericAPIView` that adds the following bits of functionality:

1. **A post-initialize hook** - You implement the post-initialize hook by overriding the `initialize` method.  This prevents you from having to override `views.GenericAPIView.initial`, which can cause problems if not done carefully.
1. **Decoupling of the URL keyword argument from the lookup field name** - In the base framework, the URL keyword argument and the model instance lookup field are assumed to be the same (e.g. 'pk').  This works for non-nested URLs, but breaks down when a URL specifies multiple nested empties with (potentially) the same lookup field.  The introduction of a `pk_field` allows the lookup field to be distinguished from the URL kwarg.
1. **Performs a soft delete on `destroy()` rather than a hard one** - By default, the `destroy` method on a generic API view performs a hard delete (`Object.delete()`).  OCL API doesn't do any hard deletes, rather it marks the resource as 'inactive'.
 
#### PathWalkerMixin

Another commonly used base class for OCL API views is the `PathWalkerMixin`.  This class contains methods that can be used recursively to obtain information about parent objects in a nested URL:

1. `get_parent_in_path`: returns the portion of the URL that corresponds to the current resource's parent.
1. `get_object_for_path`: walks up the URL to determine the topmost object, and then resolves the nested object relative to its ancestors.

#### SubResourceMixin

A `SubResourceMixin` inherits from both `BaseAPIView` and `PathWalkerMixin`.  In the post-initialize step provided by `BaseAPIView`, it calls the methods provided by `PathWalkerMixin` to determine the parent (owner) resource and its URL path.  It also ensures that the base QuerySet is limited to objects that are sub-resources of the parent resource.

#### VersionedResourceChildMixin

A further specialization of the `SubResourceMixin` is the `VersionedResourceChildMixin`.  It also determines the version of the parent resource and its class name.  It uses the combination of all these attributes to limit the QuerySet to objects that are sub-resources of a particular version of a parent resource.

#### ResourceVersionMixin

A `ResourceVersionMixin` is similar to a `SubResourceMixin` in that it inherits from both `BaseAPIView` and `PathWalkerMixin`, except that it uses the path-walker methods to infer the version-less base object for a versioned resource.