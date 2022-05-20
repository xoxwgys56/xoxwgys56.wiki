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

## [Response](https://www.django-rest-framework.org/api-guide/responses/)

### Response

**drf**의 기본 응답 코드는 200이다.

> status: A status code for the response. Defaults to 200. See also [status codes](https://www.django-rest-framework.org/api-guide/status-codes/).

## 🚪 Auth

### [authentication](https://www.django-rest-framework.org/api-guide/authentication/)

**authnetication** 자체로는 리퀘스트를 수용하거나 거절할 수 없다. **authentication**는 사용자를 식별해서 credentials를 만들어서 리퀘스트에서 사용하도록 하는 것이다.

> **Note**: Don't forget that authentication by itself won't allow or disallow an incoming request, it simply identifies the credentials that the request was made with.

### [permission](https://www.django-rest-framework.org/api-guide/permissions/)

pass