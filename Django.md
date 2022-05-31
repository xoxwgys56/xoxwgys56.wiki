# Django NOTE

## ⛺️ [url](https://docs.djangoproject.com/en/4.0/ref/urls/)

### `name`

만약 아래와 같이 url을 구성했다고 하자. 아래처럼 구성된 url을 장고 프로젝트 내에서 다시 참조할 수도 있는데, 그렇게 될 경우 매번 모든 url을 수정해야하는 번거로움이 생긴다. 그것을 방지하고자 아래처럼 `name` 파라미터로 값을 할당한 다음, 다른 곳에서 해당 문자를 참조할 수 있다.

```python
urlpatterns = [
    #...
    path('articles/<int:year>/', views.year_archive, name='news-year-archive'),
    #...
]
```

장고 문서에는 템플릿 내에서 url을 참조하는 경우를 예시로 들고 있는데, 이는 REST API 서버로 사용할 때는 적절하지 않은 예시라 잘이해가 가지 않았다. 아마 아래의 예시가 더 적절할 것 같다. [django/urlresolver#reverse](https://docs.djangoproject.com/en/4.0/ref/urlresolvers/#reverse)

```python
from django.urls import reverse

def myview(request):
    return HttpResponseRedirect(reverse('arch-summary', args=[1945]))
```

#### Read more

- stackoverflow [what-is-the-function-of-the-name-parameter-in-django-urls-path](https://stackoverflow.com/questions/51922641/what-is-the-function-of-the-name-parameter-in-django-urls-path)

### `.reverse`

add argument inside of path.

```python
reverse('edit_project', kwargs={'project_id':4})
```

#### Read more

- stackoverflow [django-reverse-with-arguments-and-keyword-arguments-not-found](https://stackoverflow.com/questions/13202385/django-reverse-with-arguments-and-keyword-arguments-not-found)

## Model

get multiple model instance using array.

```python
model_list_from_filter = ModelClass.objects.filter(pk__in=instance_id_of_array)
```

## 👀 View

### immutable

it might be failed edit `request.data` directly. because data is immutable.

```python
from django.db.models.query import QuerySet

def create(self, request, *args, **kwargs):
   data = QuerySet.copy(request.data)
   # now you can edit
```

#### Read more

- stackoverflow [this-querydict-instance-is-immutable](https://stackoverflow.com/questions/44717442/this-querydict-instance-is-immutable)