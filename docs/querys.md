# Django Querys

Django querys are lazy, that means it will only execute the quey once you actually
use its data:

```python
def theory(request: HttpRequest) -> HttpResponse:
    template_name = "recipes/pages/theory.html"

    # Here we can call this query set as many times as we want but it will
    # still not execute any line until we actually use it.
    recipes = Recipe.objects.all()
    recipes = Recipe.objects.all()
    recipes = Recipe.objects.all()
    recipes = Recipe.objects.all()
    recipes = Recipe.objects.all()

    # Right here it will execute the query because you want to access the object
    print(recipes[0].title)

    context = {"recipes": recipes}

    return render(request=request, template_name=template_name, context=context)
```

And that is not just it, Django make a selective query. It brings out only
what you actually need:

```python
  # Django knows that you just need one recipe, so it will bring just only one
  # from the query
  print(recipes[0].title)
```

```sql
SELECT "recipes_recipe"."id",
       "recipes_recipe"."title",
       "recipes_recipe"."description",
       "recipes_recipe"."slug",
       "recipes_recipe"."preparation_time",
       "recipes_recipe"."preparation_time_unit",
       "recipes_recipe"."servings",
       "recipes_recipe"."servings_unit",
       "recipes_recipe"."preparation_steps",
       "recipes_recipe"."preparation_steps_is_html",
       "recipes_recipe"."created_at",
       "recipes_recipe"."updated_at",
       "recipes_recipe"."is_published",
       "recipes_recipe"."cover",
       "recipes_recipe"."category_id",
       "recipes_recipe"."author_id"
FROM "recipes_recipe"
LIMIT 1 -- Here (recipes[o])
```

## Q

When you want a query with the or statement we can use the Q class from
`from django.db.models import Q`.

```python
def get_queryset(self) -> QuerySet[Any, Any]:
    qs = super().get_queryset()
    search_term = self.request.GET.get("q", "").strip()

    if not search_term:
        raise Http404

    return qs.filter(
        Q(
            Q(title__icontains=search_term) | Q(description__icontains=search_term),
        ),
    )
```

## F

When you want to reference a field from an object we can use F from
`from django.db.models import F`.

```python
def theory(request, *args, **kwargs):
    recipes = Recipe.objects.filter(
        # Here we are filtering the recipes that have the
        # same id as the author's
        id=F('author__id'),
    ).order_by('-id', 'title')[:1]
```

## values()

Specify the fields that you will actually use can improve performance.

```python
def theory(request, *args, **kwargs):
    recipes = Recipe.objects \
        # Getting only the id, title and author username from the first 10
        # recipes
        .values('id', 'title', 'author__username')[:10]
```

## Aggregation functions

Django has some useful functions to operate with data and they explain itselves:
Avg (average), Min, Max, Count.

```python
def theory(request: HttpRequest) -> HttpResponse:
    template_name = "recipes/pages/theory.html"

    recipes = Recipe.objects.all()

    # Similar to python count
    number_of_recipes = recipes.aggregate(number=Count("id"))

    context = {"recipes": recipes, "number_of_recipes": number_of_recipes["number"]}

    return render(request=request, template_name=template_name, context=context)
```

## Annotate

You can also create fields and values on your query set. Here is an example:

```python
def theory(request: HttpRequest) -> HttpResponse:
    template_name = "recipes/pages/theory.html"

    # Here we are concatenating values with the function Concat(), and creating
    # values with Value(). Also using the F() function to get already created
    # fields
    recipes = Recipe.objects.all().annotate(
        author_full_name=Concat(
            F("author__first_name"),
            Value("  "),
            F("author__last_name"),
            Value("("),
            F("author__username"),
            Value(")"),
        ),
    )[:5]

    number_of_recipes = recipes.aggregate(number=Count("id"))

    context = {"recipes": recipes, "number_of_recipes": number_of_recipes["number"]}

    return render(request=request, template_name=template_name, context=context)
```

## Query Manager

In Django we can create our own query manager instead of using the default
`objects` when we reference a query object.

- models.py:

```python
class RecipeManager(models.Manager):
    # Here we are creating a method to get all the published recipes without
    # the need to filter it inside the views manually.
    def get_published(self) -> QuerySet[Any, Any]:
        return (
            self.filter(is_published=True)
            .annotate(
                author_full_name=Concat(
                    F("author__first_name"),
                    Value("  "),
                    F("author__last_name"),
                    Value("("),
                    F("author__username"),
                    Value(")"),
                ),
            )
            .order_by("-id")
        )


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

    # Here we have our own query manager
    objects = RecipeManager()
```

- views.py:

```python
def theory(request: HttpRequest) -> HttpResponse:
    template_name = "recipes/pages/theory.html"

    recipes = Recipe.objects.get_published()  # Our method from our manager

    number_of_recipes = recipes.aggregate(number=Count("id"))

    context = {"recipes": recipes, "number_of_recipes": number_of_recipes["number"]}

    return render(request=request, template_name=template_name, context=context)
```
