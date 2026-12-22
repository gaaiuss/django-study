# Generic Realtions Between Two Apps or Models

If you want a app to interact with other without the need of bind dependencies
or relations, you can create a generic app to suit your needs doing just that.

In the case bellow we will make a tag for a recipe post. The recipe will have a
tag binded to it but the tag does not need to know which recipe it refers to.
To achieve this we bind this tag model with another Django model to separate
it from the rest of the application.

- model of the tag app:

```python
# This model is meant to represent a generic relation between the other apps.
class Tag(models.Model):
    name = models.CharField(max_length=255)
    slug = models.SlugField(unique=True)

    # ----------- Here starts the fields for the generic relation -----------

    # The relation in this case means that the Tag app will be separated from
    # the rest of the application, so we need to bind another Django model to
    # stablish this non binded relation, in this case the `ContentType` model.

    # This is the non binded model that we want to fit in here
    content_type = models.ForeignKey(ContentType, on_delete=models.CASCADE)

    # This is the row id of the model described above.
    object_id = models.CharField(max_length=255)

    # The field that represents the generic relation that knows the above
    # fields (content_type and object_id).
    content_object = GenericForeignKey("content_type", "object_id")
```

- usage inside the recipes model:

```python
class Recipe(models.Model):
    title = models.CharField(max_length=65)
    description = models.CharField(max_length=165)
    slug = models.SlugField(unique=True)
    preparation_time = models.PositiveIntegerField()
    preparation_time_unit = models.CharField(max_length=65)
    servings = models.PositiveIntegerField()
    servings_unit = models.CharField(max_length=65)
    preparation_steps = models.TextField()
    preparation_steps_is_html = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    is_published = models.BooleanField(default=False)
    cover = models.ImageField(
        upload_to="recipes/covers/%Y/%m/%d/",
        blank=True,
        default="",
    )
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True)
    author = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)

    # Generict relation using our new tag app.
    tags = GenericRelation(
        Tag,
        # This means that we can access any recipe by its tag
        related_query_name="recipes",
    )
```

- recipe admin register to access the tag from inside of a recipe only:

```python
# This is being made to stablish a generic relation with the Tag model so it
# will appear inside the recipe on the admin area
class TagInline(GenericStackedInline):
    model = Tag
    fields = ("name",)
    extra = 1


@admin.register(Recipe)
class RecipeAdmin(admin.ModelAdmin):
    list_display = "id", "title", "created_at", "is_published", "author"
    list_display_links = "id", "title"
    search_fields = "id", "title", "description", "slug", "preparation_steps"
    list_filter = "category", "author", "is_published", "preparation_steps_is_html"
    list_per_page = 10
    list_editable = ("is_published",)
    ordering = ("-id",)
    prepopulated_fields = {"slug": ("title",)}

    # Here we are specifying the generic relation
    inlines = [TagInline]
```
