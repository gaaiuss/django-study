# Models

Models are the source of your database, generaly referes to a single database.
A model is another class that inherits the `models.Model` class, and each
attribute is a database field. The primary key field is created automatically.

`__str__` method on a model is used iside various parts inside Django, but mainly
on the admin area, like the name of a instance of the model is shown on the django
models object list.

## 1. Attributes/Fields

Like any other SQL database, Django models follow the same structure but with
different names.

For more details access the docs:
[Model Fields](https://docs.djangoproject.com/en/6.1/ref/models/fields/)

## 2. Model Validation

You can validate fileds inside your models through the clean method:

```python
# Validating the title field
def clean(self) -> None:
    error_messages = defaultdict(list)

    recipe_from_db = Recipe.objects.filter(
        title__iexact=self.title,
    ).first()

    if recipe_from_db and recipe_from_db.pk != self.pk:
        error_messages["title"].append(
            "This recipe title already exists.",
        )

    if error_messages:
        raise ValidationError(error_messages)
```

Note that this does not cancel any other validations of your application,
like the form for example.
