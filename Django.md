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

# DRF NOTE

## 📕 Model

### [views](https://www.django-rest-framework.org/api-guide/views/)

`drf view`에서 가장 베이스로 사용되는 것은 `APIView`이다. `get`, `post` 함수를 선언해서 지원하는 메소드를 선언할 수 있다.

### [generic views](https://www.django-rest-framework.org/api-guide/generic-views/#retrieveupdatedestroyapiview)

**generic**은 자주 사용하는 기능들에 대해 정리한 것을 의미한다. 
`mixins`을 사용해서 원하는 기능만 상속받거나, `concrete view class`로 사용하고자 하는 기능만 선언된 클래스를 사용할 수 있다.
예를 들어 `RetrieveUpdateDestroyAPIView`는 `get`, `put`, `patch`, `delete` 기능이 이미 구현되어 있는 클래스이다.

### [viewsets](https://www.django-rest-framework.org/api-guide/viewsets/)

**viewset**은 **generic**의 다른 형태라고 볼 수 있다.
예를 들어 `ModelViewSet`을 상속받으면, 해당 모델에 접근하는 모든 메소드를 선언해준다.
[**generic views**](#generic-views)에서 언급한 것과 마찬가지로 `get`만 지원하는 **viewset**, `ReadOnlyModelViewSet`을 사용할 수 있다.

> **viewset**은 router와 함께 사용한다. 하지만 왜인지 아래처럼 작성한 코드는 view를 확인하지 못했다.

```python
router = DefaultRouter()
router.register(r'path1', Path1ViewSet)

urlpatterns = [
   path('', include(router.urls),
   path('path2', Path2View.as_view())
]
```

### Get Model instance from serializer

copied from [django-rest-framework-getting-a-model-instance-after-serialization](https://stackoverflow.com/questions/39044759/django-rest-framework-getting-a-model-instance-after-serialization)

```python
model_obj = serializer.save()
```

## 🛸 Serializer

### validate field

define *validate_* prefix method inside of serializer class.

```python
from rest_framework import serializers


class MyModelSerializer(serializers.ModelSerializer):
   def validate_field_name(self, field_instance: FieldModel):
      """if valid return field_instance, or not raise `serializers.ValidationError"""
      # some logic ...
      # failed, raise exception

      # can access current data like below:
      instance_data: dict = self.initial_data # {'id': 4, 'name': 'r2d2', 'foreign_field': UUID('...')}

      return  field_instance
```

#### Read more

- medium [custom-validations-for-serializer-fields-django-rest-framework](https://micropyramid.medium.com/custom-validations-for-serializer-fields-django-rest-framework-44feabc1d06b)


## [Response](https://www.django-rest-framework.org/api-guide/responses/)

### Response

**drf**의 기본 응답 코드는 200이다.

> status: A status code for the response. Defaults to 200. See also [status codes](https://www.django-rest-framework.org/api-guide/status-codes/).

## 🚪 Auth

### [authentication](https://www.django-rest-framework.org/api-guide/authentication/)

**authnetication** 자체로는 리퀘스트를 수용하거나 거절할 수 없다. **authentication**는 사용자를 식별해서 credentials를 만들어서 리퀘스트에서 사용하도록 하는 것이다.

> **Note**: Don't forget that authentication by itself won't allow or disallow an incoming request, it simply identifies the credentials that the request was made with.

### [permission](https://www.django-rest-framework.org/api-guide/permissions/)

example:
- resource access (read, update only)
- API call (send message is *manager* only)

in view, we can define permission like below:

```python
class MyView(viewsets.ViewSet):
   permission_classes = [IsAdmin] # permission

   def retrieve(self, request, pk):
      print('view job')
      return Response()
```

permission call before print 'view job'. see permission detail:

```python
from rest_framework.permissions import BasePermission


class IsAdmin(BasePermission):
   message = 'permission denied'

   def has_permission(self, request, view):
      # some permission logic
      if request.user.username == 'admin':
         return True
      else:
         return False
```

also you can override another method `has_object_permission`. which called `get`, `update`, `destroy` .. object specified method. (not called `list` method).  
if you override both of `has_permission` and `has_object_permission`, it gonna call together. (there is calling priority, but skip this)  


## 🧪 Testing

### login

use `APIClient`

```python
user = User.objects.first()

client = APIClient()
client.force_login(user=user) # this method return nothing
```

#### Read more

- stackoverflow [django-apiclient-login-not-working](https://stackoverflow.com/questions/37513050/django-apiclient-login-not-working)
