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
