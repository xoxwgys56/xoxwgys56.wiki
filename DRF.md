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

define _validate\__ prefix method inside of serializer class.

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

## 👀 View

### QuerySet

it might be failed edit `request.data` directly. because data is immutable.  

```python


```

#### Read more

- [this-querydict-instance-is-immutable](https://stackoverflow.com/questions/44717442/this-querydict-instance-is-immutable)

### add parser

```python
from rest_framework.parsers import JSONParser


class ExampleView(APIView):
    parser_classes = [JSONParser] # add like this

    def post(self, request, format=None):
        # now every `request.data` type is dictionary.
        return Response({'received data': request.data})
```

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
- API call (send message is _manager_ only)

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
